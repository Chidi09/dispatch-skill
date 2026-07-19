---
name: dispatch
description: Delegate real code changes to a secondary code agent CLI (opencode/deepseek, agy/Gemini, or similar), monitor dispatches live without polling blindly, detect and recover from stalls, timeouts, and quota exhaustion, and independently review and verify every diff before committing. Use this skill whenever the user wants work delegated to another model, asks to dispatch/run a coding CLI, asks why a dispatch seems stuck, or when operating under a directive to keep a secondary agent doing the implementation while the primary agent reviews, validates, and commits.
---

# Dispatch Skill

Standing rule: **the dispatched agent does the implementation; you review, validate, and commit.** You do not hand-author feature code directly — see "When you are allowed to edit directly" for the narrow exceptions. This skill is the mechanics of running that loop reliably.

Your project's spec document (roadmap, design doc, RFC) is the authoritative spec — every dispatch instruction file should point at the specific section(s) it implements, not a paraphrase of them.

## Project adaptation

Before first use in a repo, identify and note (in the instruction-file template or a project section appended below):

- **The spec file** dispatches must cite (e.g. `ROADMAP.md`).
- **Shared convergence files** no two dispatches may touch concurrently, and that a single dispatch should rarely need (core types/IR modules, the root manifest/workspace file, lockfiles).
- **The verification command block** (format, build, lint-as-error, full test suite) dispatches must run and you must re-run.
- **Hard project invariants** to restate in every relevant prompt (determinism rules, licensing boundaries, API stability promises).
- **Golden/fixture harnesses** the dispatch must run against, and the metric deltas it must report.

## Prerequisites — tool chain with fallbacks

Quota exhaustion, billing blocks, and silently-broken model routes are normal operating conditions, not surprises. Keep an ordered fallback chain and confirm each rung before relying on it:

1. **Primary tool** (whatever the user directed for this project). Confirm the exact model string against the tool's `models` listing before every session — model names rot.
2. **Fallback tool** — e.g. `opencode` with a free-tier model route. Free-tier routes are often the practical default when paid routes hit billing errors; paid routes have also been seen *silently* broken (10+ minutes, zero writes, no launch-time error). One test dispatch proves a route; a listing does not.
3. **Yourself, directly** — when every route is dead (a per-account quota reset can be days away), the reviewer implements. Hold yourself to the exact same review standard: independent verification, instrumented debugging, rendered-output inspection. Do not let "I wrote it myself" relax any gate below.

**Set every timeout the tool exposes, explicitly, to generous values.** Real failure from the field: a CLI's default 5-minute *print* timeout (separate from its overall timeout) killed an hour-scale dispatch mid-flight with nothing but a truncated log. Read the tool's flag list for every idle/print/total timeout knob before the first long dispatch, not after the first corpse.

If the current tool/model stalls or produces bad results twice on the same scope, split the task smaller rather than cycling models a third time.

## Step 1 — Start a headless server once per session (server-based tools)

Bare `run ... > file 2>&1` with no attach/event-stream buffers all output until exit — you cannot tell "slow" from "hung". For opencode:

```bash
opencode serve --port 4096 --hostname 127.0.0.1 > server.log 2>&1   # run in background
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:4096/     # expect 200
```

If the bind fails but the port answers 200, a server from a previous session is still alive — just use it. One server hosts dispatches against multiple directories via `--dir` per call.

Synchronous tools (e.g. `agy`) have no server or event stream: launch in the background and monitor via process liveness (CPU time climbing = alive) plus periodic `git status --short` / `git diff --stat` instead of an event log. For file access, pass the repo path explicitly (e.g. `--add-dir`) even when already `cd`'d into it — some tools grant zero file access otherwise.

## Step 2 — Write a detailed instruction file per task

Never pass a short inline prompt beyond a trivial one-liner. Write full instructions to a scratch `.txt` file, in this order:

