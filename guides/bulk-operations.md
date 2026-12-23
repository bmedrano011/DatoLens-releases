# Bulk Field Operations

## What it is

**Mass edits to a field across many records at once** — fixing a misspelled custodian throughout a production, stripping a stale path prefix, blanking a field before handoff. The work you'd otherwise do by exporting to Excel, editing, and reloading.

Two properties make it safe to run against a whole dataset:

- **Every change is snapshotted**, so an entire run can be undone as one unit — not row by row.
- **Nothing is written until you confirm**, and you can see the exact before/after values first.

## Where it lives

**Records** page → **Bulk operations** button in the toolbar → opens a drawer on the right. No separate screen; the grid stays behind it and refreshes when a run finishes.

The neighbouring **History** button opens the undo list (see [Undoing a run](#undoing-a-run)).

## Running an operation

The drawer is four decisions, top to bottom.

### 1. Operation

| Operation | What it does |
|---|---|
| **Set value** | Writes one fixed value to every record in scope. Ticking *Clear the field instead* blanks it. |
| **Find & replace** | Replaces matching text within each record — see [Find & replace](#find--replace) below. |
| **Normalize dates** | Rewrites a mixed-format date field into one format, keeping any time. See [Normalizing dates](#normalizing-dates). |
| **Clean field** | Trims whitespace, strips non-printable characters, and normalizes internal spacing. |
| **Concatenate** | Joins the chosen field plus additional fields you pick and order, with a literal separator and a choice of skipping or keeping empty components. |
| **Split** | Splits a field on a literal separator into 2–10 parts, each written to its own new field (always *write to new field* — see [Output](#3-output)). Overflow content past the last part is kept in it by default rather than discarded. |
| **Extract file extension** | Pulls the extension off a path-typed field into its own field, with/without the leading dot and a lowercase option. |
| **Calculated field** | Builds a value from a `{Field}` / `{Field:modifier}` template — five modifiers (`upper`, `lower`, `trim`, `basename`, `ext`), no nesting or arithmetic. **A single-placeholder template (`{Custodian}`) copies a field**, which is how you duplicate a column. See `docs/records/calculated-fields.md`. |
| **Control number generation** | Assigns **one** sequential control number per record (`prefix + padded number + suffix`) in a chosen sort order across the scope. Defaults to *write to new field*; widens the pad width rather than truncating on overflow, and warns before Apply and again after when it does: a wider number won't pass a fixed-width Bates check in Validate. **Not a Bates range** — it writes a single field and does not derive `BEGBATES`/`ENDBATES` from page counts. |
| **Encoding fix** | Repairs common mojibake (Latin-1 read as UTF-8), smart quotes, and stray byte-order marks. |
| **Conditional updates** | Not a separate operation — an optional *"Only records where…"* condition narrows **any** operation above to records matching an additional search criteria, on top of whatever scope you picked in step 4. |

### 2. Field

The field to change. In *new field* output mode this is the **source** field — its type is used for the new column (unless the operation overrides it, e.g. Extract File Extension and Calculated Field always write text), and it is left untouched. Concatenate, Calculated Field, and Control Number Generation may read from — or be independent of — this field; their forms say so.

### 3. Output

- **Update in place** — overwrites the chosen field. Undoable; every changed value is snapshotted first.
- **Write to new field** — creates a new column and writes results there, leaving the source alone. The name is checked against your existing fields as you type. Split is a multi-target operation: it writes to more than one field. The engine rejects `update_in_place` for multi-target runs, so the drawer pins Split to `new_field` and disables the output-mode toggle.

The new column inherits the **source field's type**, except where the operation overrides it: **Extract File Extension** and **Calculated Field** always write `text`. So copying a `date` or `number` field via Calculated Field produces a text column, which sorts as text and won't appear in type-filtered pickers. Change the type afterwards on the **Fields** page if you need it preserved — that's recorded as a manual override and survives re-profiling.

### 4. Apply to

| Scope | Covers |
|---|---|
| **All records** | Every record in the project, ignoring any active filter. |
| **Current search** | Whatever an advanced search is currently filtering the grid to. Reads *"Current combined search"* if you've combined two saved searches. |
| **Records with tag** | Every record carrying one tag. |
| **Selected records (N)** | The rows you've ticked, including a cross-page *Select all*. |

A live **"N records in scope"** count appears under the choices. That number comes from the same resolver the run itself uses, so it is exactly how many records will be examined.

Unavailable choices are greyed with the reason. Note that the toolbar's **quick filter** is *not* a scope — only a structured **Advanced** search counts as "Current search". This is deliberate: silently treating a quick filter as "all records" would turn a write you believed was narrow into a whole-dataset one.

## Preview before you commit

**Preview** shows before/after for the first **100 records in scope**, computed without writing anything. Rows that wouldn't change are dimmed, and the header reads *"12 of 100 would change"*.

Two things to read carefully:

- It samples **the scope, not the changes**. "3 of 100 would change" means your pattern barely matches these 100 — a record further down may still change. It is not a count of total changes.
- In **new field** mode the columns are labelled **Source → New field value**, because the target column doesn't exist yet. Every non-empty row counts as a change there, since a new column has to be populated even where the pattern didn't match.

Preview never writes, never creates the new column, and never appears in the audit trail.

## Applying

**Apply** turns amber and asks you to **Confirm — update N**, naming the target field. Any edit to the form cancels a pending confirmation, so you can't set it up against one configuration and fire it against another.

While a run is in flight the form locks and a progress bar reports records scanned and updated. **Cancel** stops it at the next batch boundary — records already updated stay updated and remain undoable, and the result is reported as a partial run, not a success.

## Undoing a run

**Records** toolbar → **History**. Each entry shows the operation, the field(s) it wrote (a chip per field for multi-field operations like Split), record count, and when it ran. **Undo** restores every value that run changed — across every field it wrote — in one transaction.

Two rules worth knowing:

- **You undo in reverse order.** If a later operation also changed the same field, the earlier one's Undo is disabled with *"…also changed \<field\>. Undo that one first."* Undo the later one and the earlier becomes available. Without this, undoing out of order would restore an intermediate value you never chose — silently.
- **Undone operations leave the list.** History is a stack of work you can still reverse, not a log. The permanent record of every run lives in the audit trail and the **Audit Trail Report** on `/reports`.

An operation whose field has since been renamed or deleted shows as un-undoable with that reason, rather than failing when you click.

## Find & replace

**Plain text** mode matches exactly what you type — `a.c` matches only `a.c`, never `abc`, and `$5.00` matches literally. **Regex** mode treats the Find box as a regular expression, and `$1`, `$2`… in the replacement insert capture groups:

| Mode | Find | Replace with | `Smith, John` becomes |
|---|---|---|---|
| Plain text | `Smith` | `Jones` | `Jones, John` |
| Regex | `(\w+), (\w+)` | `$2 $1` | `John Smith` |

- **Every occurrence** in the field is replaced, not just the first.
- **Case sensitive** is on by default; unticking it applies to both modes identically.
- Leaving **Replace with** empty deletes each match.
- Empty fields are left alone.

One asymmetry that catches people out when rewriting paths: in **regex** mode the Find box is regex source, so a literal backslash is written `\\` — but the replacement is *not* regex, so a backslash there is written once. `^D:\\OLD\\` → `E:\NEW\` rewrites `D:\OLD\VOL001\a.pdf` to `E:\NEW\VOL001\a.pdf`.

An invalid pattern is flagged in the form immediately and blocks Preview and Apply. A pattern that is valid but dangerously slow (a "catastrophic backtracking" pattern such as `(a+)+$`) is caught when you Preview or Apply, before anything is written.

## Normalizing dates

Rewrites a mixed-format date field into **one** format — `YYYY-MM-DD` (ISO 8601) or `MM/DD/YYYY` (Relativity parity) — for a production handoff where the format itself is the deliverable.

**You don't need this to fix sorting.** Date columns already sort chronologically whatever mix of formats they hold; DatoLens normalises at query time, without touching your data. Reach for this when the *stored values* have to be consistent.

It recognises all nine date formats DatoLens knows: ISO 8601, `YYYY-MM-DD`, `MM/DD/YYYY`, `MM-DD-YYYY`, `DD.MM.YYYY`, `M/D/YY`, `Mon DD, YYYY`, `DD Mon YYYY`, and `YYYYMMDD`.

**Times are kept.** Only the date part is rewritten, so `2026-01-15T14:30:00` becomes `01/15/2026 14:30:00` — the timestamp survives. The separator between date and time follows the format you picked (`T` for ISO, a space for US), so the result stays a valid datetime that other systems recognise.

**Values it can't read are left exactly as they are**, and counted for you. That covers genuine junk (`TBD`, `unknown`) and dates that can't exist (`2026-02-31`, `2026-02-29` in a non-leap year). The result reports how many, so a run that quietly skipped a chunk of the column tells you rather than looking clean.

Two conventions worth knowing, since some formats are genuinely ambiguous:

- `M/D/YY` and `MM/DD/YYYY` are read **month-first** (US).
- `DD.MM.YYYY` is read **day-first**, per the convention for that format.
- Two-digit years pivot at 70: `69` → 2069, `70` → 1970.

## A record touched by a bulk run

Any record a bulk operation has written to (and hasn't since been undone) shows a purple **modified** dot alongside its status dots in the grid — a fourth indicator, distinct from validation severity. It clears when the run that produced it is undone.

## Not in this beta

- **Redo** — runs can be undone, not re-applied.
- **Row-exact undo ordering** — the reverse-order rule compares whole fields, so two operations on the same field with entirely separate record sets will block each other even though undoing either would have been safe.
- **Replace first occurrence only** — Find & replace always replaces all.
- **Inline single-cell editing** in the grid — bulk-scoped operations only.
- **Regex-based splitting** — Split's separator is always literal text, never a pattern.
- **Cross-scope duplicate detection** for Control Number Generation — a generated number can duplicate a value elsewhere in the column that a given run never touched; the Bates Duplicates validator catches that after the fact.
- **Arithmetic, conditionals, or nested placeholders** in Calculated Field templates — one modifier per `{Field}`, no expressions.
