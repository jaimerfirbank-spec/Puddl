# Test spreadsheets

One for each map type, built to the exact column layout the app's own "Download spreadsheet
template" produces. Nobody real is in them — fictional people and organisations in a plausible
council/health-and-care setting, so they're safe to keep in the repo and to demo with.

Each one is deliberately a bit messy, the way a real spreadsheet someone fills in over months
actually looks: mixed capitalisation on connection types ("Strong" / "weak"), blank optional
cells, more than one connection in a single "Connected to" cell, a genuine duplicate name to
check the importer merges it, and (on the two signed map types) mixed ways of writing polarity
(`+`, `positive`, `-`, `minus`) including a couple left blank on purpose.

- **general-map-test-data.xlsx** — a food bank referral network, 30 rows, one extra custom
  field ("Role").
- **network-map-test-data.xlsx** — a community partnership, 30 rows, "Connected to main node"
  used on direct partners, one deliberate duplicate name to test merging.
- **systems-map-test-data.xlsx** — the adult social care workforce causal loop (staffing,
  burnout, caseload, quality of care and what feeds back into what), 31 rows, signed with +/-.
- **stakeholder-map-test-data.xlsx** — stakeholders around a regeneration project, 28 rows,
  mostly two-way connections, signed as alliance (+) or friction (-).

All four were run through the real importer and checked: every row's connections and signs came
out right, the duplicate name merged into one node, and the custom field columns came in. Import
> Import from spreadsheet in the app, map type set to match the file, then pick the file.

Swap in real anonymised data later if you get hold of some — these are just to test against and
to demo with until then.
