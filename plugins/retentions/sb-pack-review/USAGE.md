# sb-pack-review

Rules and a Markdown review queue for rechecking `volatile` atoms, stale `seed` atoms, and overdue commitments.

## Rules

- Recheck `volatile` atoms when their `recheck` date is due.
- Surface `seed` atoms at least 90 days old that have never been promoted.
- Keep `commitment.due` visible in the review queue.
- Never turn a `seed` into a `verified` protocol automatically.

## Files

- `plugins/retentions/sb-pack-review/` — plugin manifest and retention rules;
- `surfaces/sb-pack-review/queue.md` — review queue template.

This is a declarative pack with no executable code. Users or agents apply the templates and rules; there are no automatic writes to `memory/`.
