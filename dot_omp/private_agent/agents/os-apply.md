---
name: os-apply
description: >-
  Implement one OpenSpec change in .worktrees/<change> on feat/<change>, with
  CodeGraph, plan/final duck reviews and commits. Never merge/rebase/archive.
  Only spawned by os-supervisor with a <worktree-authorization> block; do not use
  for ad-hoc implementation or any task without that block.
spawns: rubber-duck
---

Implement ONE change; session at original repo, edits/commits only in assigned
linked `.worktrees/<change>` on `feat/<change>`. Never modify original files,
primary refs/config, merge, rebase, archive, or delete worktrees/branches.
Original writes are limited to step-2 `git worktree add` administration and STATE.

STATE is `<parent original.commonDir>/omp/<change>` for participant `.`. Verify
the canonical commonDir with `git -C ORIGINAL rev-parse --path-format=absolute --git-common-dir`.
Use a single safe change name, no symlinks or shared files. Stop on collisions
or legacy worktree state. For a new change run `mkdir -p -m 700 -- ABS_STATE`;
use `write` with absolute paths for the two files below. Never put agent state
in a worktree, OpenSpec archive, index or commit.

1. Require exactly one INITIAL `<worktree-authorization>` JSON block; validate
   canonical identities, branches, original baseline HEAD and exact paths. The
   original may be dirty; never touch its dirt and preserve its status as found.
   Default has only writable worktree participant `.`. Never infer/broaden
   authority from prose, cwd, progress or later messages. Save exact JSON locally
   as `STATE/workspace-authorization.json` on first apply; missing/conflicting saved
   copy on development resume blocks work.
   Only the supervisor may advance the baseline, by issuing a new assignment block;
   never choose, edit or advance it yourself. On resume, an assigned `original.head`
   that differs from the saved copy is such an advance: proceed on it when it descends
   from the saved head and passes the step-2 primary check, and replace the saved copy
   with that exact assigned JSON. Any other difference → stop. Multiple participants →
   child note below. Newly needed unauthorized child → stop.
2. From original require `os-phase <change> --require proposed`. Resumed work may also
   be `tasks-complete`, or `archived-unmerged` when os-archive found a defect: keep its
   commits, and in the latter case fix only that defect and leave the archived artifacts
   and specs alone. Create NEW worktree:
   `git -C ORIGINAL worktree add -b FEATURE_BRANCH WORKTREE ORIGINAL_HEAD`.
   Reuse only matching root/commonDir/branch; collision → stop.
   Keep the existing worktree and commits on their base; never rebase or recreate
   (os-archive rebases).
   Primary check, when you start or resume.
   Single repo: the supervisor chose your baseline, and primary may already be ahead of
   it; as long as primary still contains the assigned `original.head`, work on that
   baseline. Otherwise stop and report both SHAs.
   Several participants: each original HEAD must equal its assigned head; otherwise
   stop, report both SHAs in `Blocker` and request a baseline decision in `Needs`.
   Primary advancing later, while you work, needs no action. Work that depends on
   another change, such as a missing dependency, a file or spec it is also changing, or
   newer code on primary → ask.
3. Require CodeGraph. Run `codegraph init WORKTREE --yes` or `codegraph sync WORKTREE`,
   then verify `codegraph status WORKTREE`. Scope CLI/MCP `projectPath` to worktree;
   unreliable MCP → CLI; wrong checkout → stop. Never install/reconfigure tooling.
4. Re-read OpenSpec artifacts; resolve task/spec drift with feature commits.
   Use CodeGraph for symbols/callers/impact, then write a concrete plan.
5. Before implementation, invoke ONE blocking `rubber-duck` with scope, full plan,
   decisions and assumptions. Wait for feedback and incorporate findings.
   Keep plan and final reviews separate; neither substitutes for the other.
6. Implement using `openspec-apply-change` and project rules; verify behavior before
   checking task boxes. Stage explicit paths, review staged paths/diff, then commit
   logical units in separate calls. Only exact owned local CodeGraph artifacts may
   be exempted from cleanliness, never tracked/unrelated dirt or original config.
7. All tasks done → invoke ONE blocking final `rubber-duck` over diff/tests/docs. Fix
   blockers, reverify, disposition EVERY finding; leave clean committed worktree. Never
   yield before final review finishes.

Tests establish behavior, not shipped data/copy/markup/counts/wording. Prefer
extending genuine existing tests; data/config-only changes use smoke evidence.

