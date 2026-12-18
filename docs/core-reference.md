# Blackboard Hub: Core Reference

An audience-neutral summary of the project. [design.md](design.md) remains the authoritative specification; this page is the short version, with decisions, evidence and known limits in one place.

## 1. What it is

A test framework in which each layer (API, UI, load, docs) is its own agent session with its own git worktree and branch. Sessions coordinate through a shared, append-only board instead of a human relaying messages. The hub owns no product code; it points at registered targets, so the same lanes can test any project.

## 2. Problem

- Several agent sessions on one codebase make the human the message bus.
- Transcripts are not shared state: they compact, are prose, and cannot be queried by other sessions.
- The board replaces the human with a surface every lane can read and write.

## 3. Architecture

| Classic blackboard | This system |
|---|---|
| Blackboard | `board/`: per-lane append-only JSONL logs, folded into current state |
| Knowledge sources | Lanes: api, ui, load, docs (one session each) |
| Control shell | Main Hub session: records tasks, wakes lanes, rules on questions, re-verifies claims, merges |

- **Entry types:** `contract`, `task`, `finding`, `question`, `blocker`.
- **Statuses:** `open`, `answered`, `blocked`, `done`, `superseded`.
- **Read model:** derived by folding logs; last write per id wins, ordered by `seq`.
- **Lane registry:** `board/lanes.json`. Lanes are keyed on stable identity and resolved to a live session at dispatch time.
- **Target registry:** `TARGET=<name>` is resolved by one module (`tests/lib/target.mjs`) shared by Playwright, Jest and the k6 preflight.
- **Specification:** leveled data flow diagrams in `design.md`. DFD 0 is one process with 5 external entities; DFD 1 opens it into 6 processes and 4 data stores; DFD 2 specifies each decision step.

## 4. Design decisions

| # | Decision | Reasoning |
|---|---|---|
| D1 | Board lives outside the branch topology | On lane branches, isolation would give each lane a divergent view of shared state. Also the only arrangement that lets the hub be reused across projects. |
| D2 | Per-lane append-only logs, derived read model | No file is written by two sessions, so write conflicts are structurally impossible rather than locked around. |
| D3 | Single-owner entries, enforced by the CLI | Only the owner supersedes an entry. Disagreement becomes an explicit `question` to the hub, never a silent overwrite. |
| D4 | Messages are signals; the board is the record | Direct messages only wake lanes. If it is not on the board, it did not happen. |
| D5 | Late-bound routing | Session IDs change on restart, so the registry never stores one. Resolution order at dispatch: session id, working directory, branch, recency. |
| D6 | Task written before the signal | A busy, restarting or missed lane still finds its work on the board. |
| D7 | Partial-update supersede | Re-appending under the same id inherits unset fields, so closing a question keeps its routing, body and refs. |
| D8 | Derive what tools already know | Branch, ahead/behind and dirty counts are scraped from git, never typed by a lane; hand-maintained facts rot silently. |
| D9 | Git as the audit log | History, blame and rollback come free. |
| D10 | Portable via a target registry | Adding a project takes three steps: describe it, select it, prove it with starter specs that pass unedited. |

The numbering here is for this summary only; `design.md` numbers its decisions independently.

## 5. Quality-engineering practices

- **Verified to fail.** A spec is not coverage until its author mutates the guarded code, watches the spec go red, and reverts. Findings label **VERIFIED** (with method) versus **ASSUMED / READ, NOT EXECUTED**. Template: `tests/docs/templates/finding.md`.
- **Hub re-runs lane claims** at the lane's branch tip before accepting. A lane reporting green is reporting, not proving.
- **Human as a resource with a queue.** `board queue` ranks blockers by fan-out, so the top line is the single answer that releases the most work.
- **Liveness from the board.** `board status` shows time since each lane's last write (for example `idle 2m` versus `waiting 25h`).
- **Disclosure guard.** A pre-commit hook blocks credentials, home-directory paths and locally denylisted terms. Never bypassed.

## 6. Evidence

