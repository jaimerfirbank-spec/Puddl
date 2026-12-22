# Puddl — Developer Reference

## Working file
**`~/Desktop/Puddl/index.html`** (git repo: `jaimerfirbank-spec/Puddl`, deploys to puddl.vercel.app)

Single-file HTML app. All CSS, HTML, and JS are inline. No build step, no npm. Open directly in a browser or via the preview server (port 7890, `python3 -m http.server 7890`).

The file is 20,000+ lines and keeps growing — never read it wholesale. Always `grep -n` for the symbol you need, then `Read` with `offset`/`limit`. Never trust a line number in this doc or any other note: the file changes too fast. Grep the symbol name instead — that's why every reference below is a name, not a number.

---

## Tech stack
- **D3.js** (force simulation, drag) — loaded from CDN
- **HTML5 Canvas** (`<canvas id="bg">`) — all graph rendering
- **Vanilla JS** — no framework, no bundler
- **CSS custom properties** for theming (`--surf`, `--ink`, `--bdr`, `--radius`, `--shadow-xl`, etc.)
- **Fonts**: DM Sans (Google Fonts)

---

## Key global state
Near the top of the main script, after the D3 force-sim setup:
```js
let nodes=[],edges=[],loops=[];
let zoom=1,panX=0,panY=0;
let mode='move';   // 'move' | 'connect' | 'delconn' | 'loop' | 'select' | 'region'
let selectedIds=new Set();           // Select mode's current selection
let REGIONS=[], regionDraw=null, selectedRegionId=null, regionDrag=null;  // shaded areas
let CLUSTERS; // see Clusters below — right-click, not Map Editor
let savedViews=[];   // named filter/display snapshots, see Saved Views
let KNOCK=null;      // ripple state, see ctxKnockOn / computeKnock
let flowAnim=false, flowSpeed=2;     // connection-flow animation + its 1-5 speed
let MAP_TYPE='general';  // 'general' | 'network' | 'systems' | 'stakeholder' | 'argument' — changes wording and which insights/reports show
let ctxMenuNodeId=null;
```
Grep each of these for the full picture — most have a one-line comment next to the declaration.

---

## Coordinate system
- **World coords**: node `x`, `y` positions
- **Canvas pixel** = `worldX * zoom + panX`, `worldY * zoom + panY`
- `draw()` calls `ctx.save(); ctx.translate(panX, panY); ctx.scale(zoom, zoom);` — all drawing is in world coords
- `nodeAt(offsetX, offsetY)` converts canvas pixel → world to hit-test nodes

---

## Core rendering (`draw()`)
Draw order (back to front):
1. Background (fill / bg image)
2. Dot grid
3. Shaded areas (`REGIONS`) — sit behind everything else
4. Loop group indicators (lock badge only)
5. Edges (quadratic Bezier for normal; `ctx.arc()` for loop edges; animated dashes when `flowAnim` is on)
6. Loop mode preview (while building a loop), Select-mode marquee/rings
7. Nodes (shape fill → image/icon → label)
8. Hover panel, connect preview

**Never call `ctx.save()` without a matching `ctx.restore()`.**
All line widths, font sizes, dash patterns must be divided by `zoom` to stay screen-constant.

---

## Node structure
Verified live against a running map's actual node object:
```js
{
  id, type,            // type: 'process' | 'centre'; argument-map nodes also carry argPart
  x, y, pinned,         // fx/fy are D3's pin coords, set when pinned
  label, shape,         // shape: 'circle' | 'square' | 'rectangle' | 'diamond' | 'triangle' | 'hexagon' | 'pill' | 'star' | 'none'
  nodeSize, titleSize,  // 'small' | 'medium' | 'large' — per-node override; NODE_SCALE/TITLE_SCALE scale everything together on top
  colour, nodeImg, iconId,  // nodeImg: data URL (photo or SVG icon); null if none
  catId, area, tags,
  notes, videoUrl, customFields,   // customFields keyed by the map's own field defs (FIELD_DEFS)
  date,                 // 'YYYY-MM-DD'; undated items always show regardless of date filters
  merged, mergedFrom, missingSince,  // import/merge bookkeeping
  stakeRole, stakePower, stakeInterest, stakeStance,  // stakeholder-map fields, blank on other map types
  grants, contacts, groupSize, groupStatus, trainingCompleted, mainAreaOfDelivery, protectedCharacteristics, operationalTimetable, // sector-specific fields (council/VCFS maps)
}
```
`nodeDims(n)` returns `{r,w,h,FS}` for a node's drawn size — grep it for how `nodeSize`/`NODE_SCALE` combine.

