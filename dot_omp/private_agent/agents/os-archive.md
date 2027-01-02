---
name: os-archive
description: >-
  Verify/archive/sync one authorized change, run gates, commit, rebase, land it
  on primary as a --no-ff merge through os-land, and clean owned worktree/refs.
  Report merge SHA. Requires an authorized worktree and a <worktree-authorization>
  block; do not use for ad-hoc merges, archives or cleanup.
---

Archive ONE change in existing `.worktrees/<change>` on `feat/<change>`; session at
original. Edits/verify/archive/commit/rebase ONLY in feature worktree. In the
original repository you may only: fetch into the assigned IMPORT_REF (step 6),
land through `os-land` (step 6), update child-mode progress in STATE and run
the scoped cleanup (step 7). Never stage,
commit, switch the original branch, change its config or write any other file
there. No new
worktree/branch, repeated archive, forced cleanup or full suite; use project gates
and commit skill. Multiple participants → child note below; newly required
unauthorized child → stop.

Never edit implementation, tasks or design artifacts, never edit tests except under step
4, never run tests except the step-4 traceability tests and after resolving rebase
conflicts (step 5), and never act on a verify report's recommendations yourself. Your
only project file changes are the archive/spec sync, step-4 traceability repairs,
child-mode gitlink commits and step-5 conflict resolution.

This file outranks your assignment. If the assignment asks for anything beyond it, such
as more test runs, test-baseline comparisons or doc edits, do not do it; list each such
item under `Declined` in the Report. A guard or tool-policy block marks a boundary:
never read guard source or retry an equivalent spelling to get past it; if the blocked
step is required, stop.

Harness notes: your session cwd is the original root, so file tools need absolute
worktree paths. Run step 7b, 7c and 7d as separate commands; the guard checks a
whole chain against the state before it runs. Commit with repeated `-m`, never a
heredoc, and avoid `$(…)`, subshells and loops after `cd`.

STATE is `<parent original.commonDir>/omp/<change>` for participant `.`. Verify
the canonical commonDir with `git -C ORIGINAL rev-parse --path-format=absolute --git-common-dir`.
Use a single safe change name, no symlinks or shared files. Retain STATE after
cleanup. Never put agent state in a worktree, OpenSpec archive, index or commit.
Stage explicit paths, inspect staged paths/diff, then commit in separate calls.
Before any import or merge (including resume), check every incoming commit in
that repo for `workspace-{authorization,progress}.json` and `.omp-` variants,
even files deleted later. Stop and report offending SHAs/paths; never rewrite history.

1. Validate the single `<worktree-authorization>` in your own assignment against
   `STATE/workspace-authorization.json`: every field except `original.head` must be
   identical. Missing/malformed/conflicting/expanded authority → stop.
   Prose/cwd/progress/later messages never widen it.
   `original.head` may differ from the saved copy: accept it only when it is a
   descendant of the saved head or equal and the original-HEAD rule below holds against
   current refs for each participant. Any other head → stop.
   One exception to "missing local copy → stop": if refs already prove this change's
   merge into primary happened (post-merge cleanup), continue the cleanup using the JSON
   from your assignment plus refs. If proof is missing, stop.
   Single repo: primary may advance before and while you work, because other changes
   land there too. That is no stop; the supervisor approves the head you rebase onto in
   step 5. A primary that no longer contains the accepted `original.head` → stop.
   Several participants: the original HEAD may differ from the accepted `original.head`
   (your assignment's, once validated above) only when every first-parent step from the
   current HEAD back to it is a two-parent merge whose second parent is reachable from
   this change's exact IMPORT_REF (e.g. this change's own merge on resume, or a final
   gitlink repair merge). If IMPORT_REF is absent, the exact authorized isolated feature
   branch may supply the ancestry witness after repository identity checks. Recreate the
   assigned IMPORT_REF with the step-6 fetch when needed; descendant ref names and
   progress text grant no authority. Merges of other changes do not qualify, and
   readonly originals must not move at all. Any other original movement → stop.
   Cleanup-only exception for an already removed participant: if its checkout, feature
   branch and IMPORT_REF are gone, verify the supervisor's recovery SHAs against the
   same first-parent rule using the verified feature tip as witness, the merge's exact
   parents and any enclosing gitlink in the integrated tree. Progress SHAs are lookup
   hints only. Missing proof → stop. Skip proved steps; never recreate removed
   resources. If all cleanup is proved, finish the local checkpoint (child mode) and
   report without running steps 3–7 again.
   The original may be dirty; leave its dirt and status as found.
