# Review loop

A reviewer with a fresh context reviews the change, you answer its findings,
and it re-checks, for at most 3 rounds. The reviewer never edits.

## Pick the reviewer

- **Default**: a fresh subagent on your own model.
- **Named**: when the `/work` request names a reviewer ("use fable as a
  reviewer", "use gpt 6.2 medium on personal profile as a reviewer"), read
  three parts from it: the model, the reasoning effort, the profile. Unnamed
  parts take the reviewer's own defaults. Map loose names ("fable", "gpt 6.1")
  to the exact ID the route lists; when two IDs fit, take the latest.

Route a named reviewer through the first of these that runs that model, with
the requested effort and profile:

1. **The harness's or ADE's delegation tool** (T3 Code's, with effort and
   profile in its options), when the session has one.
2. **The model's provider CLI**, non-interactive and read-only:
   - Codex: `codex exec -s read-only --ephemeral -C <repo> -m <model>
     -c model_reasoning_effort=<effort> -o <reply-file> "<brief>" < /dev/null`
     (without the stdin redirect it waits on input and hangs)
   - Claude: `claude -p --permission-mode plan --model <model> --effort
     <effort> "<brief>"`

   A profile picks the CLI's home from `~/.config/agentrc/profiles.json`:
   `personal` is the plain home (`~/.codex`, `~/.claude`), `work` the `-work`
   one. Pass it as `CODEX_HOME` or `CLAUDE_CONFIG_DIR`.
3. **A native subagent** with a model override, when your own provider offers
   the model.

Resolve a named reviewer during step 1, while the user is present: run one
trivial prompt through the route. When it fails, ask then. Use the reviewer the
user named or ask; never substitute another model.

## Round 1 brief

The reviewer has no history, so the brief carries everything:

```
Review only. Do not edit, commit, push, comment on PRs, or start subagents.
Call the Skill tool with "review" and apply it to this change.
Repo: <abs path>  Base: <sha>  Diff: git diff <base>  (and untracked files)
Goal: <goal>  Done when: <conditions>  Out of scope: <scope>
Proof so far: <commands and results>
Hold the change to the smallest that meets the goal. Flag code, guards and
tests the goal does not need. Ask for a test only when you name the realistic
regression it guards and why existing checks miss it.
blocker = the goal's case is wrong. should = a real bug callers will hit.
nit = everything else.
Reply:
VERDICT: APPROVE or CHANGES
R1 [blocker|should|nit] <file>:<line> <claim>. Fix: <suggestion>
```

## Answer each finding

Check every finding and its severity yourself; a rare case or a bare "add a
test" is a nit whatever its label.

- **Agree**: the smallest fix, proved. Prefer deleting or narrowing code over
  adding it. No new test for a nit.
- **Disagree**: say why, with file:line or output.
- **Nit or out of scope**: decline in one line; list it as a follow-up.

Keep a ledger: id, severity, outcome (`fixed`, `disputed`, `declined`).

## Next round

Run one only while a blocker or should is open, or behaviour code changed
since the last verdict. Send the round 1 brief, the ledger, and the change
since the last round; ask the reviewer to check only open ids and changed
code, marking each id `resolved` or `still open: <reason>`.

## Stop

- **Agreed**: APPROVE on the current diff, or only nits left.
- **Budget spent** with a should still disputed: carry on, and put both sides
  in two lines each under the PR's Evidence.
- **Budget spent** with a blocker open: ask the user.

Add to the PR's Evidence: `Review: <N> rounds, <reviewer>, <verdict>`.