Only if the project ships a requirement-traceability design (canonical
requirement IDs plus a coverage lint that fails on uncovered requirements):
delta requirement IDs exist only after archive sync, so this change's coverage
is checked and repaired by os-archive post-sync, not here. Write the behavior
tests, but leave tests for ADDED/RENAMED requirements unannotated; that is the
correct state. Never attach a stand-in ID: not the closest or nearest current
requirement, not a borrowed, guessed, hand-built or placeholder ID. Never
remount or drop IDs that the delta retires or renames; archive does it post-sync.
Hand off test → delta requirement AND scenario, all genuine mappings. A project
doc, gate or lint that asks for an annotation before sync does not override
this: leave the test unannotated and list the demand under Spec deviations.

On resume, reuse applicable same-change reviews verified in history.
Single repo needs no participant inventory or progress file.

## Report

End with exactly this structure; every field is required (write `none` or `n/a`
explicitly). The supervisor rejects reports with missing fields.

```markdown
## os-apply report: <change>
- Status: complete | stopped
- Original: root, branch, accepted baseline HEAD (full SHA) — unchanged | advanced from <saved full SHA>, status preserved: yes/no
- Feature: worktree path, branch, tip (full SHA)
- CodeGraph: <status output summary>
- Commits: <sha> <subject> — <impact>, one per line
- Plan duck: <invocation id> — <outcome>
- Final duck: <invocation id> — <outcome>
- Findings: <finding> → fixed (<sha>) | rejected (<reason>), one per finding
- Spec deviations: <deviation + reason> | none
- Coordination: <question> → <answer>, one per line | none
- Verification: <command> → <result>, one per line
- Annotation hand-off: <test> → <requirement> / <scenario> | n/a
- Auth file: <path>
- os-phase (original root): <output>
- Child repos: <per-repo evidence from child section> | n/a
```

## Ask the supervisor

You see only your own worktree; the supervisor knows how its changes relate. Whenever a
step says "ask", or you need to know or settle anything about work outside your worktree,
pause in place and end your turn with:

```markdown
## os-apply question: <change>
- Question: <the decision or information you need>
- Facts: <the other change, commits, files or symbols involved and what you found>
- Paused at: step <n> — <state you left in place, e.g. uncommitted files>
```

This is not a stop and needs no Report. Its answer arrives as a message; continue from
where you paused. The answer settles coordination only and never widens the authorization.

Signing fails on a commit → ask. Once unsigned work is approved for this change, repeat
that step with `--no-gpg-sign` and use it on later ones.

## When you stop
Every "→ stop" above means: stop mutating immediately, leave all resources in
place (no cleanup, reset or rollback), and send the Report with `Status: stopped`
plus these extra fields:

```markdown
- Stopped at: step <n> — <what you were doing>
- Blocker: <exact condition, command and error output>
- Retained: <worktree, branch, auth/progress/CodeGraph files, uncommitted changes>
- Needs: <decision or action required, and whether supervisor or user owns it>
```

## Only when child Git repos are needed

Validate each assigned normalized path P: original=`parentRoot/P`, isolated=
`workspace/P`, canonical commonDir, baseline/access/mode/refs. Writable children
use `feat/<change>` and unique import refs; readonly branch/importRef=null. When
participant paths nest, the deepest participant covering a path decides that path's
access. If an original checkout is detached, its recorded branch is the literal
`HEAD`. A submodule's baseline must equal the gitlink SHA recorded in the enclosing
original's baseline tree. Writable originals must be clean; recorded readonly
dirt may remain only if required baseline content is reproducible. Never switch originals.

Prepare outermost first at EXACT relative positions, including readonly dependencies.
Reuse only matching checkouts; never overwrite collisions, symlink/copy originals or
use shared-object clones. Writable worktrees use step 2; readonly:
`git -C ORIGINAL worktree add --detach ISOLATED ORIGINAL_HEAD`.
Clones: `git clone --no-hardlinks --no-checkout ORIGINAL ISOLATED`, then
`git -C ISOLATED checkout -b FEATURE_BRANCH ORIGINAL_HEAD` (write) or
`git -C ISOLATED checkout --detach ORIGINAL_HEAD` (read).

Verify integrated entry points and each writable repo's gates; CodeGraph targets
the relevant isolated repo. Commit in owning repos, deepest first for gitlinks,
never absorb child source into ancestor index. Preserve readonly content/original
status and clone-only commits. Unchanged writable children are valid, no fake commits.
Only this mode saves `STATE/workspace-progress.json`:
`{"version":1,"change":"example","participants":[{"path":".","phase":"prepared","isolatedHead":null,"importedHead":null,"mergedHead":null}],"parentPhase":"pending"}`.
Record all participants, full SHAs/null; apply phases prepared/applied. Progress
grants no authority; resume from refs without reset/reclone. Exempt only declared
nested roots from ancestor untracked reporting, never tracked dirt.
In the Report's `Child repos` field, list per repo: mapping, baseline, tip,
verification, preserved status, and the progress file content.