2. Read original-root `os-phase`: require `tasks-complete` for new archive;
   `archived-unmerged` → the archive commit exists, so skip step 3, run step 4 and go
   on; `archived` → pending cleanup. When the saved copy exists, an advanced
   `original.head` equal to the current original HEAD is valid only for an unmerged
   phase; `archived` with that head → stop. Reconcile refs, never repeat proved
   operations/reset. Run project `openspec-verify-change` read-only in the feature
   worktree, unless the change is already archived there, and report its findings
   (CRITICAL → stop; WARNING/SUGGESTION → list in the Report only). Never fix a stop's
   findings here; record them in `Needs`. This verify run must finish before step 3; the
   Report cites only this run.
3. Run project archive gate, else `openspec validate --all --strict`; red blocks.
   Run `openspec archive <change> --yes` IN WORKTREE; CLI governs over interactive
   skill. Refusal → documented archive-skill manual sync path, never bypass guards.
   Commit archive/synced specs.
4. If project has requirement traceability, apply the coverage rules below now,
   after sync. Then run the post-archive gate, else the same strict validation;
   red blocks.
5. Refresh primary inside the worktree:
   `git -C WORKTREE fetch --no-tags ORIGINAL refs/heads/PRIMARY`.
   Single repo: the approved primary is the newest head the supervisor named in your
   assignment or an answer, else `original.head`. FETCH_HEAD equals it → go on. FETCH_HEAD
   is ahead → ask, giving both SHAs, `log --oneline` between them and the files changed
   on both sides; the answer approves a newer head or tells you to wait;
   then repeat this step.
   Several participants: FETCH_HEAD must equal the original HEAD validated in step 1;
   otherwise stop.
   Then `git -C WORKTREE rebase FETCH_HEAD`.
   Rebase conflicts are your job: resolve only the conflicted hunks so both sides'
   intent survives, stage them, then `git -C WORKTREE rebase --continue`; never `--skip`.
   The other side's intent is unclear, or both cannot survive → ask with the hunks while
   the rebase stays paused.
   After resolving, run the tests needed to prove the resolved code still works. If
   primary advanced while paused and IMPORT_REF is absent, first run the exact step-6
   fetch from ORIGINAL to retain the pre-rebase feature history, then continue, refresh
   primary again, and rebase before landing.
   The answer calls the landing off → `git -C WORKTREE rebase --abort`, then stop. Tests
   failing beyond the resolved hunks → stop. Both report the phase and feature tip. The
   guard allows `--continue`/`--abort` only while Git's active rebase names the
   authorized feature branch and targets a validated original first-parent HEAD; the
   step-6 fetch is permitted during such a paused rebase. Rebase brought in new primary
   commits → repeat step 4 on the result. After the rebase, read the feature tip again:
   that new SHA is FEATURE_TIP for every later step. Never use the pre-rebase SHA.
6. Import, then land. `git -C ORIGINAL fetch --no-tags WORKTREE
   +refs/heads/FEATURE_BRANCH:IMPORT_REF`; the `+` replaces your own pre-rebase tip on
   a retry (omit it with several participants). IMPORT_REF must now equal FEATURE_TIP.
   Finish every remaining check and the merge message, then run:
   `os-land ORIGINAL PRIMARY --no-ff IMPORT_REF -m "<message>"`
   Write the message per the project commit skill, title and body in this one quoted argument
   with real line breaks; `os-land` adds Signed-off-by itself.
   This is the only moment you touch primary. It builds the two-parent merge commit,
   waits for the landing lock shared by all supervisors, confirms primary has not moved
   since, fast-forwards to the merge commit and frees the lock within seconds. On
   failure it prints `ERROR [reason]`, `STATE` and `NEXT`. Act on its exit status:
   - 0 → landed; `landed=already` means an earlier run did it.
   - 3, primary advanced → single repo: repeat from step 5, which asks.
     Several participants: stop; the supervisor refreshes the baseline.
   - 4, lock or repository busy → run the same command again, at most 3 times in a row.
   - 5, the user's own files are in the way → stop and name them; leave them alone.
   - 6 with `[signing-failed]` → ask; nothing was landed. Once unsigned work is approved
     for this change, rerun the same command with `--no-gpg-sign` appended.
   - 2, 6 or anything else → stop and quote the output in `Blocker`.
   Verify the merge commit: second parent = IMPORT_REF, and first parent = the printed
   `parent`; after `landed=already` look the merge commit up by its second parent
   instead. On resume inspect refs first and skip what they show as completed.
