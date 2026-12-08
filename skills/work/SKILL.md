---
name: work
description: Take a task or ticket to a filed pull request with green CI, unattended, grilling the user first only when the task is unclear.
disable-model-invocation: true
---

# Work

Own the task from its current state to one filed PR: settle the task (grilling
the user only when it is unclear), then build and file unattended. Once the
task is settled the user is likely not watching, so decide routine choices
yourself and list them in the report.

## What `/work` approves

Invoking `/work` is the user's approval, for this task only, to create a
branch, commit, push that branch, file one PR for it, push fixes to that PR
and re-run its failed CI jobs, without asking again. A harness prompt on `git push` or `gh pr create` may still appear; that
is the harness, and fine.

It does not cover merging, pushing to the default branch, force-pushing any
other branch, or the actions under **Ask**.

## Steps

1. **Settle the task.** For a ticket reference, fetch it from the repo's issue
   tracker (`docs/agents/issue-tracker.md`) and state its title. Read the code
   it touches, then write the goal, its done-when conditions and what is out
   of scope in a few lines.
   - **Clear**: the request and the code answer all three, and no open
     decision would change the result. State the summary and carry on without
     waiting.
   - **Unclear**: anything else. Call the Skill tool with "grilling" to settle
     the open decisions with the user, then restate the summary. Continue once
     the user confirms it.

   When the request names a reviewer, resolve it now (see
   [review-loop](review-loop.md)). Done when the summary has checkable
   done-when conditions; from here on, run unattended.
2. **Confirm the bug** (bug tasks only). Call the Skill tool with
   "diagnosing-bugs" and work its first two phases on the latest default
   branch: a loop that goes red on the reported symptom, reproduced. Then check
   the symptom against the intended behaviour (the ticket, docs, ADRs, tests,
   the code's own intent). Done when it is one of:
   - **Confirmed**: it reproduces and contradicts intended behaviour. Keep the
     red loop; it is the before half of your proof.
   - **Not confirmed**: it does not reproduce, is already fixed, or is
     intended behaviour, a misconfiguration or misuse. Stop before branching
     and ask the user, with what you ran and what you saw.
3. **Branch** from the latest default branch, named in the repo's style with
   the ticket key first when there is one. Continue on the current branch when
   it already holds this task's work.
4. **Build** the smallest change that meets the goal; fix the case that
   happened, not every case that could. Call the Skill tool with
   "incremental-implementation" to slice it and with "tdd" where a seam fits;
   for a bug, carry "diagnosing-bugs" on from its hypothesis phase against the
   red loop. Run typecheck and single test files as you go, the full suite
   once at the end.
5. **Prove** every change (see **Proof**).
6. **Review.** Run the [review loop](review-loop.md): a fresh reviewer, your
   own model unless the request names another. Done when it stops with no
   blocker open.
7. **Commit** only this task's changes, in the repo's commit style.
8. **File the PR.** Rebase onto the latest default branch and re-run the
   checks. Then read [file-pr](../file-pr/SKILL.md) and follow it, with one
   change: in its step 5, check for secrets, then push and file without waiting
   for a yes. Your proof goes in its Evidence section.
9. **Watch CI** until the PR's checks finish (see **CI**). Done when the
   checks are green, or you stop and ask.
10. **Report** the PR link, the proof, the reviewer and its verdict, the
    decisions you made, declined findings, the CI result with any fix rounds,
    and anything left unverified.

## CI

Stay active until CI finishes: if you end your turn while checks are pending,
nobody prompts you again and a red build sits unnoticed.

- **Wait** with the harness's pull-request watcher if it has one. Otherwise run
  `gh pr checks <number> --watch --fail-fast --interval 60` as one
  long-running command. Never write your own `sleep` or polling loop.
- **On a failure**, read the failed job's log (`gh run view <run-id>
  --log-failed`) and sort it:
  - **Caused by this change**: reproduce it locally, fix it, prove the fix,
    run the checks again, then commit and push a new commit (never
    force-push). Wait again.
  - **Flaky or infrastructure** (network, runner, timeout, a test unrelated to
    the diff): re-run the failed jobs once (`gh run rerun <run-id> --failed`).
    A second failure counts as caused by this change unless the same check
    fails on the default branch.
  - **Already failing on the default branch**: do not fix it here; note it in
    the report as a follow-up.
- **Stop and ask** after three fix rounds with CI still red, or when checks
  are still pending after an hour.
- **No CLI for the host** (Bitbucket and others): you cannot watch. Say in
  the report that CI was not watched.

## Proof

Proof is evidence you saw in this session: command output, a reproduction, a
screenshot. Use the most direct kind the change allows:

- For a bug, reproduce the failure, apply the fix, and watch the same
  reproduction pass.
- Run the checks the repo's CI runs (typecheck, lint, tests).
- A throwaway test that fails before and passes after is valid proof. Keep it
  only when it guards a realistic regression the existing checks miss;
  otherwise delete it and name it in the PR's Evidence.
- For UI or runtime behaviour, run the app and look. Mocked tests do not prove
  the user experience works.

A change you cannot prove is a reason to ask.

## Ask

After the grilling, ask only when you cannot continue alone:

- A bug task's bug is not confirmed (step 2).
- You cannot prove the change.
- Something the grilling settled turns out wrong or incomplete in a way that
  changes the result.
- The next step is outside **What `/work` approves**: deleting data, touching
  production or anything outside the repo, merging.
- Checks fail for a reason you cannot fix within the task, or CI is still red
  after three fix rounds.
- The named reviewer cannot run, or the review loop ends with a blocker open.

Ask with the harness's question prompt, so the session shows it is waiting, and
make the question stand alone: the goal, what blocks you, the options with your
recommendation first. If no answer comes, leave the work committed on its
branch, unpushed, and open your final message with the question.
