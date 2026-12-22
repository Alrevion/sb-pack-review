# sb-pack-review

Rules and a Markdown review queue for rechecking `volatile` atoms, stale `seed` atoms, and overdue commitments.

This pack does not delete or rewrite atoms automatically. The user approves archiving or class changes after review.

## What gets installed

- `plugins/retentions/sb-pack-review/` — plugin manifest and retention rules;
- `surfaces/sb-pack-review/queue.md` — review queue template.

## Installation

From the official SBP registry:

```bash
sb install alrevion/sb-pack-review /path/to/vault
sb check /path/to/vault
sb doctor /path/to/vault
```

You can also install a local directory instead of the registry:

```bash
sb install /path/to/sb-pack-review /path/to/vault
```

A release archive is also supported through `sb install <url-to-tar.gz> /path/to/vault --sha256 <hash>`.

## Usage

1. Open `queue.md` or ask an agent to build a queue using the pack rules.
2. Review atoms with an overdue `recheck`, stale `seed` atoms, and overdue `commitment` atoms.
3. Archive or modify atoms only after manual confirmation.

Detailed rules and template fields: `plugins/**/USAGE.md`.

## Important

- Recheck `volatile` atoms when their `recheck` date is due.
- Surface `seed` atoms at least 90 days old that have never been promoted.
- Keep `commitment.due` visible in the review queue.
- Never turn a `seed` into a `verified` protocol automatically.

## License

PolyForm Noncommercial License 1.0.0. Required Notice: Copyright (c) 2026 Alrevion
(https://alrevion.com). Commercial licensing: see `COMMERCIAL-LICENSE.md`
(`team@alrevion.com`).