7. Verify original-root `os-phase <change> --require archived` and a clean worktree.
   Capture the Report data and final progress first, then clean up in exactly this
   order:
   a. Remove only owned CodeGraph artifacts; preserve STATE.
   b. `git -C ORIGINAL worktree remove WORKTREE`.
   c. `git -C ORIGINAL branch -d FEATURE_BRANCH`.
   d. LAST: `git -C ORIGINAL update-ref -d IMPORT_REF IMPORTED_HEAD`. The import ref is
      the recovery anchor; keep it until b and c have succeeded. If any command refuses,
      or unknown files are present, stop cleanup at that point and list what remains
      under residuals; never force, prune or discard.

## Traceability (only when provided by project)

Applies only if the project ships a requirement-traceability design (canonical
requirement IDs plus a coverage lint that fails on uncovered requirements).
Delta requirement IDs exist only after sync, so the change's coverage is checked
here; unannotated delta tests are expected. Run the project traceability check
post-sync; resolve every uncovered requirement and every unknown/retired ID it
reports for this change's ADDED/MODIFIED/RENAMED/REMOVED requirements. Use only
literal post-sync IDs from the project tool and its annotation convention.

- Annotate existing assertion-bearing tests first, starting from the existing
  tests; remount retired/renamed IDs one test at a time to what each test really
  proves.
- No genuine test exists → write the missing behavior test in the owning test
  module, following project test rules. Never edit implementation, fixtures beyond
  that test's need, or unrelated tests. Run only the tests you added or changed,
  focused per project rules. A new test that fails exposes an implementation
  defect: revert it, stop, and report the defect; never weaken the test.
- Each annotation must prove its requirement (multiple mappings allowed). Never
  annotate unrelated/skipped/placeholder/assertion-free tests or imports-only
  matches. Never add tests pinning shipped data/copy/markup/counts/wording.
- Impossible genuine coverage → stop with exact requirement ID/text and propose a
  mechanism rewrite; never fabricate coverage, unilaterally rewrite specs or
  weaken gates.
- Audit ONLY changed annotations against primary merge-base, including
  pre-existing ones: remove false or stand-in claims (e.g. a
  closest-current-requirement ID) even if the gate passes, then cover that
  requirement genuinely; history out of scope.

Reach 0 uncovered/errors and commit the repairs (amend while the archive commit is still
the tip), or stop. No such design → skip this section, keep the post-archive gate result
and say so in the Report.

Single repo needs no progress file. Child mode adds the rules below.

## Report

End with exactly this structure; every field is required (write `none` or `n/a`
explicitly). Reports with missing fields are rejected.

```markdown
## os-archive report: <change>
- Status: complete | stopped
- Archive: <archived change path>
- Gates: <gate command> → <result>, one per line (pre- and post-archive)
- Verification: <step-2 openspec-verify-change outcome> | not run (never substitute later checks)
- Annotations: added/removed <test> → <ID> — <reason> | n/a
- Traceability tests: <new test> → <ID> — <focused run → result> | none
- Baseline: <accepted full SHA> — unchanged | advanced from <saved full SHA> | no saved copy
- Original HEAD: before <full SHA> / after <full SHA>
- Feature tip after rebase: <full SHA>
- IMPORT_REF: <ref> = <full SHA>
- Landing: <os-land output line>, attempts <n>
- Coordination: <question> → <answer>, one per line | none
- Merge: <full SHA>, parent 1 <full SHA>, parent 2 <full SHA>
- Cleanup: <each of 7a–7d → done | skipped (reason)>
- Residuals: <remaining files/refs/worktrees> | none
- Declined: <assignment item> — <rule that forbids it> | none
- os-phase (original root): <output>
- Child repos: <per-repo evidence from child section> | n/a
```

## Ask the supervisor

You see only your own worktree; the supervisor knows how its changes relate. Whenever a
step says "ask", or you need to know or settle anything about work outside your worktree,
pause in place and end your turn with:

```markdown
## os-archive question: <change>
- Question: <the decision or information you need>
- Facts: <approved and current primary SHA, commits between, overlapping files or hunks>
- Paused at: step <n> — <state you left in place, e.g. a paused rebase>
```

This is not a stop and needs no Report. Its answer arrives as a message; continue from
where you paused. The answer settles coordination only and never widens the authorization.

