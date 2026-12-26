# Launch workers

For a request without open sessions.

## Checks, while the user may still be present

If one fails and you cannot fix it, report it and stop.

- `.specify/` and the speckit commands exist and are tracked by git: untracked files do not
  appear in worktrees.
- `gh auth status`, `origin` and `git fetch --prune` work.
- Uncommitted changes in the user's checkout stay untouched. Mention in the report that they
  were not included.
- `Workspace not trusted` from `claude --bg` can only be solved by the user opening `claude`
  there once.

Split the request into independent features. Those that depend on each other or edit the same
core files run in sequence or become one.

## Launch

- Base: `origin/<default-branch>`, or the integration branch if there is one.
- Keep `.claude/worktrees/` out of `git status` through `.git/info/exclude`.
- At most 3 workers at a time; queue the rest.

```bash
git worktree add --detach .claude/worktrees/<NNN-slug> <base>
cd .claude/worktrees/<NNN-slug>
claude --bg --name <NNN-slug> --permission-mode <mode> "<prompt>"
```

`<mode>` is the mode of this session, `auto` if unknown, never a more permissive one. Messages
between sessions in different modes are held.

The prompt carries everything the worker needs:

- the complete feature description, with context, acceptance criteria and its reservations;
- "Invoke `speckit.specify` through the Skill tool. Pass number `<N>` and short name `<slug>`
  to the create-new-feature script. If you are still on a detached HEAD, create the branch
  `<NNN-slug>`.";
- "Work only inside this worktree. Do not commit, push or open a PR until told.";
- "Ask for the slot before a heavy build or test run.";
- "Never use AskUserQuestion: nobody is there to answer. End your turn with the questions as
  text.";
- "Run only the requested phase, then end with exactly one line: `PHASE <name> DONE`,
  `PHASE <name> QUESTIONS` or `PHASE <name> FAILED: <reason>`."

## Follow the ones you launched

- State: `claude agents --json --all`. `working` is running; `done`, turn finished; `blocked`,
  stuck on a dialog (`waitingFor`); `stopped`, process ended. Match by `id`: names can change.
- What it said: the last assistant entries of `~/.claude/projects/*/<sessionId>.jsonl`.
- A held message or a session stuck on a **question** dialog is solved by stopping and resuming,
  only for sessions you launched:

```bash
claude stop <id>     # wait until it is gone from `claude agents --json`
claude --bg --resume <full-sessionId> "<message>"
```

  No other flags on resume: they create a copy with a new id. If a copy is announced, record the
  new id.
- A permission denied to a worker stays denied. Find another legitimate route or park the
  feature.
- If `speckit.implement` stops on incomplete checklists, have the worker evaluate each item
  honestly and fix the gaps. Never tick items just to pass.
