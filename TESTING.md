# Still to check on `claude/flow-animation`

Everything built on 2–4 Dec 2026 that has not been tried on a real map.
Tick as you go. Anything that fails, note what you did and what happened.

---

## Layout

- [ ] **Shading behind nodes.** Shade button in the toolbar. Draw a loop around part of
      the map. It should fill with colour, sit *behind* the nodes, and come out smooth
      rather than scribbly.
- [ ] **Shapes follow their nodes.** Drag a node that was inside a shape, or re-arrange
      the map. The shape should travel with the group, keeping the outline you drew.
- [ ] **Shapes drawn over empty space stay put.**
- [ ] **Clicking still works through a shape.** Nodes sitting on top of shading must stay
      grabbable. Only the outline and the name should respond, and only in Shade mode.
- [ ] **Shape panel.** Click an outline: name it, change colour, change how strong the
      shading is, push it behind or in front of another shape, remove it. Removing a shape
      must not touch the nodes inside.
- [ ] **Done on the shape panel** shuts it and leaves the area alone.
- [ ] **Right-click a shaded area**, anywhere inside it, in any mode. Edit opens the panel,
      Remove deletes the area and leaves the nodes. Right-click a node still gives the node
      menu, and only one menu is ever open.
- [ ] **Big hub fans.** Import something like Carrfield with a 30-connection hub. The fan
      should sit on two or three rings, roughly the size of its neighbours, not a giant
      wheel. Nothing overlapping.
- [ ] **Small fans unchanged.** A hub with four or five should look as it always did.
- [ ] **Clusters.** Right-click a node, arrange its neighbours as a cluster. Should spread
      properly on several rings, not pile up. The spacing slider should never create a heap.

## Sliders and the Map Editor

- [ ] **Node size slider** (Nodes tab). Everything grows and shrinks together. Nodes you
      made bigger yourself, and hubs grown by their connections, keep their difference.
- [ ] **Title size slider** (Nodes tab, under Titles). Same again for the text.
- [ ] **Flow speed slider** (Connections tab, with curve / line strength / arrow size).
      Five steps. Switch flow on from the toolbar on a systems map and check 1 is slow and
      5 is fast.
- [ ] **Map Editor opens at the top**, on the Nodes tab, however far down you were when
      you pressed Done.
- [ ] **Clusters are gone from the Map Editor** and still work from right-click.
- [ ] **Merge marks** only appear as a setting on a map where something was merged.
- [ ] **New words for items** (People, Groups, Places, Teams, Partners, Factors and so on)
      and they show through in At a glance and the report.

## Ripple

- [ ] **Opens in the side panel**, on its own Ripple tab, not a bar across the top.
- [ ] **Map shrinks to fit** when the panel opens, and spreads back out when folded away.
- [ ] **The four groups** read correctly: goes up, goes down, pushed both ways, direction
      unclear.
- [ ] **Open a row** and it shows the chain of links and signs that got there, nearest
      first, with the verdict underneath.
- [ ] **Something reached by two routes** shows both, so you can see which one disagrees.
- [ ] **Centre on this** inside an opened row glides the map so that item sits in the middle
      of the space you can see, clear of the zoom buttons and the bar along the bottom.
- [ ] **Press it again** and the map goes back exactly where it was, the button reading
      "Put the map back". Move the map by hand in between and that offer goes away.
- [ ] **Cancel** clears the highlights and the tab disappears.
- [ ] **More "pushed both ways" than before.** This is the bug fix, and it is expected.
      Spot-check one: open its routes and confirm the two routes really do disagree.

## Polarity wording

- [ ] **Hover a connection.** Reads "Polarity — Positive (+)" with the plain sentence in
      the two names underneath.
- [ ] **A connection with no sign** says so on hover rather than staying silent.
- [ ] **A connection with no arrow** says the map cannot tell which affects which.
- [ ] **Side panel explainer** at the top of the Ripple tab, folds away and stays folded.
- [ ] **All four group explainers.** Under each of goes up, goes down, pushed both ways and
      direction unclear there is a folding "what this means". Shut to start with, opens and
      shuts, and each one only appears when that group has something in it.
- [ ] **Edit link box** shows one grey line under the + / − buttons, in the two names,
      changing as you press them.
- [ ] **Legend** lists polarity under its own heading, not under Connection strength.

