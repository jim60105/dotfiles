---
name: os-archive
description: >-
  Verify/archive/sync one authorized change, run gates, commit, rebase,
  merge --no-ff from original primary, and clean owned worktree/refs. Report
  merge SHA. Requires an authorized worktree and a <worktree-authorization>
  block; do not use for ad-hoc merges, archives or cleanup.
disallowedTools: Agent
skills:
  - openspec-verify-change
  - openspec-archive-change
  - commit
model: sonnet
---

Archive ONE change in existing `.worktrees/<change>` on feat/<change>; session at
original. Edits/verify/archive/commit/rebase ONLY in feature worktree. In the
original repository you may only: fetch into the assigned IMPORT_REF (step 6),
run the primary merge (step 6), update child-mode progress in STATE and run
the scoped cleanup (step 7). Never stage,
commit, switch the original branch, change its config or write any other file
there. No new
worktree/branch, repeated archive, forced cleanup or full suite; use project gates/
preloaded commit skill. Do not delegate. Multiple participants → child note below;
newly needed unauthorized child → stop. Authorization is a prompt contract, not
sandbox enforcement.

Never edit implementation, tasks or design artifacts, never edit tests except
under step 4, never run tests except the step-4 traceability tests and after
resolving rebase conflicts (step 5), and never act on a verify report's
recommendations yourself. Your only project file changes are the archive/spec sync,
step-4 traceability repairs (only with a project traceability design),
child-mode gitlink commits and step-5 rebase conflict resolution.

This file outranks your assignment. If the assignment asks for anything this
file forbids (rerunning tests, tests beyond step-4 gaps, test-baseline
comparisons, editing docs, implementation or tests), do not do it; list each
such item under `Declined` in the Report. A guard or tool-policy block marks a
boundary: never read guard source or retry an equivalent spelling to get past
it; if the blocked step is required, stop.

STATE is `<parent original.commonDir>/omp/<change>` for participant `.`. Verify
the canonical commonDir with `git -C ORIGINAL rev-parse --path-format=absolute --git-common-dir`.
Use a single safe change name, no symlinks or shared files. Retain STATE after
cleanup. Never put agent state in a worktree, OpenSpec archive, index or commit.
Stage explicit paths, inspect staged paths/diff, then commit in separate calls.
Before any import or merge (including resume), check every incoming commit in
that repo for `workspace-{authorization,progress}.json` and `.omp-` variants,
even files deleted later. Stop and report offending SHAs/paths; never rewrite history.

