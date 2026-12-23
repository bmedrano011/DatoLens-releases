# Calculated Fields

## What it is

A bulk operation that builds a new value from a **template**: literal text plus `{Field}` placeholders. It's the power form of the derived-field family — for the guided version (join N fields with a separator), see **Concatenate**.

Calculated Fields is **template interpolation with a fixed modifier set — not an expression language**. There is no arbitrary code execution, so it ships without a sandbox. If what you need genuinely can't be expressed as literal text plus placeholders, that's a Find & Replace run, a Conditional Update, or (for arbitrary logic) a future arbitrary-transform feature — not this operation.

## Syntax

- **Literal text** anywhere outside braces is passed through verbatim.
- **`{FieldName}`** interpolates that field's current value.
- **`{FieldName:modifier}`** interpolates the value after applying one modifier.
- **`{{` and `}}`** escape a literal brace.

Only **one modifier per placeholder** — chained modifiers (`{A:trim:upper}`) and nested braces (`{A:{B}}`) are rejected as syntax errors, not silently misparsed.

## Modifiers

| Modifier | Effect | Example |
|---|---|---|
| `upper` | Uppercase | `{Title:upper}` → `QUARTERLY REPORT` |
| `lower` | Lowercase | `{Title:lower}` → `quarterly report` |
| `trim` | Strip leading/trailing whitespace | `{Title:trim}` → `padded` (from `"  padded  "`) |
| `basename` | Last path segment (splits on both `/` and `\`) | `{FilePath:basename}` → `report.pdf` |
| `ext` | File extension, no dot, case preserved | `{FilePath:ext}` → `pdf` |

## Worked examples

```
{BegDoc}                              ->  ABC000123          (a plain copy)
{Custodian}_{BegDoc}                  ->  SMITH_ABC000123
Produced: {DateSent}                  ->  Produced: 01/15/2026
{Title:upper}                         ->  QUARTERLY REPORT
{FilePath:basename} ({FilePath:ext})  ->  report.pdf (pdf)
```

## Copying a field

A template of a **single placeholder and nothing else** is a straight copy, and it's the supported way to duplicate a field. This is the most common use of the operation, so it's worth stating plainly:

**Copy `Custodian` into a new field**

1. Operation: **Calculated field**
2. Template: `{Custodian}` — use the **Insert field** dropdown so the name matches an active field exactly
3. Output mode: **Create new field** (this operation's default), then name the new column
4. Pick a scope, **Preview**, **Apply**

**Copy `Custodian` over an existing `CustodianBackup`**

Same, but output mode **Update in place** with **Field** set to `CustodianBackup` — the field you are *writing to*. See "The source field vs. the template" below; for this operation the Field select is the write target, not what gets read.

You can transform while copying — `{Custodian:upper}`, `{NativePath:basename}`, or add literal text like `PROD-{BegDoc}`.

**Not Concatenate.** Joining "one field" is rejected (*"Concatenate requires at least two components to join"*) because a one-component join is a copy. **Not Set Value** either — that writes one literal value to every record and cannot read a field. Copying a field is this operation's job.

## The type of the new column

A **`new_field` run always creates a `text` column**, whatever the source field's type. Copying a `date` or `number` field therefore gives you a text copy, which has two consequences worth knowing before you run it:

- **Sorting.** The new column sorts as text, not chronologically or numerically. The original keeps its own type and sorts normally.
- **Field pickers.** Validators and forms that filter by type won't offer the copy where they'd offer the original — the file-path verification preset only lists `path` fields, for instance.

The type is a deliberate default: a template's output is arbitrary text and generally isn't the source's type any more (`{DateSent:upper}` is not a date). If you need a copy that keeps the original type, change the new field's type afterwards on the **Fields** page, which persists as a manual override and won't be overwritten by re-profiling.

## Null and empty-record handling

- A **null field renders as empty text** within a template that has other populated content — `Produced: {DateSent}` with `DateSent` null and another referenced field populated still produces `Produced: `.
- If **every** field the template references is null or blank, the whole result is **`null`**, not a string of just the literal text. This matters: an empty string reads as "populated" to the Empty Required validator and the `is empty` search operator, so a template run over an entirely empty record must not manufacture a false positive by writing literal boilerplate into a column that should have stayed empty. This is the same convention Concatenate uses for "every component empty."
- A modifier applied to a null value yields the empty string, never the text `"null"`.

## What's not supported

Arithmetic, conditionals, comparisons, nesting, chained modifiers, function calls, string indexing, regex. If you reach for one of these:

- **Text substitution** → use **Find & Replace**.
- **Only touch rows matching a condition** → use **Conditional Updates** ("Only records where…") on top of any operation, including this one.
- **Joining fields with an empty-value policy** (skip separators around blank components) → use **Concatenate** instead. A template has no way to know which literal text "belongs" to an omitted value, so it can't collapse separators the way Concatenate's guided join does.

## The source field vs. the template

The **Field** you pick for the operation is the write target for in-place mode — the template does not have to reference it. A calculated field can be built entirely from other fields, or from a mix that happens to include the source field by name.

## Errors

- A syntax error (unclosed brace, empty placeholder, unknown modifier, chained/nested modifiers, a lone `}`) is rejected with a specific message, both live in the form and by the engine.
- A field name that doesn't match any active field is rejected with a distinct **"Unknown field"** message — this also catches a soft-deleted field, which reads exactly like a typo.
- A template referencing zero fields is rejected — that's Set Value's job, not this operation's.

## Related

- **Extract File Extension** — the simplest calculated field: a dedicated one-purpose operation for `{Field:ext}`, with its own `includeDot`/`lowercase` toggles.
- **Concatenate** — the guided join; see the boundary note above.
