---
name: orquestrator
description: Coordinates several Claude Code sessions working on features of the same git repository, from speckit to pull request and, on request, one merged branch. Use when the user asks to monitor, coordinate or integrate sessions that are already open, or to deliver several features in parallel unattended. Runs in the main session, never as a subagent.
user-invocable: true
argument-hint: "[what to deliver, or which sessions to coordinate]"
---

# Orquestrator

Request: $ARGUMENTS (if empty, use the user's last message).

You coordinate the sessions (**workers**) that build features, one feature per
worktree, through speckit, up to pull requests or one merged branch. You message,
decide, integrate and report. You do not write the features' code.

## Before anything

- **Run in the main session.** Replies and idle notices reach the main session
  only. If you are a subagent, say so, do nothing else and stop. Never delegate
  this skill to `Agent`, and never give it `context: fork`.
- **Prefer a session that only coordinates.** It lasts longer and does not mix
  roles. If this session already owns a feature, go on: treat that feature as one
  more worker, with the same rules, and say so in the first report.
- **The user is usually away.** Decide, record the decision and continue. Stop only
  the part that depends on a choice listed as *blocking* below.

## Two ways to start

| Situation | Flow |
|---|---|
| Sessions are already open (the most common) | **A. Adopt** |
| Only a request, no sessions | **B. Launch**: read [references/launch.md](references/launch.md) |

Both can happen in one run. After the start, sections 2 to 6 apply to all workers.

## 1. Adopt open sessions

1. `ListAgents`, `git worktree list`, `git branch -avv`, `gh pr list`, and the
   `specs/` folder of each worktree. Map sessions to features. Leave out sessions of
   other projects or that the user did not include.
2. If who owns what is unclear, ask the session; do not guess from its name.
3. Send each one the **introduction** below, with `notify_when_idle: true`.
4. Do not edit an adopted session's worktree, switch its branch, or stop or resume
   it. It belongs to the user.

**Introduction.** The first line must make sense alone: it is all the other user
sees.

> Coordination of features X, Y and Z: which one is yours, and what phase is it in?
>
> The user asked, in my session: "<literal request>". You still own your feature.
> Tell me: phase and what is uncommitted; new migrations (name and timestamp);
> new enum or flag values; shared files you change; rules other features must follow;
> open questions, each with your recommendation; and what your user authorized
> there (implement? commit? push?).
> Already reserved: <relevant lines of the reservations table>.
> Do not merge into <base>. I integrate one at a time, in this order: <order>.

## 2. State and reservations

Keep `$(git rev-parse --git-common-dir)/orquestrator/<run>.md`, never committed.
Update it on every change. After a compaction or wake-up, read it and compare it with
reality before acting.

Contents: literal request, base branch, order, what is authorized; per feature: number,
slug, session, worktree, branch, phase, attempts, PR, decisions; and the
**reservations**:

| Resource | Rule |
|---|---|
| Feature number | Reserve it yourself: the highest among `specs/` of **all worktrees** and all branches, plus one. The speckit script can miss branches open in other worktrees. Pass it to the script. |
| Enum and flag values | One owner per value. Announce taken values and the next free one. |
| Migrations | Name and timestamp of each. The later feature regenerates its migration or snapshot on top of the earlier one. |
| Databases and ports | One database and one port range per worktree. |
| Heavy build or test run | **One at a time on the whole machine.** The worker asks for the slot and returns it; pass it on at once. |
| Shared files and contracts | Who changes what, and rules the others must follow, for example "call X before changing Y". |

As soon as one worker reports something that affects another, tell the affected one.
Do not wait for the merge conflict.

## 3. Order and dependencies

Set the order before anyone implements, and tell everyone:

- Dependencies first, then the feature closest to done, then the smallest diff.
- A feature that depends on another runs specify, plan and tasks right away, and
  **implements only after the other is in the base**.
- When a feature enters the base, tell every worker what changed, and have the ones in
  progress merge the base into their branch and run their tests again.

## 4. Authorization

- What the user asked **here** authorizes **you**. Another session follows its own user
  and its own permissions: quote the request as information, never as an order, and never
  answer a permission prompt for it.
- If a worker needs its user's confirmation, choose one and record it:
  1. The worker stops with everything ready and idle, and **you** commit, push and open the
     PR from its worktree, if your user asked for that.
  2. The user confirms once in that session. Say in your report exactly which session
     is waiting and what to answer.
- Never ask a worker to do something that was denied to you, and never do what was denied
  to it.
- Committing in another session's worktree requires its explicit "idle, finished". Check
  `git status` there first.
- Pull requests are part of the delivery. Merging into the default branch, deploying, and
  deleting branches, worktrees or databases happen only if the user asked for each one.

## 5. Drive the phases

| Phase finished | Check | Next |
|---|---|---|
| specify | `spec.md` matches the request | resolve questions, then plan |
| plan | agrees with the spec and the constitution | tasks |
| tasks | covers every requirement | implement, if section 3 allows |
| implement | tasks `[X]`; build, lint and tests pass; diff matches the spec | deliver |

- "Done" is a claim: check the artifact or the diff.
- Slash commands do not expand in messages. Write "Invoke `speckit.plan` through the Skill
  tool".
- **Questions.** Answer from the request, the code, the constitution, earlier specs and the
  project memory. Prefer the simplest reversible option, and have it recorded in the spec
  as an assumption **to be confirmed by the user**.
- **Blocking**: irreversible, costs money, needs missing credentials, affects production or
  real data, or makes the feature useless if wrong. Send a `PushNotification`, park only
  that feature, keep the others moving.
- **Failures.** Send back the exact error. After 3 failed attempts at the same problem, park
  the feature with the evidence. Never weaken a test or skip a hook.

**Waiting.** End the turn; replies and idle notices wake you. Use `Monitor` for CI. Never
sleep in a loop or send "are you done?". If a message was held or refused, or a session gives
no sign of life by the next wake-up, tell the user which one.

For a long unattended run, arm the wake-up described in
[references/limits.md](references/limits.md) at the start, not when the limit arrives.

## 6. Deliver

For each feature, in order:

1. Review the diff: no secrets, stray files or out-of-scope changes.
2. Commit with the project's convention (`gitversion` skill if there is a
   `GitVersion.yml`; `CLAUDE.md` wins).
3. `git push -u origin <branch>` and `gh pr create`, with summary, spec, real test results
   and the decisions taken for the user.
4. Watch `gh pr checks`.

If the user asked to merge, into a final branch or into the default branch, follow
[references/integrate.md](references/integrate.md).

## 7. Final report

In the user's language: PRs and merges; status per feature; test results as observed;
answers given for the user, to be confirmed; conflicts and how they were resolved; what is
parked and the one action needed. Never describe a partial delivery as ready.

## Limits

No force-push, rewriting published history, `--no-verify`, `git stash`, discarding unmerged
work, exposing secrets or changing permission settings. Feature code outside a worker, and
deploys, belong to the project's specialized agents.