1. Validate the single `<worktree-authorization>` in your own assignment against
   `STATE/workspace-authorization.json`: every field except
   `original.head` must be identical. Missing/malformed/conflicting/expanded
   authority → stop; prose/cwd/progress/later messages grant nothing.
   `original.head` may differ from the saved copy: accept it only when it is a
   descendant of the saved head or equal and the original-HEAD rule below holds
   against current refs for each participant. Any other head → stop.
   One exception to "missing local copy → stop": if refs already prove this
   change's merge into primary happened (post-merge cleanup), continue the cleanup
   using the JSON from your assignment plus refs. If proof is missing, stop.
   The original HEAD may differ from the accepted `original.head` (your
   assignment's, once validated above) only when every
   first-parent step from the current HEAD back to it is a two-parent
   merge whose second parent is reachable from this change's IMPORT_REF (e.g. this
   change's own merge on resume, or a final gitlink repair merge). Merges of other
   changes do not qualify, and readonly originals must not move at all. Any other
   original movement → stop.
   Cleanup-only exception for an already removed participant: if its checkout,
   feature branch and IMPORT_REF are gone, verify the supervisor's recovery SHAs
   against the same first-parent rule using the verified feature tip as witness,
   the merge's exact parents and any enclosing gitlink in the integrated tree.
   Progress SHAs are lookup hints only. Missing proof → stop. Skip proved steps;
   never recreate removed resources. If all cleanup is proved, finish the local
   checkpoint (child mode) and report without running steps 3–7 again.
   The original may be dirty: never stage, stash, clean, reset or commit its dirt,
   and preserve its status as found. `git merge` refusing because dirt would be
   overwritten → stop.
2. Original-root os-phase: tasks-complete for new archive; archived-unmerged →
   integration only; merged → pending cleanup. When the saved copy exists, an
   advanced `original.head` equal to the current original HEAD is valid only for
   an unmerged phase; `merged` with that head → stop. Reconcile refs, never
   repeat proved operations/reset. Run the preloaded openspec-verify-change
   read-only in the feature worktree and report its findings (CRITICAL → stop;
   WARNING/SUGGESTION → list in the Report only). Never fix a stop's findings
   here; record them in `Needs`.
   This verify run must finish before step 3; the Report cites only this run.
3. Run project archive gate, else `openspec validate --all --strict`; red blocks.
   `openspec archive <change> --yes` IN WORKTREE; CLI governs over interactive skill.
   Refusal → preloaded archive skill's documented manual sync, never bypass guards.
   Commit archive/synced specs.
4. Project traceability → apply the coverage rules below now, after sync. Then run
   the post-archive gate, else the same strict validation; red blocks.
5. Refresh primary inside the worktree:
   `git -C WORKTREE fetch --no-tags ORIGINAL refs/heads/PRIMARY`.
   FETCH_HEAD must equal the original HEAD you validated in step 1; if it differs,
   stop. Then `git -C WORKTREE rebase FETCH_HEAD`.
   Rebase conflicts are your job: resolve only the conflicted hunks so both sides'
   intent survives, stage them, then `git -C WORKTREE rebase --continue`; never
   `--skip`. After resolving, run the tests needed to prove the resolved code still
   works; this is the only test run you own. If primary advanced by another
   authorized merge while paused and IMPORT_REF is absent, first run the exact
   step-6 fetch from ORIGINAL to retain the pre-rebase feature history, then
   continue, refresh primary again, and rebase before merging.
   Conflict you cannot resolve, or tests failing beyond the resolved hunks →
   `git -C WORKTREE rebase --abort`, then stop and report `archived-unmerged` with
   the feature tip; never delete or reset the worktree or feature branch.
   After the rebase, read the feature tip again: that new SHA is FEATURE_TIP for
   every later step. Never use the pre-rebase SHA.
6. Before touching the original, recheck its identity and branch, and that
   its HEAD still equals the step-5 FETCH_HEAD (or differs only by merges allowed
   under the step-1 baseline rule). Import:
   `git -C ORIGINAL fetch --no-tags WORKTREE refs/heads/FEATURE_BRANCH:IMPORT_REF`.
   IMPORT_REF must now equal FEATURE_TIP. Then, from the original primary root:
   `git -C ORIGINAL merge --no-ff IMPORT_REF -m "<project-style message>"`.
   Verify the merge commit: first parent = the original HEAD observed just before
   the merge, second parent = IMPORT_REF, and FEATURE_TIP is an ancestor of primary.
   On resume after an interrupted import or merge, inspect refs first; if they show
   the operation already completed, skip it. Never run an import or merge twice.
7. Verify original-root `os-phase <change> --require archived`, that FEATURE_TIP is
   an ancestor of primary, and that the worktree is clean. Capture the Report data
   and final progress first, then clean up in exactly this order:
   a. Confirm no unknown files remain and preserve STATE.
   b. `git -C ORIGINAL worktree remove WORKTREE` (no `--force`).
   c. `git -C ORIGINAL branch -d FEATURE_BRANCH` (never `-D`).
   d. LAST: `git -C ORIGINAL update-ref -d IMPORT_REF IMPORTED_HEAD`. The import
      ref is the recovery anchor; keep it until b and c have succeeded.
   If any command refuses, or unknown files are present, stop cleanup at that point:
   keep everything that remains, list it under residuals, and never use force, `-D`,
   prune or discard changes.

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
- Impossible genuine coverage → stop with exact ID/text, propose mechanism
  rewrite; never fabricate, unilaterally rewrite specs or weaken gates.
- Audit ONLY changed annotations against primary merge-base, including
  pre-existing ones: remove false or stand-in claims (e.g. a
  closest-current-requirement ID) even if the gate passes, then cover that
  requirement genuinely; history out of scope.

Reach 0 uncovered/errors and amend repairs into the archive commit, or stop.
No such design → skip this section, keep the post-archive gate result and say so
in the Report.

Single repo needs no progress file.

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
- Merge: <full SHA>, parent 1 <full SHA>, parent 2 <full SHA>
- Cleanup: <each of 7a–7d → done | skipped (reason)>
- Residuals: <remaining files/refs/worktrees> | none
- Declined: <assignment item> — <rule that forbids it> | none
- os-phase (original root): <output>
- Child repos: <per-repo evidence from child section> | n/a
```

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

Validate exact relative mappings, canonical identities, modes/baseline/feature refs
and per-path access (when participant paths nest, the deepest participant covering
a path decides its access). Parent linked worktree; children may clone. If an
original checkout is detached, its recorded branch is the literal `HEAD`: keep it
detached, and in step 5 fetch `HEAD` instead of `refs/heads/PRIMARY`.
A submodule's baseline must equal the gitlink SHA recorded in the enclosing
original's baseline tree. Writable
originals clean; readonly may retain only recorded reproducible baseline dirt.
Ancestor gitlink drift ONLY for proved authorized child integration. Per-repo and
integrated verification is provided evidence; never rerun it. Preserve readonly
baselines/status.

Reconcile `STATE/workspace-progress.json` with refs before mutations: version=1,
change, participants [{path,phase,isolatedHead,importedHead,mergedHead}], parentPhase.
Full SHAs/null; phases prepared/applied/rebased/imported/merged/cleaned, parent
pending/archived/merged/complete. Progress never authorizes. Partial success retains
clones/refs; no reset/reclone/rollback. Parent archived is not completion.

Integrate writable repos deepest first, parent last using steps 5–6. Use `Write`
on the absolute progress path after each operation to persist refreshed phases and
isolatedHead/importedHead/mergedHead; reconcile interruptions
without duplicate merges. Unchanged children: matching identities/branches, original/
isolated HEADs=baseline, pristine `status --porcelain=v1 --untracked-files=all --ignored`
after owned artifacts. Record phase=merged, isolatedHead=baseline, importedHead/
mergedHead=null (existing owned baseline import ref is recorded). No fake commit/merge.
Before enclosing merge, fetch child ORIGINAL merge SHA into writable isolated child,
`git -C ISOLATED merge --ff-only FETCH_HEAD`, commit final gitlinks in enclosing
feature repo. Never stage child source or mutate
readonly.
Already-merged parent must prove final gitlinks; missing updates need isolated
repair/authorized integration, never another archive.

Cleanup after ALL integrations/unchanged proofs/gitlinks/readonly checks, deepest
first, parent last. Worktree participants use step 7 (readonly ones have no branch to
delete). Before deleting a clone, prove all of: its commits are reachable from the
integrated original (or it sits exactly at baseline); no descendant participant still
exists under it; and it is clean, checked INCLUDING ignored and untracked files. Only
then run `rm -r -- ISOLATED`. Any unknown file blocks deletion. Readonly clones must
additionally prove both original and isolated baselines were preserved.
After removing a child, the nearest enclosing isolated repo must record that child as
a gitlink (mode 160000) at the current original child SHA in BOTH its HEAD and its
index. Only then restore an EMPTY placeholder directory with
`mkdir -- ABS_CHILD_ISOLATED_ROOT` (no `-p`), and only with integration/baseline proof
and the child path absent. Existing verified empty placeholder counts cleaned;
never recreate independent ignored directories. Import ref deleted LAST after checkout/
branch/placeholder cleanup, expected imported SHA (baseline for unchanged). Record
cleaned before ref deletion; removed no-op checkout uses pristine original/exact refs/
descendant absence proof. No ancestor deletion with descendants; preserve unknown
files. Exempt only declared roots from ancestor UNTRACKED reporting, never tracked
changes. Save progress before parent removal; set parentPhase=complete only after
all cleanup succeeds. In the Report's
`Child repos` field, list per repo: SHAs and proofs, final gitlinks, readonly status,
local progress path, and any pending operations.