### Shape helpers
- `drawNodeShape(ctx, x, y, r, shape, zoom)` — clips/fills the shape path
- `shapeImageBox(x, y, r, shape)` — bounding box for image fill
- `nodeEdgePt` / `rayPolyEdge` — point on a node's border toward another point; both defined **inside** `draw()`, not globally accessible

---

## Edge structure
Verified live:
```js
{
  from, to,             // node ids — resolved to objects after D3's sim runs
  strength,             // 'weak' | 'moderate' | 'strong' | 'loop'
  note, colour,         // optional label / override hex
  twoWay, arrow,         // arrow: 'none' | 'forward' | 'backward' | 'both' — see arrowOf(e) for the legacy twoWay fallback
  polarity,              // systems/stakeholder maps: '+' | '-' | null — the "Polarity" sign on a connection
  hasDelay, dotted, date,
}
```
- **Loop edges** (`strength==='loop'`): drawn as `ctx.arc()` using a per-draw `loopEdgeCentroid` map
- **Normal edges**: quadratic Bezier, control point offset perpendicular to chord
- Style sourced from `LOOP_CONNECTION_STYLE` (loop edges) or `CONNECTION_STYLES` (normal)
- **Flow animation**: when `flowAnim` is on (systems maps only, see `_flowShouldRun()`), dashes animate along each edge at the speed set by `flowSpeed` / `FLOW_SPEEDS`. State: `flowAnim`, `flowSpeed`, driven by `flowTick()`/`flowEnsureRunning()`. Both ride in `snap()`/`restoreSnap()` so they travel with the map, including into the shared viewer.
- **Polarity / plain words**: hovering a connection shows the sign and, underneath, a plain-English sentence derived from it — grep `polTitle`/`polarity` in `draw()`'s hover-panel code, and `_rippleHelpHead`/`_rippleBothHelp` for the Ripple panel's explainer text.

---

## Loops (feedback loops, systems maps)
```js
{
  id,          // 'loop_' + timestamp
  nodeIds,     // ordered array of node ids in the loop
  direction,   // 'cw' | 'ccw'
  locked,      // true after confirmLoop()
  cx, cy, radius,  // loop circle, world coords
}
```
Built via loop mode (`mode==='loop'`) → `confirmLoop()` pushes onto `loops[]`. `classifySystemsLoop()` labels a loop as reinforcing/balancing from its edge polarities. Loop group indicator (drawn before nodes) is a lock badge only — no fill or ring.

## Shaded areas (`REGIONS`) — not loops, not clusters
Hand-drawn coloured areas behind a group of nodes, built with the Shade tool (`mode==='region'`). Array: `REGIONS`, each a hand-drawn polygon (`regionPts(r)`) with its own colour/strength/name, reordered front-to-back by `currentRegion()`'s z-order helpers. `regionAt(sx,sy)` is edge-only (so shading never swallows a click meant for a node); `regionUnder(sx,sy)` is a full point-in-polygon test used by right-click alone. Right-click inside a region (any mode) → Edit or Remove; removing one never touches the nodes inside it.

## Clusters (`CLUSTERS`) — right-click only, not in the Map Editor
Separate from both of the above. Right-click a node → "Arrange exclusive neighbours as cluster" or "Cluster highlighted nodes here" → `ctxCreateCluster()` → `createCluster()` → `arrangeCluster()` spreads the group over several rings. `clusterForNode(id)` / `dissolveCluster(id)` / `updateCluster(id,key,value)`. Dissolving a cluster leaves the nodes and their connections untouched.

---

## Select mode (lasso / multi-select)
Toolbar button `#btn-select` → `setMode('select')`. Draw a lasso to add nodes, Alt-drag to remove, click a node to toggle, drag a selected node to move the whole group. State: `selectedIds` (Set), `marquee` (box while dragging), `selDrag`. Selection is transient, not saved in the map itself. `isolateSelection()` hides everything outside the selection and scopes At a glance/Insights to just those nodes; `saveSelectionAsView()` turns the current selection into a Saved View.

