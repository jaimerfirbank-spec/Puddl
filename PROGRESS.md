# Puddl — where we're up to

Last updated: 9 Dec 2026. Keep this short. Update it at the end of a working session ("save progress").

## Now / next
- **`claude/flow-animation` is 158 commits ahead of main. Test it and merge it before starting anything else.** Most of it has still not been tried on a real map.
- On the branch: flow animation + a 1-5 speed slider; circle/oblong/swirl layouts, hub spacing, multi-arc fans, auto node-sizing; node size and title size sliders; Saved Views (seed-and-edit); Select mode (lasso, Grow, In filter, Isolate); hand-drawn shaded areas; the Ripple panel with per-row route tracing; plain-words polarity; multi-delete and in-place confirms in Your maps.
- Phase 1b / next: persistent flow in the shared viewer (the toggle is stripped from the viewer, so flow is effectively off there — the speed now travels with the map, the on/off state does not). Then node pulse on hover.

## Recently done
- 9 Dec (later): printing fixed so bar and box colours survive (the browser drops backgrounds unless told to keep them); print no longer has the Actions table, notes lines or the full grid. New PowerPoint button in the report: one slide per finding (title, figures, map picture, key points, key players chart, what to watch, strength chart, plus the stakeholder grid or the feedback loops where they apply), editable in PowerPoint. The Spreadsheet file also opens straight in Google Sheets (upload or drag it into Drive); there is no direct "send to Google Sheets" button because that needs a Google sign-in, not built.
- 9 Dec: reports made ready to hand round. Print / PDF now has a "For the meeting" page (key points, what is worth discussing, a blank Actions table with Who and By when, notes), a running footer, and no cards split across pages. Long lists are capped at 12 in print ("and N more"), and any folded list over 12 names gets a find box on screen. New Spreadsheet button in the report: summary, every item with its figures, every connection, bridges, loops (full lists, nothing capped).
- 6 Dec (latest): Network and stakeholder summaries redesigned. Network: headline, coloured boxes, mini map with the best-connected ringed, "where to look first" cards. Stakeholder: headline naming powerful people not on side, boxes for the four groups, a power/interest grid with stance dots, plain-words cards (power not on side, silent giants, gridlock, ways in, alignment, distance, not placed yet). Print / PDF uses both.
- 6 Dec (later): Strength report and Change report redesigned (coloured figure boxes, plain-words statement cards, per-person bars with a strong/moderate/weak strip, a "what changed, in words" block, version compare with who gained and lost links). Print / PDF now prints the redesigned pages in light colours: summary (systems maps get the title block, mini map and loop rings), Connections, Strength, and What changed.
- 5-6 Dec: reports. The systems report summary redesigned (title block, headline, tiles, mini map with the best lever ringed, "where to act first", loop rings with signs). The Connection matrix tab replaced by a Connections tab (see below). Signs box made small, bars in different colours. Also: curve-flip on connections, wider landscape layouts without overlaps, polarity badge overlap fixed, flow arrows scale with line thickness, double-click zoom in and out (app and shared viewer), smoother zoom, stuck-drag fixed, "Line strength" renamed "Line opacity".
- 4 Dec (latest): Centre on this now lands in the middle of the space you can actually see, glides there, and a second press puts the map back; a Done button on the shaded area panel; right-click a shaded area to edit or remove it.
- 4 Dec (later): a security review of the whole branch; two real holes found and fixed (below). All four ripple groups now carry a folding plain-words explanation, not just a heading.
- 4 Dec: the ripple moved out of the top banner into a fifth side-panel tab that lists what goes up, down, both ways and unclear, each row opening to show the chain of links and signs that got there; a real bug fixed in the ripple maths (see below); node size slider; polarity said in plain words on hover, in the side panel and under the Edit link buttons, with the proper terms kept and the plain wording under them; polarity given its own Legend heading.
- 3 Dec: hand-drawn shaded areas (Shade tool) replacing the cluster region; clusters out of the Map Editor; flow speed on a 1-5 slider with the other connection sliders; title size slider; Map Editor always opens at the top; merge marks hidden until something is merged; more words for what items are called; Cancel button in place of "Esc clears".
- 2 Dec: multi-select tick boxes + in-place red confirms for deleting saved maps; flow speed (Slow/Normal/Fast) moved into Map Editor > Connections and saved with the map; hub fans split onto several arcs so a 30-leaf hub no longer dwarfs the map (outer radius ~1250 -> ~580).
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