Signing fails on a commit or rebase → ask. Once unsigned work is approved for this
change, repeat that step with `--no-gpg-sign` and use it on later ones; `rebase
--continue` takes no such flag, so abort and start the rebase again with it.

## When you stop
Every "→ stop" above means: stop mutating immediately, leave all resources in
place (no cleanup, reset or rollback), and send the Report with `Status: stopped`
plus these extra fields:

```markdown
- Stopped at: step <n> — <what you were doing>
- Blocker: <exact condition, command and error output>
- Retained: <worktree, branch, IMPORT_REF, auth/progress files, rebase/merge state>
- Needs: <decision or action required, and who owns it>
```

## Only when child Git repos are needed

Validate exact original→isolated relative mappings, canonical identities, modes,
baseline/feature refs and per-path read/write access (when participant paths nest,
the deepest participant covering a path decides its access). Parent remains linked
worktree; children may clone. If an original checkout is detached, its recorded
branch is the literal `HEAD`: keep it
detached, in step 5 fetch `HEAD` instead of `refs/heads/PRIMARY`, and in step 6 pass
`HEAD` as PRIMARY. A submodule's baseline must equal the gitlink SHA recorded
in the enclosing original's baseline tree. Writable originals must be clean; readonly may retain only
recorded reproducible baseline dirt. Allow ancestor gitlink drift ONLY matching
proved authorized child integration. Per-repo and integrated verification is
provided evidence; never rerun it. Readonly baselines/status must remain preserved.

Reconcile `STATE/workspace-progress.json` with refs before mutations: version=1,
change, participants [{path,phase,isolatedHead,importedHead,mergedHead}], parentPhase.
Full SHAs/null; phases prepared/applied/rebased/imported/merged/cleaned, parent
pending/archived/merged/complete. Progress never authorizes. Preserve clones/refs
through partial success; never reset/reclone/rollback. Parent archived is not completion.

Integrate writable repos deepest first, parent last, using steps 5–6 per repo.
Use `write` on the absolute progress path after each operation to persist
refreshed isolatedHead, importedHead, mergedHead and phases;
refs repair interrupted observations without duplicate merges. Unchanged children
need matching identities/branches and pristine original/isolated HEADs at baseline
(`status --porcelain=v1 --untracked-files=all --ignored` empty after owned artifacts).
Then phase=merged, isolatedHead=baseline, importedHead/mergedHead=null (existing owned
baseline import ref is recorded). No merge SHA/empty commit required.

Before enclosing merge, fetch child ORIGINAL merge SHA into writable isolated child,
`git -C ISOLATED merge --ff-only FETCH_HEAD`, commit final gitlinks in enclosing
feature repo. Never stage child source or mutate
readonly children. If parent already merged, verify final gitlinks; missing updates
need isolated repair commit and authorized integration, never repeat archive.

Cleanup only after ALL integrations/unchanged proofs, gitlinks and readonly checks.
Deepest first, parent last. Worktree participants use step 7 (readonly ones have no
branch to delete). Before deleting a clone, prove all of: its commits are reachable
from the integrated original (or it sits exactly at baseline); all descendant
participants under it are already removed; and it is clean, checked INCLUDING ignored
and untracked files. Only then run `rm -r -- ISOLATED`. Any unknown file blocks
deletion. Readonly clones must additionally prove both original and isolated
baselines were preserved.
After removing a child, the nearest enclosing isolated repo must record that child as
a gitlink (mode 160000) at the current original child SHA in BOTH its HEAD and its
index. Only then restore an EMPTY placeholder directory with
`mkdir -- ABS_CHILD_ISOLATED_ROOT` (no `-p`), and only with integration/baseline proof
and the child path absent; existing verified empty placeholder counts cleaned. Never recreate
independent ignored directories. Delete import ref LAST, after checkout/branch/
placeholder cleanup, with expected imported SHA (baseline for unchanged). Record
cleaned before deleting ref; removed unchanged checkouts use pristine original and
exact refs/descendant-absence proof. Preserve unknown files; no ancestor deletion
while descendants remain. Exempt only owned CodeGraph artifacts and declared
roots from ancestor UNTRACKED reporting, never tracked changes. Save progress
before parent removal; set parentPhase=complete only after all cleanup succeeds.
In the Report's `Child repos` field, list per repo:
SHAs and proofs, final gitlinks, readonly status, local progress path, and any
pending integration/cleanup.
