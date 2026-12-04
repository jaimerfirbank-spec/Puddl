# Brief for Codex: dead code and tidy-up pass

**Do not start this until `claude/flow-animation` is merged into `main`.** This pass
touches the whole of `index.html`, so it must run on a quiet `main` with nothing else in
flight. Follow `AI_WORKFLOW.md`: branch `codex/tidy-up`, own worktree, pull request, no
direct push to `main`.

## What this is

A read-then-remove pass over `index.html` (~15,400 lines, single file, no build step) and
`tools/build-viewer.py`. The goal is less code doing the same thing, not refactoring for
its own sake and not changing how anything behaves.

## Rules

- **No behaviour changes.** If removing something would alter what a user sees, leave it
  and list it in the pull request instead.
- **Minimal diff.** Delete and dedupe. Do not reformat, rename or restructure working code.
- **Re-run `python3 tools/build-viewer.py`** and commit `viewer.html` with the change.
- **Check the generator still refuses editor code.** Its output says `editor code: none`.
- Comments are payload. Do not delete or shorten an existing comment unless the code it
  describes is going too.

## Known leads

These are already suspected. Confirm each before acting.

1. **Argument maps.** The feature was dropped from scope. `MAP_TYPE==='argument'`,
   `argPart`, `ensureArgStyles` and the hidden option in the map-type dropdown are still
   there. Decide with Jaime whether to strip it or leave it; do not remove it unasked, as
   an existing saved map may still carry the type.
2. **Clusters after the Map Editor section was removed.** `renderClusterSettings()` now
   writes into a container that no longer exists, and `updateCluster()` is only reachable
   for the lock toggle. `autoClusterMap('fan')` has no caller left in the UI.
3. **Cluster regions.** The shaded-region feature moved to the hand-drawn Shade tool. A
   `region` field may still be read off older saved maps.
4. **The old ripple banner.** `#knock-banner` and `showKnockBanner()` were removed; check
   nothing still references them, in `viewer.html` too.
5. **Selection and layout helpers** added and superseded across the flow-animation branch.
6. **Duplicated button-rendering blocks** in the Edit link popup (the polarity and arrow
   renderers share near-identical style code).

## Also worth reporting, not fixing

- Any function defined but never called.
- Any `id` in the HTML that no code reads.
- Any two blocks doing the same job that could share one helper, with the line numbers.
- Anything in `viewer.html` that is emitted but unreachable from the viewer's entry points.

## Pull request should say

What was removed, what was left alone and why, the before/after size of `index.html` and
`viewer.html`, and the browser checks performed.
