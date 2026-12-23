# Records

## What it is

**Every record in your project, in one grid.** This is where you browse, find, select, tag and change documents. Search, tagging, bulk changes and export all start here.

## Where it lives

**Records** in the sidebar. It needs an open project.

## The grid

- **Paging, sorting and filtering run over the whole project**, not just the page you see. Click a column header to sort. Numbers sort as numbers (2 before 10) and dates sort by date, even when a column mixes date formats.
- **Long values** are cut off with "…"; hover over one to see all of it. A blank value shows as a grey **—**.
- **Columns:** show or hide them from the columns menu in the toolbar. The system columns `id`, `source_file` and `load_date` are hidden to start with. **Tags** and **Produced** (which production volumes a record went out in) are columns you can turn on there too.
- **Density:** the toolbar's three density buttons switch between compact, standard and comfortable rows.
- **An empty grid says why**: no records loaded yet, no records matching your search or filter (with a button to clear it), or an error loading records (with **Retry**).

### The status column

Each record's status column shows coloured dots:

| Dot | Means |
|---|---|
| Red, amber, blue | The record has validation errors, warnings or info findings. Hover to see the counts. |
| Purple | A bulk operation changed this record and hasn't been undone. Hover to see how many operations and fields. |

## Finding records

- **Quick filter:** type in the toolbar box to show records where any visible column contains the text.
- **Go to a record:** pick a field in the go-to control (a Bates field such as BEGDOC is picked for you), type a value and press **Enter** or click **Go**. The grid jumps to the first record whose value starts with what you typed, so `ABC001` finds `ABC001234`.
- **Advanced search:** click **Advanced** for searches with several conditions, saved searches and combined searches. See [Search](search.md).
- **Filter to a value:** right-click a cell and choose **Filter to this value**. Shift-click it to add the condition to your current search instead of replacing it.

When a search is active, the toolbar shows **Filtered by search · Clear**.

## Selecting records

Tick rows to select them. **Your selection is kept across pages, sorting and filtering.** To select everything your current search or filter matches, across every page, use **Select all N matching the current filter**.

Tags, bulk operations and export can all work on the selection.

## Looking at one record

Click a row to open the **detail panel** on the right, with every field of the record.

- **J** or **↓** goes to the next record and **K** or **↑** to the previous one, moving onto the next or previous page when needed. **Esc** closes the panel.
- If the record you're on drops out of the grid (for example after a search), the panel says it's not visible in the current view, with **Clear filter** and **Bring into grid**.

## Right-click menu

| Item | Does |
|---|---|
| **Copy cell value** | Copies the cell. |
| **Copy row as TSV** / **Copy row as JSON** | Copies the record's visible columns, ready to paste into Excel or elsewhere. |
| **Open detail** | Opens the detail panel. |
| **Add tag…** | Tags the record (or the selection). See [Tagging](tagging.md). |
| **Open native file** | Opens the file a path field points to, in its usual program. Shown only on path fields. Each open is recorded in the audit trail. |
| **Filter to this value** | Filters the grid to records with the same value. |

## The toolbar's other buttons

| Button | Does | Guide |
|---|---|---|
| **Bulk operations** | Changes a field across many records at once. | [Bulk operations](bulk-operations.md) |
| **History** | Lists past bulk operations and undoes them. | [Bulk operations](bulk-operations.md#undoing-a-run) |
| **Tags…** filter / **Manage tags…** | Filters by tag; renames, recolours or deletes tags. | [Tagging](tagging.md) |
| **Export…** | Opens Export set to your selection, else your search, else all records. | [Export](export.md) |

## Large projects

DatoLens is built for projects of up to about 500,000 records. Paging very deep into a project that size (past about page 4,000) gets slower.
