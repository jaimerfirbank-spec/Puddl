# Puddl — where we're up to

Last updated: 28 Nov 2026. Keep this short. Update it at the end of a working session ("save progress").

## Now / next
- **Flow animation rebased onto current main** on branch `claude/flow-animation` (this session). Systems-map directed edges show moving dashes along the arrow direction; toolbar toggle (btn-flow-toggle), toggle-only, throttled (~22fps, auto-pauses when tab hidden or edges>400). Not a saved map property. Not merged yet — preview it, then decide on merging.
- Phase 1b / next: persistent flow in the shared viewer (currently viewer only shows flow if toggled, and the toggle is stripped from the viewer, so effectively off there). Then node pulse on hover, then polarity interaction.

## Recently done
- Merged #81 (fold Explore, spreadsheet template) and #82 (clustering, smooth zoom, 2s hover highlight, text-only nodes, Map Editor rename) into main. Code-reviewed #82 first; Codex fixed four findings before merge (cluster-delete crash, clusterBounds guard, hidden notes in insights, edge-preview autosave).

## Branch housekeeping (still messy)
- ~59 claude/ and ~10 codex/ branches exist. main is now the current truth after #81/#82. Old branch `ccr-96a2b833-y73ecq` holds superseded flow work on a stale base — ignore/delete it. A proper branch tidy-up is still outstanding.
- CLAUDE.md on main is the OLDER version; the name-based rewrite from the earlier session was on the stale branch and needs re-doing against #82's new structure (Map Editor, clusters, new hover/edge functions). Not yet carried over.

## Planning thread: AI-assisted insights (not built)
- Deterministic insights stay as-is. Add one API call: computed insights + node labels + sector -> plain-English interpretation. No agent. Hand-written sector lenses (NHS, child services, education). Anonymise mode before any NHS/child-services outreach. Photo-to-map (#13) and Puddle Lens (#16) remain unfinished drafts.

## Open questions
1. Niche per account or per map?  2. SaaS users, consultancy clients, or both?  3. AI insights paid-only?  4. Final name: Puddl or Puddle?  5. Selling to councils while employed at one — check terms.

## Notes
- Planning/strategy lives in the "Puddle" Project in normal Claude, not here. Dev state only. No council content, no secrets.
- Puddle is desktop only (small-screen gate), so no mobile perf worry.

## Planned (not built): Saved Views
Named snapshots of how the map is filtered and shown, so a user returns to a slice in one click ("health and housing", "our partners", a focused node). Build on existing filter/focus/display state; no new analysis.

A view captures (all state already exists): search text + the multi-select filters (cat/area/tag/member/conn-type via msSelected), CONN_MIN/MAX, DATE_FROM/DATE_TO; MAP_FOCUS (and Focus mode); COLOUR_BY, SIZE_BY, LABEL_THIN, SIMPLE_MODE, theme; optional camera (zoom, panX, panY).

Storage: a `savedViews=[]` array, serialised in snap() + restored in restoreSnap(), exactly like `savedPresentations` (same pattern, same place). Each view: `{id, name, createdAt, filters:{...}, display:{...}, focus, camera?}`. So views ride inside the map and are shared with the team by default (personal views would need separate storage — defer).

Apply a view = set those globals from the saved object, then applyFilters()/draw() (reuse clearSearch + applyFilters paths). Save current = read the same globals into a view object.

UI: mirror the saved-presentations modal/dropdown (openSavedPresentations is the template). A "Views" control near Search/filter: list of views (click to apply), Save current view, rename, delete. Optional "set as default view" that applies on map open.

Edge cases: a view's filter may reference a deleted category/tag/node or a focus node that's gone — apply what still exists, ignore the rest, don't error (filters already tolerate this). Applying a view is not a map-data change, so it should not markUnsaved for the content, but saving/renaming/deleting a view does (it changes the stored list).

Effort: small-to-medium. The state and the save/restore pattern already exist; most of the work is the capture/apply helpers and a modest UI.

Open decisions for Jaime: (1) include camera framing in a view, or filters/focus/display only? (2) allow a default view that opens with the map? (3) team-shared views only to start, or personal too?

### Saved Views — refinement (seed + edit model)
A view's membership is a rule PLUS manual edits, not one or the other. Store: the rule (filter/focus), an explicit `added` set and a `removed` set. On apply: nodes = rule result, plus `added`, minus `removed`. So a user seeds a selection fast (filter or lasso), then clicks individual nodes in/out to fine-tune, including unconnected nodes or a single branch.
- Two behaviours to offer: "live" (rule keeps pulling in new matching nodes as the map grows, minus removed) — the default; and "freeze" (flatten to the exact node set at save time, won't change) — for pinned/funder reports.
- Editing the selection by clicking in/out depends on the lasso + multi-select tools (Codex backlog). Rule-only views can ship before that; seed+edit comes once selection tools exist.

## Done: lasso / multi-select (rectangle, add + subtract)
Select mode (toolbar button): drag a box to add nodes, Alt-drag to remove, click a node to toggle, drag a selected node to move the whole group, Esc or Clear to deselect. Selection is transient (not saved in the map). State: selectedIds/marquee/selDrag globals, handled in the canvas mousedown/move/up; rings + box drawn in draw(); a floating "N selected" bar.
Next on this thread: wire selection into Saved Views (save selection as a view, add/remove selected from a view) for the seed+edit model; and the logic selectors "select connected from here" and "select everything in the current filter".

## Done: isolate a selection into a sectional view (+ scoped insights)
Select mode now has an "Isolate" button: it hides every node outside the selection (reusing the Focus engine's _focusHidden) so you see only that section, and it scopes At a glance / Insights to just those nodes (computeInsights already pools on highlightIds, which isolate sets to the selection). A "Showing selection — N of M shown — Show everything" bar exits it. Saved hand-picked views now isolate on apply (show only those nodes, scoped insights) instead of dimming. Save view prompt defaults to "Saved view N".

## Decision: photo-to-map lives under "Lens"
The photo-to-map workflow (capture -> read -> review/fix the found nodes -> import) will be housed under the "Lens" name, not a new "Focus" section. "Focus" is already a live map feature (focus-on-node; Isolate reuses its engine and bar), so reusing that word would confuse. "Puddle Lens" is already Codex's name for the phone capture, so the whole photo workflow sits there. Not built yet; photo-to-map (#13) and Puddle Lens (#16) remain unfinished Codex drafts.
