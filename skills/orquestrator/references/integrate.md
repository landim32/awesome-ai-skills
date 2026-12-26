# Integrate

Only when the user asked to merge.

**Target.** The branch the user named. If they asked for a final branch without naming one,
create `integration/<run>` from `origin/<default-branch>`. The default branch is a target only
when the user asked for it: it may trigger releases or deploys.

One PR at a time, in the agreed order:

1. Make sure the worker is idle. Merge `origin/<target>` **into the feature branch**, in its
   worktree.
2. On conflict, read both specs and preserve both intentions. Never resolve a whole file with
   `ours` or `theirs` without reading it. If the worker is still active, it resolves its own
   conflicts: it knows the feature better.
3. Check what merges cleanly and still breaks: rules one feature created and the other does not
   follow, repeated enum values, migration order and model snapshot, texts and shared examples.
4. Run the complete build and tests, using the heavy slot. Push.
5. When checks pass, `gh pr merge <n> --merge`. Never `--admin`. If a human review is required,
   leave it open and report it.
6. Tell the other workers what entered and what they must adapt.

After the last merge, run the complete build and tests on the target. Fix integration defects in
a new commit, by the same path.

## Clean up

Only if the user asked, or for sessions and worktrees **you** created in this run. Only when all
hold: the PR is `MERGED`; after a fetch, `git merge-base --is-ancestor <branch> origin/<target>`
succeeds; and the worktree has no uncommitted or untracked work. In this order:

```bash
claude stop <id>; claude rm <id>          # only sessions you launched
git worktree remove <path>                # never --force
git branch -d <branch>                    # never -D; before deleting the remote
git push origin --delete <branch>
```
