# Usage limits and wake-ups

All sessions share the same quota: a limit in one applies to the whole run, including you.

**Heartbeat.** Arm it at the start of a long run: `CronCreate`, recurring, hourly, at a minute other
than 0 or 30, with the prompt "Orquestrator heartbeat: read `<absolute state file path>`, reconcile
and continue the run." If it fires while still limited, it fails harmlessly and the next one tries
again. Check `CronList` on each wake-up. Delete it when the run ends.

**Detect.** A turn that ended without a conclusion may have been cut off. The transcript then ends
with `"error":"rate_limit"` and `quotaLimits.status: "rejected"`; `quotaLimits.resetsAt` is the reset
in epoch seconds, and `rateLimitType` the window. A 429 without `quotaLimits` is temporary: retry on
the next wake-up. A limit is never a failed attempt.

**Suspend.**

1. Record `SUSPENDED until <time>` and each phase in the state file.
2. Launch, message and resume nothing.
3. `CronCreate` with `recurring: false`, about 3 minutes after `resetsAt`, in local time.
4. Send one `PushNotification` with the time and end the turn.

Never work around a limit by enabling paid overage or changing account or credentials.

**Resume.** Reconcile with `git status`, `tasks.md`, `gh pr list` and the session states. Tell each
interrupted worker: "The usage window was reset. Check `git status` and `tasks.md`, then continue phase
`<name>` from where it stopped, without redoing finished work." One at a time; if the first hits the
limit again, suspend again.

Wake-ups live in this session: the computer must stay on with it open. If it was closed,
`claude --resume` plus the state file continues the run. Say this once, at the start.