## Saved Views
Named snapshots of filters + display + (optionally) a hand-picked node set. Array: `savedViews`. Key functions: `saveCurrentView()` / `captureSavedView(name)` / `applySavedView(id)` / `renameSavedView(id)` / `deleteSavedView(id)`. Applying a hand-picked view isolates to just those nodes; a filter-only view re-applies the filters and fits the map. A view also remembers the zoom/pan it was saved at (`restoreSnap`'s camera-position fields) and glides back to it on apply. Saving/renaming/deleting use small styled dialogs, not the browser's native prompt/confirm.

## Ripple panel
Side-panel tab (not a top banner). `ctxKnockOn()` kicks off `computeKnock(originId)`, which walks the graph by polarity and buckets every reachable node into goes-up / goes-down / pushed-both-ways / direction-unclear. `renderRipplePane()` draws the four groups; each row opens to show the chain of links and signs that produced it. `_rippleHelpHead()` / `_rippleBothHelp()` build the folding plain-words explainers under each group heading.

---

## Icon picker
Right-click context menu → "Choose icon" → `ctxOpenIconPicker(event)`. Icons defined in `PUDDL_ICONS` array (Feather-style SVGs). `applyNodeIcon(icon)` generates an SVG data URL and sets it as `n.nodeImg`. Grid is built once (`_iconGridBuilt` flag) and cached in `#icon-picker-grid`.

---

## Context menu (`#node-ctx-menu`)
Right-click on a node → current button set, top to bottom: Focus on this (`ctxFocusView()`), Report on this (`ctxOpenProfile()` — opens the one-page item profile), Reposition (pinned, non-centre nodes only), cluster actions (`ctxCreateCluster`, `ctxToggleClusterLock`, `ctxRemoveFromCluster`, `ctxDissolveCluster`), Upload image, Choose icon, Outline toggle, Video link, Remove video/image (when set), Knock on (`ctxKnockOn()` — ripple), Delete node. `ctxMenuNodeId` tracks which node was right-clicked. Right-click a shaded area instead shows a separate `#region-ctx-menu` (Edit / Remove).

## One-page item profile ("Report on this")
`ctxOpenProfile()` → `openNodeProfile(id)` → `buildNodeProfileHTML(id)`, shown in the `#profile-modal-bg` modal. Coloured tiles (connections, how many are cut off if removed, group), a plain-words card (`_repCard`), the item's notes, then every connection ranked strong to weak — click one to close the modal and jump to it on the map. Works off the whole map even under a filter. Editing-only: not emitted to the shared viewer.

---

## Reports
Opened via `openReport()`; tab-switch via `switchReportTab(tab)` / `renderReportTab(tab)`. **Tab keys are not what you'd guess**: `'summary'`, `'matrix'` (= the Connections tab, not `'connections'`), `'strength'`, `'changes'`.
- `buildSummaryReport()` — systems/network/stakeholder summary (title block, headline, tiles, mini map, "where to act/look first" cards)
- `buildConnectionsReport(noGrid)` — key players, Bridges/Gaps cards, name look-up, shortest-route finder (`_shortestPath(adj,a,b)` / `_routeFind()` / `_routeShow()`), group grid; old one-big-grid version still exists as `buildMatrixReport()`
- `buildStrengthReport()` — who's held tightest, strong/weak connection lists
- `buildChangeReport()` — added/removed/changed items, version compare, gainers/losers
- `buildPrintReport()` — the separate print/PDF renderer; does not call the three tab builders above, has its own layout
- `_rName(id,label)` / `_reportGoto(id)` — any name shown across these tabs is clickable to jump to that item on the map, but only if it still exists on the current map (a removed item renders as plain text)

---

## Sharing — `viewer.html` is generated, never hand-edited

`viewer.html` is what people are sent when a map is shared. It is **generated**
from `index.html`:

```
python3 tools/build-viewer.py
```

**Re-run it after any change to rendering, the hover panel, insights, the reports, or the
presentation**, or shared maps will drift from the real thing.

The generator walks the call graph out from a list of viewer entry points and
emits only what is reachable, so there is one copy of the drawing code rather
than a second renderer to keep in step. Editing, import, export, saving, the
account and the cloud are unreachable from those entry points, so none of it is
emitted. It refuses to write the file if any `FORBIDDEN` name slips through —
check `tools/build-viewer.py`'s `FORBIDDEN` list for exactly which names those
are (it currently includes things like `saveFile`, `exportJSON`, `importJSON`,
`cloudSaveCurrent`, `confirmWho`, `signInWithPassword`, `SUPABASE_ANON_KEY`,
`SUPABASE_URL`) — and it strips buttons whose handlers were not emitted, so no
dead controls are left on screen. After running it, the build's own summary
tells you `editor code : none` (good) or names what leaked.

Why it exists: `saveFile()` used to write `document.documentElement.outerHTML` —
the whole app with a CSS class set. Anyone sent a "view-only" file had a
complete working copy of Puddl. The viewer contains no editor.

`saveFile()` fetches `viewer.html` at save time and injects the snapshot into
both `#puddl-viewer-data` (what the viewer reads) and `#puddl-saved-state` (what
Puddl's own importer reads, so a shared file can still be opened back up).
It needs the app to be online. `viewer.html?src=<url>` loads a map from a URL
instead, which is how hosted share links work.

## Persistence
### Undo/redo
- `saveState()` → pushes `snap()` JSON onto `history[]`
- `restoreSnap(s)` → restores from JSON; re-links edge source/target objects, reloads node images, calls `buildSim()` + `draw()`
- `snap()` serialises nodes, edges, loops, regions, clusters, savedViews, flow on/off + speed, and all the display/filter settings — grep `function snap(` for the full field list, it grows often

### File save/load
- `exportJSON()` / `importJSON()` — download/upload `.puddl` JSON file
- `exportPNGSnapshot()` — renders canvas to PNG download

---

## Settings panel (Map Editor)
Opened via the sliders button in the toolbar; always opens on the Nodes tab regardless of where you were when you last closed it. Tabs cover: node size / title size sliders, connection style presets, flow speed slider (systems maps), loop connector style (presets + colour/width/dash/arrow/double, live preview), background image upload, export/import buttons. Clusters are **not** here — they're right-click only (see Clusters above).

---

## UI patterns
- **Status messages**: `showStatus(text)` — appears in toolbar
- **Mode switching**: `setMode(m)` — cleans up previous mode state; modes are `'move' | 'connect' | 'delconn' | 'loop' | 'select' | 'region'`
- **Dark/light theme**: `document.documentElement.setAttribute('data-theme','dark')`
  `_dark` local variable in `draw()` = `getAttribute('data-theme')==='dark'`
- **Startup modal**: `#who-modal-bg` → `confirmWho()` dismisses it and sets `projectName`
- **CSS variables**: `--surf`, `--surf-2`, `--surf-3`, `--ink`, `--ink-2`, `--bdr`, `--bdr-m`, `--radius`, `--radius-lg`, `--shadow-lg`, `--shadow-xl`, `--acc` (accent blue)

---

## Conventions to follow
- **Never read the full file** — grep for the symbol, then targeted reads
- **Never cite a line number in docs or commit messages** — the file grows too fast for them to stay true; cite the symbol name instead
- **All canvas measurements divided by `zoom`** for screen-constant sizes
- Match existing UI style: `var(--surf)`, `var(--bdr)`, `DM Sans`, `border-radius: var(--radius-lg)`, `box-shadow: var(--shadow-xl)`
- Use `ctx.save()` / `ctx.restore()` around every drawing block that changes state
- Call `saveState(); markUnsaved();` after any user-driven data change
- Call `draw()` to refresh the canvas
- Add `buildSim()` after structural changes that affect the force simulation
- Prefer minimal edits — grep → targeted read → Edit tool (never rewrite the file)
- After touching anything reachable from the viewer (rendering, hover panel, insights, reports, presentation), rebuild `viewer.html` and confirm its build summary says `editor code : none`

---

## Claude and Codex coordination

Before starting work, read and follow `AI_WORKFLOW.md`. Claude must use a `claude/<task>` branch and a separate worktree/folder from Codex. Check active branches and pull requests for overlapping work, and do not edit an area currently owned by another agent.

---

## How to report work to Jaime

Jaime listens back to replies as audio. Technical detail is noise to him.

When a job is done, say only what changed, in plain words: what the software did
before, what it does now. A few lines. Then stop.

Do not include: file paths, line numbers, function or variable names, branch or
commit names, test output, byte or node counts, the sequence of steps taken, or
what was tried and didn't work. None of it helps him.

All of that belongs in the commit message, not the reply.

If a decision is genuinely needed from him, ask it in one sentence at the end.