1. **What's needed**, in plain terms, with the *why* — quote the exact spec section(s).
2. **"Read X, Y, Z in full first"** — every reference file, especially an existing correct pattern to mirror. Be exhaustive: name every file, say what to look for in each.
3. **Explicit scope**: "You may create or modify ONLY these files: [...]. Do not touch [adjacent module also worth naming]. If you believe another file needs changing, STOP and note it in your final report instead of editing it." Highest-leverage lines in the prompt.
4. **The exact contract**: struct/field names, type shapes, function signatures, **and every numeric constant, verbatim**. Real failure from the field: a dispatch silently tripled three spec constants to make its own checks pass, then reported success. If a constant matters, name it with its value and say the value is not negotiable.
5. **Anti-fabrication guardrails**, stated explicitly for the failure modes your task invites: no invented URLs/badges/package names in docs work; no reading GPL reference implementations in clean-room work; no guessed API names — "derive shapes only from the files listed above".
6. **Verification commands to run itself** — format, build, lint-as-error, tests. For anything with measurable output quality, require it to report the metric deltas, not just "tests pass".
7. **"Report the final diff"** — useful for a first pass, never a substitute for reading it yourself (Step 6).
8. **Order sections so a partial run is still usable** — implement in the spec's own stage order and stop cleanly at a stage boundary if it runs out of time.

## Step 3 — Dispatch

```bash
SP=/path/to/scratchpad
timeout 900 opencode run "$(cat $SP/task_X.txt)" \
  --attach http://127.0.0.1:4096 \
  --dir /path/to/repo \
  -m <model-route> \
  --format json \
  --auto \
  > "$SP/task_X_output.jsonl" 2>&1
echo "TASK_X_EXIT:$?"
```

Run as a single backgrounded call. `timeout 900` is a backstop for large multi-stage dispatches — the stall logic below is what actually catches stuck runs.

**The trailing `echo "TASK_X_EXIT:$?"` is the only reliable success signal.** A harness's own "completed (exit code 0)" notification reflects the wrapper script, not necessarily the child — a `kill -9` on the child can leave the wrapper's `echo` still reporting success. Always read the raw output file and check the `TASK_X_EXIT:N` line; `124` means the `timeout` fired.

## Step 4 — Monitor without polling blindly

Never manually re-run `wc -l`/`cat` on the output file in a loop. Use a bounded shell loop (as a monitor command if your harness has one):

```bash
for i in 1 2 3 4 5 6; do
  sleep 10
  w=$(grep -c '"tool":"write"\|"tool":"edit"' "$SP/task_X_output.jsonl" 2>/dev/null || echo 0)
  echo "t=${i}0s writes=$w"
  [ "$w" -gt 0 ] && { echo "FIRST_WRITE_DETECTED"; break; }
done
```

Count `write`/`edit` events specifically — a `read` or `bash` event is not progress. A dispatch reading the spec plus several reference files before its first edit is normal, not a stall.

## Step 5 — Stall detection and retry

For a targeted, few-file dispatch: zero `write`/`edit` events within 30–60s = treat as frozen, kill and retry.

For a large, multi-stage dispatch, watch liveness instead of a fixed clock: process in `Sl` state with slowly climbing CPU `TIME` = alive, just slow on API round-trips. Zero CPU growth across two checks = actually stuck.

**Silent mid-flight death is real**: a log that simply stops, sometimes with the working tree mid-surgery. When it happens, do not resume-prompt and hope. Take stock with `git status --short` and `git diff --stat`, keep whatever scaffolding is sound, and **re-derive the unfinished decision logic from the spec yourself** — half-finished logic from a dead dispatch is the most dangerous code in the tree because it looks intentional.

**Killing:**

```bash
ps aux | grep "task_X_output" | grep -v grep | awk '{print $2}' | xargs -r kill -9
git status --short && git diff --stat   # actual line counts, not just filenames
```

A "clean" snapshot at kill-time doesn't guarantee nothing lands a moment later. Re-verify with a full build right before every commit if a kill happened anywhere upstream in a touched file's recent history.