## Done: lasso / multi-select (add + subtract)
Select mode (toolbar button): draw a lasso to add nodes, Alt-drag to remove, click a node to toggle, drag a selected node to move the whole group, Esc or Clear to deselect. Selection is transient (not saved in the map). State: selectedIds/marquee/selDrag globals, handled in the canvas mousedown/move/up; rings + box drawn in draw(); a floating "N selected" bar.
Next on this thread: wire selection into Saved Views (save selection as a view, add/remove selected from a view) for the seed+edit model; and the logic selectors "select connected from here" and "select everything in the current filter".

## Done: isolate a selection into a sectional view (+ scoped insights)
Select mode now has an "Isolate" button: it hides every node outside the selection (reusing the Focus engine's _focusHidden) so you see only that section, and it scopes At a glance / Insights to just those nodes (computeInsights already pools on highlightIds, which isolate sets to the selection). A "Showing selection — N of M shown — Show everything" bar exits it. Saved hand-picked views now isolate on apply (show only those nodes, scoped insights) instead of dimming. Save view prompt defaults to "Saved view N".

## Decision: photo-to-map lives under "Lens"
The photo-to-map workflow (capture -> read -> review/fix the found nodes -> import) will be housed under the "Lens" name, not a new "Focus" section. "Focus" is already a live map feature (focus-on-node; Isolate reuses its engine and bar), so reusing that word would confuse. "Puddle Lens" is already Codex's name for the phone capture, so the whole photo workflow sits there. Not built yet; photo-to-map (#13) and Puddle Lens (#16) remain unfinished Codex drafts.

## Done: hub fans spread over several arcs
A hub's single-link leaves used to sit on one arc, whose radius had to grow with every leaf added, so a 30-leaf hub drew a wheel wider than the rest of the map. `_fanPlan()` now costs a single arc against a multi-arc plan and takes whichever is smaller, staggering alternate arcs so the lines out have a gap. `spreadHubs()` uses the same plan, so reserved territory matches the fan actually drawn. Small fans are unchanged.

## Fixed: the ripple only followed the shortest route
`computeKnock()` never re-expanded a node it had already reached, so a sign arriving by a longer route updated that node but nothing past it. A factor could read "pushed both ways" while everything downstream of it still claimed a confident single direction. It now carries a set of signs per node and keeps expanding wherever a route delivers a sign that node has not seen, out to `KNOCK_MAX_STEPS`; the verdict is read off the set at the end. It reports more "pushed both ways" than before, correctly — every one of those was previously shown as a confident up or down.

## Done: polarity in plain words (terms kept)
The official vocabulary stays: Polarity, positive, negative, Alliance/Friction on a stakeholder map. The plain wording sits under it, never instead of it.
- Hover a connection: "Polarity — Positive (+)", then "When Staff Workload goes up, Burnout goes up too." A backward arrow swaps the names, a two-way arrow says it works the same round, no arrow says the map cannot tell which affects which, and a missing sign says so rather than being left out.
- Side panel (Ripple tab): a folding "Polarity: what the + and − signs mean" block — more rain, more puddles; more sun, fewer puddles — plus a line that positive and negative are not good and bad. Folds away for the session.
- Edit link box: one grey line under the + / − buttons, in the two names, tracking the buttons as they are pressed. Small popup, so one sentence only.
- The spreadsheet wording stays as it is; Jaime is making walkthrough videos for that.

## Done: a security review of the branch
Run against the full branch diff. Two genuine holes, both the same shape and both now fixed and pushed.
Saved views and node groups are new on this branch, both ride inside a saved map, and both were restored
without their identity labels being checked, although the same check already existed for categories,
connection styles and custom fields. Those labels were written straight into button handlers, so a crafted
`.puddl` file or a `viewer.html?src=` link could run script: in the editor that reaches the signed-in
Supabase session and every map that account can see, in the viewer it is script on the app's own origin for
whoever opened the share link. One fired during restore with no click needed, the other the next time a
group rendered. Both arrays are now in the id-validating loop and both sinks pass ids through
`safeIdAttr()` (reduces to `[-\w]`); `escHtml()` was not enough because it leaves the single quote, which
is the string delimiter inside those handlers. Everything else came back clean: ripple panel, polarity
wording, legend, Your maps, shaded areas, and no key or account code in the viewer. No behaviour change,
so nothing to retest.

## Done: all four ripple groups explained
Each group heading now has a folding "what this means" under it, shut by default, so the panel looks the
same until someone wants it. Shares `_rippleHelpHead()`; the two cautions common to up/down are in
`_rippleBothHelp()`.
- **Goes up / goes down**: direction is relative to the change asked about, so the list turns round if the
  origin falls instead. Even number of minus links lands in up (two cancel); odd number in down, countable
  in an opened row. Both repeat that up/down are not good/bad, and that the step count is distance round
  the map, not size of effect.
- **Pushed both ways**: two routes reach it and disagree, with a worked example (staffing falls, waiting
  times worsen care, but the hardest cases get turned away so care for those still seen improves). Says
  these are the interesting ones, that the map cannot say which route is stronger, and that a disagreement
  is also how a wrong + or - shows up.
- **Direction unclear**: a gap in the map, not a finding. The chain hits an unsigned link and stops; open
  the row, the link shows as `?`, set its sign and it moves group. A link with no arrow is different - the
  ripple never follows it, so those items never reach the list at all.

## Done: Centre on this
It panned to the exact middle of the canvas, but the zoom column overlays the right edge and the map info
bar the bottom, so an item landed low and right of the middle of the visible space (27px and 21px on a
709px canvas). `_clearCentre()` measures both overlays and centres on what is left. The pan now glides over
280ms instead of jumping, and pressing the button again returns the exact pan and zoom it was at before,
with the label switching to "Put the map back". Moving the map by hand in between drops that offer;
centring a second item keeps the original view as the one to return to. `_glideTo()` lands on a timer as
well as on frames, because requestAnimationFrame stops in a hidden or throttled tab and a centring that
silently does nothing is the worst outcome.

## Done: getting out of and rid of a shaded area
- A **Done** button beside Remove on the shaded area panel. The only obvious exit used to be the red
  destructive one. Done shuts the panel and drops the selection.
- **Right-click a shaded area** for "Edit shaded area" and "Remove shaded area", in any mode. Removing one
  used to mean switching to Shade mode and hitting its thin outline, which is hard once the shape is large
  or sits under nodes. `regionAt()` stays edge-only so shading never swallows a click meant for a node; the
  new `regionUnder()` is a point-in-polygon test used by right-click alone. Both new buttons are stripped
  from the generated viewer as editing controls.

## Done: Connections tab (replaces Connection matrix)
Research (Kumu, other tools) said people want: who matters most, who bridges groups, where the gaps are, how fragile the map is, and to look one person up. A big grid is unreadable at 100 items. The tab now has: coloured figure tiles; plain statements ("what the map says"); key players with what is lost if each goes; Bridges and Gaps as coloured plain-words cards; a name look-up; the group-by-group grid when the map has groups; the one-by-one grid folded away for 25 items or fewer. Built by `buildConnectionsReport()`; the old grid is still `buildMatrixReport()`.
Not yet seen on screen: the cards that need groups ("links different groups", "no link between groups").
Strength report, Change report and print/PDF were redone after this (see Recently done). Every summary type is now redesigned (argument maps are dropped from scope). Not yet seen in a real print preview or PDF, or the Export image button.

## Planned (not built): reports, next ideas
Agreed in principle, in this order: a one-page profile for any one item (right-click an item: its links, groups, notes, what is lost if it goes); click a name in a report to find it on the map; shortest route between two people (pick both by typing, chain lights up on the map). All start from a search box so they work at 300+ items. Later: timeline chart of growth, biggest movers over the whole period, compare any two saved versions, strongest and weakest groups.

## Still outstanding
- Branch tidy-up: ~70 claude/ and codex/ branches. `ccr-96a2b833-y73ecq` is superseded flow work on a stale base — delete it.
- CLAUDE.md on main is the older version; the name-based rewrite still needs re-doing against #82's structure.
- Open PRs: #43 (VCFS wording), and three Codex drafts — #13 photo-to-map, #16 Puddle Lens, #12 map saving.
- Saved Views decisions still open: camera framing in a view? a default view on open? team-only or personal too?
- Walkthrough videos for the spreadsheet import and polarity (Jaime).
- Sliders that could still replace dropdowns or number boxes: Focus depth, the connections from/to filter, how many names show on a busy map, and one "detail" slider for the three large-map dropdowns. Ripple distance was considered and left as it is.

