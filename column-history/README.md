# Column history

Interactive tool: [focus-column-history.html](focus-column-history.html). Pick any FOCUS column to see,
version by version, which datasets carried it, when it was new, changed, deprecated, or removed, and a
word-level diff of each reworded definition. With no column picked, it lists every column by version.

The schema maps embed this page in their side panel (the &#8634; glyph on a column). Like spec compare,
it takes its state from the URL hash: `#col=BilledCost&ds=cost-and-usage&from=v1-0&to=v1-5&changes=1`,
plus `&embed=1` for the panel.

## Data

`data/columns.js` and `data/columns.json` are generated from the schema map, which stays the single
source of truth. Rebuild them after changing `schema-maps/FOCUS_Schema_Maps.html`:

    python3 column-history/build-data.py

`--check` exits 1 if either file is stale. Standard library only.

`columns.js` sets `window.FOCUS_COLUMN_HISTORY` (a script, not JSON, so the page also works from `file://`):
`versions` lists each version sheet in order with its ratification date and every column entry on it
(ID, display name, dataset, category, flags `N` new, `C` changed, `D` deprecated, `M` mandatory, change
and deprecation notes, specification link, and whether the dataset is a preview). Descriptions are
stored once in `texts` and referenced by index.

`columns.json` holds the same data for other programs to read. `format` is the format version, raised when
a change would break readers. Each entry in `versions` has `version`, `status` (the sheet's date line),
`ratified` (ISO date, or null if not ratified), and `columns`. Each column has `id`, `name`, `dataset`,
`category`, `text` (an index into `texts`), `introduced`, `url`, the booleans `new`, `changed`,
`deprecated`, `mandatory`, and `preview`, and, where they apply, `changeNote` and `deprecationNote`.

These are unofficial community tools. If a tool and the published specification disagree, the
specification is right.
