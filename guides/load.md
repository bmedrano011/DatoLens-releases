# Loading files

## What it is

**Reading a load file into a DatoLens project**: a Concordance/Relativity DAT, a CSV, or any other delimited file. Loading streams the file, so large productions don't need to fit in memory, and nothing leaves your computer.

## Where it lives

**Load Data** in the sidebar. It needs an open project.

## Loading, step by step

1. Click **Browse files** and choose the load file.
2. DatoLens reads the start of the file and suggests its format and encoding, with a confidence level. Check the **Field separator**, **Text qualifier**, **Newline character** and **Encoding**, and change any that are wrong. The preview updates as you change them.
3. Check the **preview** of the first rows.
4. Click **Load into project**. A progress bar shows the rows read, with **Cancel load**.

When the load finishes, the page shows the results of profiling your data (see [After a load](#after-a-load)).

## Adding more files

A project can hold more than one load file. After the first load, choose **Load additional file**: the new file's records are **added** to the ones already there.

- A **Schema comparison** shows which of the file's columns match existing fields, which are new (they're added as fields), and which existing fields the file doesn't have (those stay blank for its records).
- If a file with the same name was loaded before, you're warned that loading it again may create duplicate records.

**A load never replaces records that are already in the project.** Tags, bulk-operation history, validation results and recorded productions all point at those records, and replacing them would leave those pointing at the wrong documents. To start over with different data, create a new project.

## Cancelling or interrupting a load

**Cancel load keeps nothing.** The records read so far, and any fields the file added, are removed, and the page says "This load was cancelled. Nothing from it was kept." The same happens if you close the project, or open or create another one, while a load is running.

A load that fails part way is also removed completely, so a project never holds half a file.

## Supported formats

| Format | Notes |
|---|---|
| **Standard DAT** | The Concordance/Relativity layout described below. Detected automatically. |
| **CSV** | Comma-separated with `"` quoting. |
| **TSV** | Tab-separated. |
| **Pipe** | `|`-separated. |
| **Custom** | Any separator and qualifier you choose. |

## The standard DAT layout

`þval1þ<DC4>þval2þ` followed by CRLF:

- `þ` (character 254) wraps every value.
- **DC4** (ASCII 20, byte `0x14`) separates fields. Concordance and Relativity display this character as "¶ (020)", but the file holds the control byte, not a pilcrow.
- CRLF (or LF) ends a record.
- `®` (character 174) inside a value is read as a line break.

A literal `¶` is ordinary text.

## "Non-standard DAT layout"

Older DatoLens versions wrote a layout no other tool uses: values joined as `þþ`, with a literal `¶` ending each record. A file like that is **refused rather than guessed at**, because guessing would quietly misread your data. The Load page explains why under the file, and **Load into project stays disabled** until you choose another file, whatever delimiter settings you pick.

**What to do:** re-export the file from its source system as a standard DAT. If an old DatoLens build exported it, export it again from the project with the current version.

## Encodings

DatoLens reads a file in the encoding it was actually saved in. It checks, in order:

1. **A byte order mark**: UTF-8 (`EF BB BF`) or UTF-16LE (`FF FE`).
2. **Whether the start of the file is valid UTF-8.** The first 64KB is checked. A file with only plain ASCII there is assumed to be UTF-8.
3. **Otherwise, Windows-1252 ("ANSI").** This is how Concordance-era tools save a DAT, where the quote character `þ` is the single byte `0xFE`.

The **Encoding** control shows what was chosen, for example "Auto-detect (Windows-1252 (ANSI))", with a short note when it was a fallback.

**Choosing an encoding yourself.** Pick UTF-8, Windows-1252 (ANSI) or UTF-16LE under **Encoding**. Your choice always wins over detection, the preview refreshes immediately, and the audit trail records the encoding used, marked "(override)". Choose Auto-detect to go back.

**Characters that couldn't be read.** If a file looked like UTF-8 but later has bytes that aren't valid UTF-8 (for example one ANSI-saved row in a large file), the load still completes with one warning giving the count: "N characters could not be read as UTF-8. If names or accents look wrong, reload the file choosing Windows-1252 (ANSI) under Encoding." There's no warning when you chose UTF-8 yourself.

**UTF-16 without a byte order mark, and big-endian UTF-16, are refused.** They can't be told apart from binary data reliably. Re-save the file as UTF-8 or UTF-16LE, or choose UTF-16LE under Encoding if it's little-endian.

Export can also write an ANSI DAT; see [Export](export.md).

## Problems found while loading

A value that breaks the layout (for example text after a closing `þ`), a row with too many or too few fields, or characters that couldn't be decoded is reported as a warning, and the load carries on. When a load finishes with warnings, the page shows a warning box with the total and the first messages, with row numbers where known. The audit trail records the warning count.

After loading, the **Standard DAT QC** check on the Validate page looks for delimiter characters inside values and encoding problems.

## After a load

When a load finishes, DatoLens profiles every field and shows:

- **A data quality score** from 0 to 100 with a grade (A to F), built from completeness, consistency, personal information and encoding.
- **A production readiness checklist** of six pass/fail checks: consistent date formats, no personal information, no emoji or symbol characters, enough completeness, no whitespace problems, and reliable type detection.
- **Field warnings**, such as mixed date formats, many values with stray spaces, values that are all the same length (possible truncation), emoji problems, low completeness and possible personal information (SSNs, credit card numbers, phone numbers and email addresses).
- **A table of every field** with its detected type, how complete it is, and its most common values.

The **Dashboard** shows a summary of the same profile at any time; see [Dashboard](dashboard.md).
