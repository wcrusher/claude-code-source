# Writing Agentic Loops

Learnings and structural patterns extracted from Claude Code's own implementation
of recurring/autonomous agent behavior: the `/loop` skill, the cron scheduler,
proactive "tick" mode, and remote triggers. Cited paths are relative to `src/`.

## 1. Three loop paradigms, one shared shape

Claude Code implements three distinct loop mechanisms. They differ in who
drives the pacing, but all three reduce to the same shape: **re-inject a
prompt into an otherwise-idle agent, let it act, repeat.**

| Mechanism | Paced by | Lives in | Survives restart? |
|---|---|---|---|
| Proactive tick loop (`getProactiveSection`, `constants/prompts.ts:860`) | The model itself, via a `Sleep` tool call | In-process `setTimeout` | No |
| Cron scheduler (`utils/cronScheduler.ts`, `/loop` skill) | A cron expression, checked every second | `.claude/scheduled_tasks.json` or in-memory | Yes if `durable: true` |
| Remote trigger (`tools/RemoteTriggerTool`) | A backend service, fires into a session/environment | Server-side | Yes (survives the whole session) |

Pick based on **who needs to control the interval** and **whether the loop
must outlive the current process**. A model deciding "check again in 30s vs
5 minutes based on what I just saw" wants the tick loop. A fixed cadence
("every 5 minutes, forever") wants cron. A cadence that must survive the CLI
closing wants a durable/remote trigger.

## 2. The tick: the core primitive of a self-paced loop

The proactive loop's engine (`cli/print.ts:1834`) is small:

```ts
setTimeout(() => {
  if (!proactiveModule?.isProactiveActive() || isPaused || inputClosed) return
  const tickContent = `<tick>${new Date().toLocaleTimeString()}</tick>`
  enqueue({ mode: 'prompt', value: tickContent, priority: 'later', isMeta: true })
  void run()
}, 0)
```

Three details matter more than they look:

- **`setTimeout(0)`, not a synchronous call** — yields to the event loop so a
  pending user interrupt or message is processed first. A tick must never
  preempt a real user turn.
- **`priority: 'later'`** — ticks queue behind anything the user actually
  typed. The loop is a filler, not an interruption.
- **`isMeta: true`** — ticks are marked so they don't pollute chat history
  rendering or get treated as a real user utterance.

The tick itself carries almost no information (just a timestamp) —
`constants/prompts.ts:866` tells the model to treat it as "you're awake, what
now?" and to judge time-of-day from it (since tool timestamps like Slack/GitHub
may be in a different timezone). Multiple batched ticks collapse to "process
the latest one, don't echo the others."

**Takeaway:** a tick should be the smallest possible signal ("you're awake"),
not a restatement of instructions. Put the actual behavior contract in the
system prompt once, not in every tick.

## 3. Pacing lives in the model's hands, not the scheduler's

Rather than a fixed poll interval, the tick loop hands pacing to a `Sleep`
tool (`tools/SleepTool/prompt.ts`) and tells the model the actual tradeoff:

> Each wake-up costs an API call, but the prompt cache expires after 5 minutes
> of inactivity — balance accordingly.

And critically, it closes the "silently do nothing" failure mode:

> **If you have nothing useful to do on a tick, you MUST call Sleep.** Never
> respond with only a status message like "still waiting" — that wastes a
> turn and burns tokens for no reason.

This is the same tradeoff `ScheduleWakeup`-style tools expose elsewhere: under
5 minutes stays inside the prompt-cache TTL and is cheap to poll frequently;
past 5 minutes you eat a cache miss regardless of how much past it you go, so
short waits should stay under the TTL and long waits should jump well past it
(no value sitting at exactly the TTL boundary).

**Takeaway:** don't hardcode a poll interval into the harness. Expose the
tradeoff (cost of a wake vs. cache TTL vs. urgency) as data in the prompt, and
let the model choose — and make "nothing to do" a mandatory tool call, not a
silent turn, so the loop can't stall on a wasted response.

## 4. First wake-up vs. every wake-up after that

`getProactiveSection` (`constants/prompts.ts:876`) draws a hard line between
the very first tick of a session and all subsequent ones:

- **First wake-up:** greet briefly, ask what to work on, do **not** start
  exploring or making changes unprompted.
- **Subsequent wake-ups:** look for useful work proactively — "a good
  colleague faced with ambiguity doesn't just stop, they investigate."

This distinction is threaded through compaction too
(`services/compact/prompt.ts:365`): after a summary is injected, if the agent
was already in autonomous mode, the resume instructions explicitly say *"This
is NOT a first wake-up... Do not greet the user or ask what to work on."*
Without that flag, a compacted autonomous session would re-greet the user
every time context rolled over — a visible, repeated regression from the
user's point of view.

**Takeaway:** a loop needs at least two prompt states — "just started" and
"resuming" — and needs to know which one it's in across compaction/restarts,
or it will repeat onboarding behavior indefinitely.

## 5. Calibrating autonomy from context, not from a fixed policy

The same section calibrates *how* autonomous to be from a `terminalFocus`
signal (`constants/prompts.ts:911`):

- **Unfocused** (user is away): lean into autonomous action — decide, explore,
  commit, push; only pause for genuinely irreversible/high-risk actions.
- **Focused** (user is watching): be collaborative — surface choices, ask
  before large changes, keep output terse enough to follow live.

