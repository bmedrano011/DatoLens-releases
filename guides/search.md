# Advanced Search

## What it is

A **field-aware query builder** for finding documents in a loaded project. Rather than a separate search screen, search is integrated into the **Records** page: you build conditions, and the **same records grid filters in place** — the way Concordance/Relativity work, not a second results table.

Key property: searches run against your **live data**, so any field edits, transforms, or new loads are **instantly searchable — there is no "rebuild the index" step**.

## Where it lives / how to open

- **Records** page → **Advanced** button (in the toolbar) → opens the search drawer.
- **Records** page → **right-click any data cell** → **"Filter to this value: \<label\>"** — applies a single `equals` (or `is_empty` for blank cells) condition immediately, no drawer needed. Shift-click the item to **add** the condition to the current active criteria rather than replacing it.
- When a search is active, the toolbar shows a **"Filtered by search · Clear"** chip.
- The simple quick-filter box (single-term, any visible column) is separate and still there; when an advanced search is active, it takes over the grid until you **Clear**.
- **Audit trail:** running a search (drawer, saved-search load, combine, or Filter to Value) records a `Search` entry in the audit log with the full criteria and values — visible in the **Audit Trail** report on the Reports page. Paging/sorting the same results does not add extra entries.

## Building a query

1. Add one or more **conditions**. Each condition = **Field · Operator · Value**.
   - **Field:** any loaded field, **"Any field"** (matches across all columns), **Tags**, or **Productions** (see [Productions](#productions)).
   - **Operator:** see the table below.
   - **Value:** adapts to the operator — one box normally, *two* for `between`, *none* for `is empty`.
2. Combine conditions with **All (AND)** or **Any (OR)**.
3. A live **"N records match"** count updates as you build.
4. **Search** → the grid filters, with **matching text highlighted** in amber.
5. **Refine:** reopen **Advanced** — it's pre-filled with your current query — add a condition, Search again → results **narrow**.
6. **Clear** → back to all records.

## Operators

| Operator | Matches | Example |
|---|---|---|
| **contains** / **does not contain** | value appears anywhere / doesn't | `contains "invoice"` |
| **equals** / **does not equal** | exact value (case-insensitive) | `equals "Smith"` |
| **starts with** / **ends with** | prefix / suffix | `starts with "MFG_"` |
| **is empty** / **is not empty** | null or blank / has a value | — |
| **matches wildcard (`*` `?`)** | glob pattern (see below) | `*.pdf`, `INV*`, `Doc?.txt` |
| **matches regex** | full regular expression | `^PROD\d+$` |
| **between** | value in a range (type-aware) | date/number `between A and B` |
| **greater than** / **less than** | comparison (type-aware) | `PageCount > 10` |

**between**, **greater than** and **less than** (and **equals** / **does not equal**) are **type-aware**: numeric fields compare as numbers, date fields as dates, everything else as text — so a Bates/number field won't sort "10 < 2". See [Date & numeric ranges](#date--numeric-ranges-date-culling) below.

## Productions

Pick **Productions** in the Field list to search by which production volumes a document went out in. The value is chosen from your production volumes (exports recorded as a production; see [History and productions](export.md#history-and-productions)), not typed.

| Operator | Matches |
|---|---|
| **produced in** | records in **any** of the chosen volumes |
| **not produced in** | records in **none** of the chosen volumes (including records never produced) |
| **never produced** | records in no production at all (no value to choose) |

A Productions condition combines with other conditions exactly like Tags: under **All (AND)** or **Any (OR)**, in combined searches, saved searches and recent searches. With no volume chosen, a **produced in** / **not produced in** row is incomplete and isn't sent. The audit trail records the production **ids**, for example `produced in productions [3, 5]`, because volume names can't be looked up when the summary is written.

To see the volumes for each record on the grid, turn on the **Produced** column (it's off by default) in **Show / hide columns**.

## Date & numeric ranges (date culling)

When a **date** or **number** field is selected together with a comparison-family operator (`between`, `greater than`, `less than`, `equals`, `does not equal`), the value input adapts automatically:

- **Date field** → a **native date picker** (no text input). Select a date and the grid filters to records in that range.
- **Number field** → a **numeric input**. Type a number and comparisons work as numbers (e.g. `PageCount > 10` correctly excludes both "2" and "9", not just values whose text sorts above "10").

**Date format handling.** Date comparisons understand the nine date formats DatoLens recognises, so a column that mixes formats still compares correctly:

| Format | Example |
|---|---|
| ISO 8601 with a time | `2024-01-15T09:30` |
| YYYY-MM-DD | `2024-01-15` |
| MM/DD/YYYY | `01/15/2024` |
| MM-DD-YYYY | `01-15-2024` |
| DD.MM.YYYY | `15.01.2024` |
| M/D/YY | `1/15/24` |
| Mon DD, YYYY | `Jan 15, 2024` |
| DD Mon YYYY | `15 Jan 2024` |
| YYYYMMDD | `20240115` |

A value in any other shape, or one that isn't a real date, is **left out of date-range results** rather than placed in the wrong spot. To find those values, run the **Date Consistency** check on the Validate page. To rewrite a column into one format, use the **Normalize dates** bulk operation (see [Normalizing dates](bulk-operations.md#normalizing-dates)).

**Quick reference:**

| Field type | Operators | Input |
|---|---|---|
| Date | between, greater than, less than, equals, does not equal | date picker |
| Number | between, greater than, less than, equals, does not equal | number box |
| Text, or Any field | all operators | text box |

## Wildcard — read this (it's glob-anchored)

The wildcard operator uses **glob** semantics, exactly like file search:

- `*` = any run of characters, `?` = exactly one character.
- **The literal text is positionally anchored.** A bare `*text` means **"ends with text"**, not "contains text".

| You want… | Pattern |
|---|---|
| **Contains** "datolens" anywhere | `*datolens*` |
| **Ends with** "datolens.com" | `*datolens.com` |
| The `@datolens.com` domain | `*@datolens.com` |
| **Starts with** "jane" | `jane*` |

> Common gotcha: searching `*datolens` returns **0** results for `jane.doe@datolens.com` — because the email *ends* in `.com`, not `datolens`. Use `*datolens*` (contains) or the **contains** operator. The search field shows a hint reminding you of this.

Every other character in a wildcard value, including `%` and `_`, is matched literally.

### `contains` vs. `wildcard` — which do I use?

They overlap, but differ in two ways: **where the match is anchored**, and **whether `*`/`?` are treated as special characters**.

| | **contains** | **wildcard** |
|---|---|---|
| Match position | anywhere in the field | positionally anchored to where you put `*`/`?` |
| Your text | fully **literal** (no special chars) | `*` and `?` are **wildcards**; other chars literal |

**Key equivalence:** `contains "report"` is exactly the same as `wildcard "*report*"`. Wildcard is a **superset** — it can do "contains" (`*…*`) *and* things `contains` cannot:

| You want | `contains` | `wildcard` |
|---|---|---|
| "report" anywhere | `report` | `*report*` |
| **ends with** `.pdf` | — (not possible) | `*.pdf` |
| **starts with** `INV` | — (use the **starts with** operator) | `INV*` |
| `Doc` + one char + `.txt` | — (not possible) | `Doc?.txt` |
| interior pattern `INV…2024…pdf` | — (not possible) | `INV*2024*.pdf` |

**Rule of thumb:**
- Reach for **contains** when you just want "this text appears somewhere" — simplest, nothing to think about.
- Reach for **wildcard** when **position matters** (file extensions, Bates prefixes) or you need single-character `?` slots.

> Repeat of the gotcha above, because it's the #1 confusion: with wildcard, `*report` (no trailing `*`) means **ends with** "report" and will **not** match `report.pdf`. If you meant "contains", use `*report*` or just the **contains** operator.

## Regex

- Full regular expressions, matched against each value.
- **Validation:** a syntactically invalid pattern (e.g. `[`) turns the field red with *"Invalid regular expression"* and **disables Search** until fixed. Pathological "catastrophic backtracking" patterns are rejected by the engine with a clear message (they can't hang the app).
- **PII presets:** a **"PII ▾"** quick-pick on the regex field inserts ready-made **SSN / Phone / Email** patterns — no regex knowledge required.

## Hit highlighting

When a search is active, the **matched portion** of each cell is highlighted in amber — for **contains/equals/starts-with/ends-with (literal), regex, and wildcard** matches alike. Overlapping matches merge cleanly. Normal browsing (no active search) is unhighlighted. Literal matches are case-insensitive; regex matches follow the pattern's own flags.

## Saved searches & combining

Frequently-run queries can be **saved by name** and reused across sessions — they are saved in the project, so they are still there when you reopen it.

- **Save:** build a valid query, then in the drawer's **Saved searches** panel type a name and click **Save**.
- **Load:** click **Load** on any saved search — it seeds the builder *and* runs immediately, filtering the grid.
- **Delete:** the trash icon removes a saved search (it does not touch your data).

### Combining two saved searches

Once you have **two or more** saved searches, a **Combine** composer appears. Pick **Search A**, an operator, and **Search B**, then **Run combined**:

| Operator | Result | Set meaning |
|---|---|---|
| **in both (AND)** | records matching A *and* B | intersection |
| **in either (OR)** | records matching A *or* B | union |
| **in A but not B (NOT)** | records matching A, excluding any that match B | difference |

A live record count previews the combined result before you run it. When a combined search is active, the toolbar chip reads **"Filtered by combined search · Clear"**. **Clear** returns to all records.

> This beta combines exactly **two** saved searches (`A op B`).

### Saving a combination

If you'll want to re-run the same combined query later, name it and click **Save** (next to **Run combined**) — it's saved in the project like any other saved search.

- Saved combinations appear in the **Saved searches** list with a small **"Combined"** badge (e.g. `A ∧ B`).
- **Run/delete only** — a saved combination can't be reopened in the condition builder (the builder only understands single searches), and it can't be picked as an operand (**Search A**/**Search B**) for another combination. A tooltip on the badge explains this.
- **Load** on a combined row runs it immediately and closes the drawer, same as a single saved search's Load, just without the builder-seeding step.

## Recent searches

Every search you **run** (drawer Search, saved-search Load, Combine, or Filter to Value) is automatically remembered — no naming, no extra click — so you can go back and re-run something you didn't think to save at the time.

- **Where:** the drawer's **Recent searches** panel, below Saved searches.
- **What's shown:** a plain-English summary of the query, the result count, and how long ago it ran.
- **Load:** re-runs the search immediately (single-criteria entries seed the builder too, so you can tweak before re-running; combined entries run directly).
- **Promote to saved:** every entry has a bookmark icon — give it a name and it moves into **Saved searches**. Single-criteria entries become a saved search; combined entries become a saved combination.
- **Delete / Clear:** remove one entry, or clear the whole list (with a confirm click).
- **Consecutive duplicates collapse.** Re-running the exact same query twice in a row updates the existing entry's time/count instead of adding a second row. History is capped at the **50** most recent entries.

**How this differs from the other two search-history mechanisms:**

| | **Recent searches** | **Saved searches** | **Audit Trail** |
|---|---|---|---|
| Purpose | "what did I just run" | "queries I use again and again" | compliance record of *that* a search happened |
| Recorded | automatically, every run | manually, when you click Save | automatically, every run |
| Re-runnable | yes, one click | yes, one click | no — it's a report, not a query |
| Named | no | yes | no |
| Capacity | newest 50 | unlimited | unlimited (report-capped for display) |

## Performance

Search reads your live data each time, so there is nothing to rebuild after a change. It takes well under a second on a 500,000-record project.
