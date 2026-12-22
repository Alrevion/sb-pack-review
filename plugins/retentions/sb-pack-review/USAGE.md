# sb-pack-review

Retention and review-queue rules. This pack does not delete or rewrite atoms automatically.

- Recheck `volatile` atoms when `recheck` is due.
- Surface stale `seed` atoms that are at least 90 days old and never promoted.
- Keep `commitment.due` visible in the review queue.
- Archive only after owner review; never turn a seed into a verified protocol automatically.
