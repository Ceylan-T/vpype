---
type: feature
---

Improved `linemerge` to prefer straight continuations when multiple endpoints are within tolerance, and to try the next suitable line with `--no-flip` when the closest one would need flipping.
Added the optional `--max-angle` limit, which prioritizes smaller allowed turns over shorter gaps.