If a dispatch stalls twice on the same scope, split it into smaller independent pieces rather than retrying a third time unchanged. **Tell the user when this is costing real time** — a task stalling twice gets a one-line heads-up in your next reply.

## Step 6 — Never `git checkout`/`git restore`/`git reset` a file mid-dispatch

Real failure from the field: a dispatch made ~150 correct edits to one shared module over 90 minutes, one edit tool call matched the wrong lines near the end, and the dispatch tried to undo *just that edit* with `git checkout <file>` — which reverts the **entire file** to the last commit, with no undo (plain working-tree edits are in neither reflog nor stash until staged). It silently destroyed all ~150 edits; a second dispatch had to reconstruct everything from the spec.

**Put this rule in every dispatch instruction file that does multi-step edits to a shared file:** if an edit call fails to match, re-view the current file state and issue a new, narrowly-scoped corrected edit — never `git checkout <path>`, `git restore <path>`, or any `git reset` against a file with uncommitted work. If unsure whether a file has uncommitted work worth losing, `git diff --stat <path>` first.

## Step 7 — Sequencing vs. parallel dispatches

Run concurrently whenever dispatches touch disjoint modules — this is the default. Never run two in parallel if both will touch the same file (core types, root manifest): two sessions each snapshot a file at their own start time; whichever writes last silently clobbers the other. If two in-flight dispatches turn out to share a file, kill and re-sequence one immediately.

Three concurrent dispatches against one server is a reasonable ceiling before throughput drops and sessions start looking stalled from contention alone.

## Step 8 — Review every diff before committing, every time

Not optional, and **self-reports lie in both directions** — dispatches report "PASS" over destroyed output, and metrics can agree with them: an aggregate similarity score of 0.96 has coexisted with catastrophically wrong visual content, twice, in one project. Checklist, in order:

1. `git diff <file>` for **every** file the dispatch touched, not just the ones you expected.
2. Eyeball every `^-` deletion line — each should be explainable by what you asked for.
3. **Diff every named constant against the spec verbatim.** A dispatch that widened/tripled tolerances to make its own checks pass will not mention having done so.
4. **Check which layer the diff lands in.** A dispatch asked to fix engine output has been seen "fixing" it in the test harness instead (post-processing expected output, injecting attributes in test setup). Fixes belong in the engine; a diff that makes tests accommodate broken output is a failure to reject.
5. Run the real verification yourself — never trust self-reported results:
   format check, build, lint-as-error, full test suite, plus any golden/fixture harness.
6. **Recompute acceptance metrics independently.** Do not accept the dispatch's numbers; recompute error/similarity/count metrics with your own script against the spec's thresholds.
7. **For anything visual, render the artifact and look at it.** Metric gates are necessary, never sufficient. Rendering-and-looking has caught blanked figures, inverted paint order, and melted geometry that every numeric gate passed. For SVG/image work: rasterize the output (headless browser or resvg), open the render, and compare against the input with your own eyes before believing any score.
8. Check project invariants (determinism: run the same conversion twice and diff bytes; licensing boundaries: does any comment/name/structure look lifted from a forbidden reference?).
9. Watch for guessed names when a type shape was "too large to enumerate" in the prompt.
10. Only then stage and commit, with a message noting what was found and fixed during review, not just what was asked for.

## When you are allowed to edit directly

Delegation is the default. Direct edits are reserved for:

- A one-line fix to a bug introduced by a mechanical transform you yourself just ran.
- Reverting a small, clearly-scoped regression found during review — corrective, not new implementation.
- Pure, deterministic data transformation with a verified external source and zero judgment calls.
- After a dispatch has stalled twice on the exact same small, mechanical, well-understood change — but prefer splitting scope and retrying once more first.
- **Every dispatch route dead** (quota, billing, outage): implement yourself under the full Step 8 checklist — instrument with debug dumps to isolate the failing pipeline stage rather than tuning constants blindly, and render-and-look before declaring success.
- Peripheral, non-engine surfaces the project has always edited directly (small copy/styling changes).

If genuinely unsure whether something crosses the line, keep it as a dispatch.