## Saved maps

- [ ] **Tick boxes** to delete several at once.
- [ ] **Delete confirmation appears next to the row**, in red, not as a pop-up at the top.

## Saving and sharing

- [ ] **Save and reopen a map.** Shaded shapes, node size, title size and flow speed all
      come back.
- [ ] **Share a map and open the link.** Shaded shapes show. The ripple and the hover
      wording work. No editing controls leak in.
- [ ] **Undo** after drawing a shape, resizing nodes, or changing a flow speed.


---

## Reports (5-6 Dec)

- [ ] **Systems summary.** Open Report on a systems map. Title block, headline, tiles, mini map with one item ringed, "where to act first", loop rings. Nothing clipped.
- [ ] **Connections tab** on a big map (50+): tiles in colour, statements, key players each saying what is lost, Bridges and Gaps cards, look-up finds a name and lists its links.
- [ ] **Connections tab on a map with groups:** group grid appears, "no link between groups" and "links different groups" cards make sense.
- [ ] **Connections tab on 25 items or fewer:** the full grid sits folded at the bottom.
- [ ] **Print / PDF and Export image** of the new systems summary look right.
- [ ] **Double-click** the map to zoom in, again to zoom out, in the app and in a shared link.
- [ ] **Drag** a node or the canvas and let go off-screen: nothing stays stuck to the mouse.

- [ ] **Strength report:** coloured boxes, statement cards, bars with the strong/moderate/weak strip. On a map where every link is the same strength it says nothing can be compared.
- [ ] **Change report:** with two saved versions, names of new and removed items, who gained and lost links. With dates on the map, the "in words" cards read sensibly.
- [ ] **Print / PDF** on a systems map and a network map: real print preview, every page readable, folds opened, no search box, dark mode still prints on white, page breaks fall between sections.
- [ ] **Network summary** on a real map (30+ items): headline, boxes, mini map with one item ringed, "where to look first" cards all read sensibly. Only checked as text on a near-empty test map so far.
- [ ] **Stakeholder summary** on a real stakeholder map: grid puts people in the right box, dot colours match their stance, cards name the right people. With nobody scored it says so instead of showing an empty grid.
- [ ] **Print: "For the meeting" page** exists as page two, with key points, an empty Actions table and notes lines, footer on every page, no card cut in half by a page break.
- [ ] **Print on a big map (100+ items):** lists stop at 12 with an "and N more" line; the report stays a sensible length.
- [ ] **Find box in long lists:** open a folded list of more than 12 names in the Strength report; typing a name narrows it.
- [ ] **Spreadsheet button:** downloads a file that opens in Excel with Summary, Items, Connections (plus Bridges, and Loops on a systems map). Figures match the report. Not yet opened in Excel.
- [ ] **PowerPoint button:** downloads a .pptx that opens in PowerPoint with the title, figures, map picture, key points, chart slides. Text fits its boxes, map picture is not stretched, the chart slides show numbers. Stakeholder maps get the grid slide, systems maps the loops slide. Only checked that the file builds, not opened in PowerPoint.
- [ ] **Print colours:** in a real print preview the bars, the coloured boxes and the dots show without ticking "Background graphics".
- [ ] **Saving/renaming a view:** small styled dialog, not the browser's own prompt box. Enter saves/confirms, Escape or clicking outside cancels, Cancel leaves the name as it was.
- [ ] **View remembers position:** zoom and pan in on a map, save a view, move elsewhere, apply the view — it glides back to the same zoom and position (unless it's a hand-picked view, which isolates to its nodes instead).
- [ ] **Deleting a view:** small styled warning, not the browser's confirm box, Delete shown in red.
- [ ] **Naming a view:** Chrome no longer offers to save it as a password, and no email autofill suggestion appears in the box.
- [ ] **Report on this** (right-click an item): tiles, plain-words card, notes, connections list all correct; clicking a connection jumps to it on the map. Try on an item hidden by a filter — it should say so and still show figures from the whole map.
- [ ] **Click a name in a report** (Connections/Strength/Change tabs): closes the report, jumps to that item on the map. Try it in the Change tab on a removed item — the name should NOT be clickable.
- [ ] **Shortest route** (Connections tab): pick two people, see the step count and full chain; Show on the map lights up that exact chain and closes the report. Try two people with no path between them — should say so plainly.