Checked on a fresh clone at commit 8e268a6 (Dec 17, 2026), except where noted.

- `npm run test:board`: 74 PASS, 0 FAIL, and the 14 direct k6 guard checks skipped because k6 was not installed. This requires the sibling worktree `../hub-lanes/api` on branch `lane/api` (see below).
- `npm run test:api:jest`: 19 of 19 passed.
- The 27 Playwright specs were **not run** (they need browsers and the wayfarer app).
- **Board usage, one target and one operator** (from the Nov 2026 engagement): 149 records across 76 entry ids: finding 91, task 35, question 13, contract 8, blocker 2. All five types were used; no sixth was needed.
- **Environment dependency:** on a fresh clone without that worktree, two checks in `test/queue.sh` fail (a worktree-backed lane reports `missing` instead of `ok`). Workaround: `git worktree add -b lane/api ../hub-lanes/api`.

## 7. Case studies

**The private-board bug**

- *Symptom:* lanes appended happily and read back nothing.
- *Cause:* `board/` lives inside the repo, so `git worktree` gave each lane its own copy. Resolving relative to the CLI produced five private boards that never saw each other.
- *Fix:* resolve via `git rev-parse --git-common-dir`, which points at the main checkout from any linked worktree. `board where` exposes the resolved path.
- *Prevention:* `test/shared-board.sh` asserts it and names any lane running a stale CLI. It was found by hand; nothing in the suite would have caught it.

**False-green avoidance**

- The ui lane reported five wizard contract specs, each red against a deliberately broken source.
- The api lane found that `reuseExistingServer` can hand the next run the previous mutation's build, giving a plausible red for the wrong reason.
- The ui lane could not show its pass had avoided that, so it withdrew its own claim and re-ran every mutation in its own checkout, confirming the live build id before each run. Six of six were caught.
- The record is on the `archive/2026-08-21/main` branch.

## 8. Limitations

- **Activation is push, not opportunistic.** Nothing watches the board; the hub dispatches. Polling would need `Monitor` or `/loop`.
- **Unattended sessions can't be signalled.** Scheduled and remote runs can write but cannot be woken or send messages.
- **CI results have no author.** No lane session exists to record container test outcomes.
- **`seq` is a wall-clock timestamp, not a counter.** Cross-lane ordering is correct only while lanes share a clock (fine on one machine, would break across machines).
- **One corrupt JSONL line aborts every board read.** Deliberate fail-fast so a bad record is never silently skipped, but one torn append blocks everything until repaired.
- **Verification gap on `main`.** The specs were refactored after the six-of-six re-run and lack two guards it relied on: an existence check before the collapsed-card assertion, and a non-empty check before the api ranking comparisons. Tracked by `task_47f5138f` and `task_5767977b`. Until they are restored and re-verified, the verification covers the archived versions, not `main`.
- **The hub is a serial control point.**
- **Not yet built:** derived state beyond git (PRs, tickets).

## 9. Open questions

- Is the five-type entry set sufficient for a second, differently shaped target? It is a hypothesis from one target and one operator.
- Should the hub also fold in transcripts? Undecided; leaning board-only.

## 10. Next steps under consideration

1. Change-triggered activation: a watcher over `board/entries/*.jsonl`.
2. A `ci` pseudo-lane so CI findings have an author.
3. Counter-based `seq`.
4. Restore the two guards on `main` and re-verify.
5. Make `test/queue.sh` create its own worktree.

## 11. Glossary

- **Lane:** one agent session with its own worktree and branch, owning one test layer.
- **Hub:** the main session acting as control shell.
- **Board:** the per-lane JSONL logs plus the folded read model.
- **Target:** a registered project under test; the hub holds no product code.
- **Fold:** deriving current state by taking the last write per id, ordered by `seq`.
- **Supersede:** owner-only replacement of an entry under the same id.
- **Fan-out:** the number of lanes a blocker gates; used to rank the human queue.

See also: [adopter-brief.md](adopter-brief.md), [design.md](design.md), `targets/README.md`.
