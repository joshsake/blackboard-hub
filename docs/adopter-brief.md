# Adopting the blackboard pattern

A short brief for a team considering this pattern for its own agent-based QA work. The full design is in [design.md](design.md); a neutral overview is in [core-reference.md](core-reference.md).

## Fit check

The pattern fits when:

- Several agent sessions work on related layers of one system at once.
- A human is currently relaying results between sessions.
- You need a durable, queryable record of what each session claimed and when.

It fits poorly when you need real-time reaction to changes, unattended runs that must be woken, or sessions spread across machines (see the limits below).

## The minimum you must adopt

1. **One log per writer, append-only.** No file is written by two sessions.
2. **Single-owner entries.** Only the owner supersedes an entry; disagreements become explicit questions to a control session.
3. **Board outside branch topology.** Otherwise each worktree gets a private copy and lanes silently stop seeing each other (see the private-board bug in the core reference).
4. **Record before signal.** Write the task to the board, then wake the lane.
5. **Derived state from tools.** Never hand-maintain facts that git already knows.

## Trust rules worth copying

- Coverage counts only after the spec has been shown to fail against a deliberately broken source.
- Label results VERIFIED (with method) or ASSUMED. Template: `tests/docs/templates/finding.md`.
- The control session re-runs claims at the lane's branch tip before accepting them.
- Guard commits against credentials and local paths (`.githooks/pre-commit`).

## Watch-outs

- **Push activation only.** The control session dispatches; nothing watches the board.
- **Unattended or scheduled sessions** can write but cannot be signalled.
- **CI outcomes have no authoring lane.**
- **`seq` is a wall-clock timestamp**, so ordering is correct on a single machine only.
- **One corrupt log line fails every read**, by design. Plan a repair runbook.
- **A stale CLI copy in a lane** can diverge from the shared behavior; `test/shared-board.sh` names such lanes.
- **The evidence base is one target and one operator.** The five entry types are a hypothesis until a second, differently shaped target is tried.

## Planned improvements

A change-triggered watcher over `board/entries/*.jsonl`, a `ci` pseudo-lane, a counter-based `seq`, and a test worktree that `test/queue.sh` creates for itself.
