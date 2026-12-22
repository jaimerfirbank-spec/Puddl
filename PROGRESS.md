# Puddl — where we're up to

Last updated: 13 Dec 2026. Keep this short. Update it at the end of a working session ("save progress").

## Recently done
- 13 Dec: Change report can now compare any two saved versions, not just the latest two — two dropdowns at the top of the Change report tab, defaulting to the last two as before.
- 13 Dec: strongest and weakest groups chart added to the report (Key charts) — which group (Sector, Theme, whatever column sorts the map) is most tightly knit inside itself and which is the most scattered. Needs a map with a grouping column and 3+ groups, same as the existing group grid.
- 13 Dec: biggest movers chart added to the report (Key charts) — who gained the most connections from the first dated month to the last, across the map's whole history, not just the latest two saved versions.
- 13 Dec: growth-over-time chart added to the report (Key charts), next to the connections-over-time one that already existed — shows how many items were on the map at the end of each month. Needs items to carry dates, same as the other over-time charts.
- 13 Dec: how many names show on a busy map is now a slider (Map Editor > Map), instead of just an on/off toggle for thinning. Saves with the map, works on shared links too.
- 13 Dec: Map Editor panel tidied up — the long explanatory paragraphs under each setting are cut to one short line (or gone where the control already said it), all text shrunk and made consistent, and the three "large map" dropdowns (contrast, size, drawing) are now small button rows instead, matching the style already used elsewhere in the panel.
- 13 Dec: CLAUDE.md (the developer reference doc) rewritten — it pointed developers to specific line numbers in the code, which went stale fast as the file grew. Now points to names instead, checked against the real code.
- 13 Dec: flow's on/off state now saves with the map, same as its speed already did. A shared map link opens showing flow exactly as it was left — on or off — instead of always opening with it off.
- 13 Dec: `claude/flow-animation` (160+ commits: flow animation, node/title/flow sliders, hand-drawn shaded areas, big-hub fan layout, clusters, the Ripple panel with route tracing, plain-words polarity, Saved Views improvements, one-page item profiles, click-to-find-on-map, shortest route between two people, the report rewrite) tested live in the browser against TESTING.md — 64/65 checks passed, 3 real bugs found and fixed (shared links opening squeezed into a corner, a Ripple button not clearing when it should, a grammar/miscount in the summary headline) — then merged to main. Branch tidy-up: deleted all ~74 stale claude/ and codex/ branches bar four tied to open PRs. Closed those four PRs (#43 VCFS wording, #16 Puddle Lens, #13 photo-to-map, #12 map saving) as stale/unwanted — all untouched for 3-4 weeks, the last two already flagged as unfinished drafts — and deleted their branches too. Only `main` remains.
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

## Branch housekeeping — done 13 Dec
Only `main` remains; every other branch and the four stale PRs are gone (see Recently done above).

## Planning thread: AI-assisted insights (not built)
- Deterministic insights stay as-is. Add one API call: computed insights + node labels + sector -> plain-English interpretation. No agent. Hand-written sector lenses (NHS, child services, education). Anonymise mode before any NHS/child-services outreach. Photo-to-map (#13) and Puddle Lens (#16) remain unfinished drafts.

## Open questions
1. Niche per account or per map?  2. SaaS users, consultancy clients, or both?  3. AI insights paid-only?  4. Selling to councils while employed at one — check terms.

Decided: final name is **Puddle** (not Puddl).

## Notes
- Planning/strategy lives in the "Puddle" Project in normal Claude, not here. Dev state only. No council content, no secrets.
- Puddle is desktop only (small-screen gate), so no mobile perf worry.

## Done: Saved Views
Named snapshots of filters + display + (optionally) a hand-picked node set, so a user returns to a slice in one click. Search text, every filter (cat/area/tag/member/conn-type), connection min/max, date range, colour-by, size-by, and — if nodes are selected when you save — that exact set. `saveCurrentView()` / `applySavedView(id)` / `renameSavedView` / `deleteSavedView`, stored in `savedViews[]`, serialised in snap(). UI is a "Saved views" box in the Search & filter panel: Save current view, then a list to click, rename or delete. Applying a hand-picked view isolates to just those nodes and scopes the figures to them; a filter-only view re-applies the filters and fits the map. Confirmed still working 13 Dec. Saving, renaming and deleting a view now use small styled dialogs instead of the browser's own ugly prompt/confirm boxes, and the name field no longer triggers Chrome's "save password?" prompt. A saved view also remembers the zoom and position you were looking at, and returns to it when applied (a hand-picked view still isolates to its nodes instead).
Decided 13 Dec, keep as-is: camera position stays remembered, no "default view on open", views stay shared (no personal-only option).
Not done: the seed+edit model (click individual nodes in/out of a saved view after applying it) is not wired up — applying overwrites the current selection rather than letting you adjust it.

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
- The spreadsheet wording stays as it is.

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

## Done: one-page profile for any item
Right-click an item → "Report on this" opens a small modal: coloured tiles (connections, how many are cut off if it's removed, its group), a plain-words card (holds the map together / not a single point of failure / not connected), its notes, then every connection ranked strong to weak. Click a connection to close the profile and jump straight to that item on the map (reuses focusOnNode, so it shows the usual "Showing N of M" bar). Works off the whole map, not just the current filter — if the item is hidden by a filter it says so, so the figures are never short because of that. `ctxOpenProfile()` / `openNodeProfile(id)` / `buildNodeProfileHTML(id)`. Not emitted to the shared viewer (editing-only).

## Done: click a name in a report to find it on the map
Any name shown in the Connections, Strength or Change report tabs (key players, bridges, left-out lists, who's held tightest, added/changed, gainers/losers) is clickable: it closes the report and jumps straight to that item on the map. Only names that still exist on the current map are made clickable (a removed item, or one from an old saved version, stays plain text). `_rName(id,label)` / `_reportGoto(id)`.

## Done: shortest route between two people
In the Connections tab: type two names, pick each from the matching suggestions, and it works out the shortest chain between them (even if they're not directly linked) and shows the number of steps. "Show on the map" closes the report and lights up that exact chain in red, the same lighting-up the Insights panel already uses elsewhere. Says plainly if the two are in separate, unconnected parts of the map. `_shortestPath(adj,a,b)` / `_routeFind()` / `_routeShow()`.

## Planned (not built): reports, next ideas
All done 13 Dec: timeline chart of growth, biggest movers, strongest/weakest groups, compare any two saved versions. Nothing left on this list.

## Still outstanding
- Photo-to-map and Puddle Lens: both parked indefinitely, no open PR now (was #13/#16, closed 13 Dec as stale). Pick back up only if this becomes a priority again.
- Sliders: done — Map Editor's three dropdowns and the busy-map name count are now sliders/button rows. Left as-is on purpose: the connections from/to filter (a two-ended range, not worth a custom two-handle slider) and Focus depth (already a compact +/- stepper, not a dropdown).