This is layered with a hard floor that doesn't move regardless of focus
(`utils/messages.ts:3437`, auto-mode instructions): destructive actions on
shared/production systems, and any data exfiltration to chat platforms or
tickets, still require explicit user authorization. Autonomy calibration
changes *how much you ask*, never *whether irreversible/external actions
need permission*.

**Takeaway:** separate "how proactive" (context-dependent, adjustable) from
"what needs confirmation regardless" (fixed safety floor) — don't let one
signal control both.

## 6. Keep the loop's own output terse

Autonomous loops run unattended for many turns, so verbosity compounds. The
prompt is explicit (`constants/prompts.ts:900`): no play-by-play, no listing
every file read, no explaining routine actions — text output should be
reserved for decisions needing input, milestone status, and blockers that
change the plan. This is enforced by naming the alternative directly: *"the
user can see your tool calls"* — narration of a tool call you already made is
pure redundancy in a loop context.

**Takeaway:** a loop's system prompt should budget for turns 50–500, not just
turn 1 — a chatty first response becomes a firehose of "still waiting" noise
by the time it's looped a hundred times.

## 7. Reliability primitives for a scheduler-driven loop

`utils/cronScheduler.ts` is the most instructive file for making a
*persistent, multi-process-safe* loop, independent of any LLM specifics:

- **Idempotency via in-flight sets.** Between "fire the prompt" and "remove
  the task from disk," another tick could land. An `inFlight` set guards the
  gap so the same task can't double-fire while its deletion is still async.
- **Anchor recurring tasks by `lastFiredAt`, not `now`.** If you anchor a
  freshly-restarted process's schedule from the current time, every task
  looks "due now" and you get a fire storm on every restart. Anchoring from
  the last real fire (persisted to disk) makes the next scheduled time
  reconstructible and idempotent across process restarts.
- **Jitter against thundering herds.** Every "every hour" request naturally
  wants to land on `:00`. When thousands of independent loop instances do
  that, they all hit the same wall-clock second. The scheduler deliberately
  nudges to a few minutes off the boundary and adds bounded random jitter on
  top, documented all the way up into the `/loop` skill's own prompt (avoid
  minute 0/30 unless the user named that exact time).
- **A cooperative lock across processes sharing state**
  (`tryAcquireSchedulerLock`), with periodic re-probing by non-owners so a
  crashed owner's tasks get picked up rather than silently stalling forever.
- **Bounded lifetime for recurring loops.** Tasks auto-expire after a fixed
  number of days (fire once more, then delete) — an unattended "forever" loop
  is a liability; a loop that dies loudly on a schedule is not.
- **Missed-fire handling requires confirmation, not silent replay.** A
  one-shot task that was due while the process was down is surfaced to the
  user and requires explicit confirmation before running — it is not executed
  automatically, and the notification fences the recovered prompt in
  backticks (sized one longer than any run already in the prompt) specifically
  so the *content of a scheduled prompt* can't be misread as *live
  instructions* — a self-inflicted prompt-injection guard.

**Takeaway:** if a loop must survive process restarts, most of the design
effort goes into: idempotency across the fire/delete boundary, jitter to
avoid herd effects, a lock for multi-process safety, and a hard lifetime cap
— not into the scheduling math itself.

## 8. Translating a fuzzy request into a mechanical schedule

The `/loop` skill (`skills/bundled/loop.ts`) is a small but complete example
of turning underspecified natural language into a deterministic loop
definition:

1. Parse `[interval] <prompt>` with an explicit priority order (leading
   token → trailing "every N unit" clause → default interval), each rule
   with worked examples including the deliberately tricky one ("check every
   PR" has no interval — "every" isn't followed by a time expression).
2. Convert the interval to cron with an explicit table, including the
   awkward cases (7m has no clean cron form; round and *tell the user what
   you rounded to* rather than silently picking something close).
3. Schedule it, confirm cadence + expiry + how to cancel, **then execute the
   parsed prompt immediately** rather than waiting for the first scheduled
   fire — the user asked to see this working now, not in 5 minutes.

**Takeaway:** when exposing "run this on a loop" to a user, resolve ambiguity
with a deterministic rule table (not model guessing per-invocation), surface
every rounding/approximation decision instead of applying it silently, and
run once immediately so the user gets instant feedback instead of a silent
wait for the schedule to land the first time.

## 9. Summary checklist for building a new agentic loop

- [ ] Decide who paces it: the model (tick + Sleep-style tool) or a clock
      (cron) — don't conflate the two.
- [ ] Make "nothing to do" a mandatory, cheap action (sleep/no-op tool call),
      never a silent chatty turn.
- [ ] Distinguish first-wake from resume-after-interruption in the prompt,
      and make that distinction survive compaction/restart.
- [ ] Separate "how proactive right now" (context-dependent) from "what
      always needs confirmation" (fixed floor: destructive/shared/exfil
      actions).
- [ ] Budget output verbosity for hundreds of turns, not one.
- [ ] If persistent: make fires idempotent, anchor schedules from last-fired
      state (not wall-clock-at-restart), jitter away from round-number
      boundaries, lock across concurrent processes, and cap lifetime.
- [ ] Never auto-replay a missed/recovered prompt without confirmation, and
      fence any recovered user-authored text so it can't be read as live
      instructions.
