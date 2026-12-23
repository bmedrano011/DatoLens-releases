# Export

## What it is

**Writing a load file out of DatoLens**: a Concordance DAT, a CSV, or any custom delimited format, for a production handoff or a load into Relativity or another review platform.

Three properties make an export defensible:

- **What you preview is what gets written.** The preview is produced by the same code that writes the file, not an approximation of it.
- **Every export writes a manifest** next to the file: which records, which fields in which order, which format, and a SHA-256 of the file's bytes. A recipient can verify that hash with nothing but the file.
- **Nothing is written until you confirm**, and the confirm names the exact file.

## Where it lives

**Export** in the sidebar. It needs an open project.

Export uses what you set up on the **Records** page: an active advanced search and the grid's record selection both carry over, so you can find or select records there and then open Export.

The **Export…** button on the Records toolbar opens Export pre-set to the current selection, otherwise the current search, otherwise all records.

## Exporting, step by step

The page has five sections and a footer that's always visible at the bottom.

### 1. Records (scope)

| Choice | Exports |
|---|---|
| **All records** | Every record in the project. |
| **Current search** | The records matched by the advanced search currently filtering the Records grid, including a combined (AND/OR/NOT) search. |
| **Saved search** | The records matched by a saved search you pick by name. |
| **Records with tag** | The records carrying a tag you pick. |
| **Selected records** | The records ticked in the Records grid, including a "select all matching" selection. |
| **Not yet produced** | Every record that has never gone out in a production. Greyed out with "No productions yet" until the first production exists. |
| **Production** | Exactly the records of a production volume you pick, in the order they were originally produced unless **Sort by** is set. Greyed out with "No productions yet" until the first production exists. |

A choice that can't be used right now (no search active, nothing selected) is **greyed out with the reason**. DatoLens never quietly falls back to exporting everything.

The count under the choices is the number of records the export will write.

#### Sort order

By default records are written in **load order**, the order they were loaded. After an appended load, or after numbering a subset, that is often not control-number order. **Sort by** puts the file in the order of any field (normally the Bates/control number), with an Ascending/Descending toggle. When the project has exactly one field named like `BEGDOC` or `BEGBATES`, it is pre-selected; choose **Load order** to turn sorting off.

- **Sort by accepts any field**, including system fields (`id`, `source_file`, `load_date`). The field does not have to be one of the exported columns.
- **Numbers sort numerically** (1, 2, 10), **dates chronologically** across all nine recognised formats (so `2023-12-31` comes before `01/15/2024`), and **text case-insensitively**. `id` is numeric; `source_file` and `load_date` sort as text.
- On a **number** field, a value that isn't a number (including an empty one) sorts as `0`, exactly as in the Records grid.
- **Empty values come first when ascending** (and last when descending) on text and date fields. On number fields they sort as `0`, so negative numbers come before them.
- **Ties keep load order in both directions**, so two exports of the same data are byte-identical. This differs from the Records grid only for descending ties, which the grid shows in reverse load order.
- **Mixed-width control numbers sort as text.** `ABC9` comes after `ABC10`, so pad control numbers to a fixed width (`ABC0009`, `ABC0010`). Natural (alphanumeric) sort is not supported.

The manifest records the sort (`Sort` in the CSV, `sort` in the JSON), and so does the audit trail.

**Recording a Bates range.** For a production, the Bates range recorded in History and the manifest is simply the **Sort by** field's value on the first and last records written. It is not looked up from a Bates field on its own. To record the production's Bates range, set **Sort by** to your production-number field (for example `BEGBATES`). With **Load order**, or sorted by some other field, the range is blank or reflects that other field.

### 2. Format

| Format | Notes |
|---|---|
| **Concordance DAT** | The standard Concordance/Relativity layout. `þ` qualifies each value, the DC4 control character (ASCII 20, which Concordance displays as "¶") separates fields, and CRLF ends each record. A line break inside a value is written as `®`. A literal `þ`, DC4 or `®` in a value is replaced with a space, since DAT has no way to escape them; the export tells you when this happens. |
| **CSV** | Standard comma-separated with `"` quoting (RFC 4180). |
| **Custom delimited** | Choose the separator (`,` `;` `|` Tab, or any other single character), the qualifier (`"`, `'`, or none), the line ending (CRLF or LF), and whether to quote always or only when needed. An invalid combination is flagged right there, for example a separator that's the same as the qualifier. |

**Encoding** is UTF-8, UTF-16LE or **Windows-1252 (ANSI)**, the encoding many Concordance-era tools expect. ANSI has no byte order mark, and any character it cannot represent is written as `?` and reported. **Byte order mark (BOM):** on by default for CSV (so Excel reads accented characters correctly) and off for DAT and custom. Once you tick or untick it yourself, switching formats no longer changes it.

### 3. Fields

Which columns to export, and **in what order**. The order matters: many systems map a load file by column position.

- It starts with every field, in the order they were loaded.
- Use **↑ ↓** to move a row one step, or **Move to top / bottom** for long lists. Use **✕** to remove one.
- **Add fields…** opens a filterable checklist for adding several at once.
- **Add field** (below the list) adds one row at the end, with its picker already set to the next field not yet in the list; change that row's picker to choose a different one. It is disabled once every field is in the list.
- **Select all** adds whatever's missing without disturbing your order. **Select none** clears the list. **Reset to schema order** starts over.
- **System fields** (`id`, `source_file`, `load_date`) are off by default because they aren't production metadata. Tick one to add it to the end of the list.
- **Tags column.** Tick **Tags (semicolon-separated)** to add each record's tags as one column, headed `Tags`. It's off by default and reorders like any other row. Values are the tag names sorted alphabetically (ignoring case) and joined with `;` and no spaces, e.g. `Hot;Privileged;Responsive`, which loads into a Relativity multi-choice field that uses `;` as its delimiter. A record with no tags exports an empty value. **Include tags** (shown under the checkbox while the column is in the list) limits which tags appear; leave it empty for all tags. A `;` inside a tag name becomes a space, and the export reports how many values were changed that way under `Tags`.

#### Renaming headers

Each row in the list has an editable **header** box next to its field (the placeholder is the default header). Type there to give that column a different header in the file, for example `BEGBATES` for `BEGDOC`, so the load file matches the receiving party's specification.

- **Only the header row changes.** Values and column order are untouched, and the project's fields are never renamed.
- A renamed row shows a small **renamed** chip. **Clearing the text undoes that rename**, as does typing the default header back. The tags column's default header is `Tags`.
- Headers must be **unique, ignoring case**, across every exported column, renamed or not. A field called `Tags` exported together with the Tags column is refused until one of them is renamed.
- A header can't contain a line break, or the format's reserved characters. **DAT:** `þ`, DC4 (ASCII 20) and `®`. **Custom delimiters:** the separator and the qualifier. **CSV:** nothing beyond line breaks, since quoting handles commas and quotes. Changing the format can make an earlier header invalid; the row shows the problem and Export is disabled until it's fixed.
- **Reset headers** clears every rename at once. Removing a field from the list drops its rename.
- The preview shows the renamed headers.
- The manifest lists the output headers under `fields` and, when anything was renamed, maps each one to its source field: a `columns` list in the JSON and a **Source field** column in the CSV. A manifest for an export with no renames is unchanged.

### 4. Destination

**Choose…** opens the save dialog. If you pick an existing file, the dialog asks before overwriting it. Changing the format clears the destination, because the file extension belongs to the old format.

When the chosen file already exists, the confirm warns that it and its manifest will be replaced, showing the file's size and last-modified time (for example, "This replaces SMITH.dat (282 MB, modified Oct 9, 2026, 3:14 PM) and its manifest."). The warning doesn't block the export. If the file is the one a recorded production wrote, the warning also says so ("This is the recorded file for production VOL001; its History entry will no longer match the file."): the export still runs, but History keeps describing the old file's hash and Bates range. The check is repeated just before the export starts: if the file changed since the confirm appeared, the export doesn't start and the confirm shows the updated warning. A files list left beside the file by an earlier export that copied files is named too ("…and its manifest and files list").

When the export copies files, the confirm also checks for the copy folder. If a folder (or file) with that name already exists beside the chosen file, the confirm says so and **Confirm export** stays disabled, because the export only copies into a folder it creates itself. Remove the folder, or choose another folder name or destination.

### 5. Preview

**Preview** shows the first 50 records **exactly as they'll be written**, as literal text. Use it to check the delimiters, qualifiers and column order before committing.

- **Show line endings & tabs** marks the invisible characters: `␍␊` (Windows CRLF), `␊` (LF) and `→` (tab). A CRLF/LF mismatch is a common reason a load file won't ingest.
- The line above the preview shows the encoding and BOM, how many records are shown, and an **estimated** full file size.
- Any change to the settings clears the preview, so it never describes settings other than the current ones. Click **Preview** again to refresh it.

### Copying text files

Tick **Copy text files** in the **Files** section to copy each record's extracted-text file next to the load file, and point the load file at the copies. It is **off by default**: an export without it writes only the load file.

- **Which field it copies from.** **Path field** is the field that holds each record's text file path (for example `TEXTPATH`). It must be one of the exported fields, and only exported fields that look like paths are offered: a field of type path, or one whose name contains *path*, *text*, *native* or *file*. Ticking the box picks the first field with *text* in its name, otherwise the first candidate. If none of the exported fields qualifies, the checkbox is disabled and reads "Add a path field (e.g. TEXTPATH) to the export fields first."
- **How files are named.** **Name field** is usually the Bates begin number. Each copy is named by that field's value plus the original file's extension, so a record with `PROD000001` and a source of `C:\src\a1b2.txt` becomes `PROD000001.txt`. It starts as the sort field if you set one, otherwise the single field that starts with *BegDoc* or *BegBates*. If neither applies, you must choose one. Only records that have a path need a usable name: it must be a valid Windows file name, and no two may be the same ignoring case.
- **Folder layout.** Files go in a **Folder** (default `TEXT`) created next to the load file, for example `D:\out\SMITH.dat` and `D:\out\TEXT\PROD000001.txt`. **Files per subfolder** splits them into numbered subfolders (`TEXT001`, `TEXT002`, …) of that many files each, for example 1000. Leave it blank to keep every file in the one folder. It accepts a whole number from 1 to 100,000. The folder name has the same rules as a file name (no `< > : " / \ | ? *`, no trailing dot or space, no Windows reserved names such as `CON`, at most 200 characters).
- **What the load file says.** The path column of each record that has a file is rewritten to the copy's location, relative to the load file and in the standard DAT form, for example `.\TEXT\PROD000001.txt` (or `.\TEXT\TEXT001\PROD000001.txt` with subfolders). The Preview shows the rewritten paths.
- **The destination folder must not already exist.** If `TEXT` is already there next to the load file, the export refuses to start and changes nothing, so it can never mix new copies into an earlier set. Pick another folder name or another destination.
- **Records with no path.** A record whose path field is blank is exported with an empty path. That is not an error and it isn't a warning; the footer simply counts it.
- **Files that can't be found.** If a record has a path but the file is missing or can't be read, its path is exported empty and the problem is a **warning**. Every file is listed, with its outcome, in `<name>.files.csv` beside the load file (for example `SMITH.dat.files.csv`), including each copied file's SHA-256. If you later export to the same file without copying files, the old files list is deleted, since it would describe copies the new load file doesn't reference.
- **A copy failure stops the whole export.** If a file fails to copy *after* copying has started (a full disk, a permission change, a file that changed under it), the export is cancelled and **everything it wrote is removed**: the load file, the manifest and the folder of copies. Cancelling a running export does the same. Once the load file has been written and renamed into place, nothing is removed any more.
- **The coverage line.** Once the path field is chosen, the section reads, for example, *"4,990 of 5,000 records in scope have a value in TEXTPATH. The other 10 will be exported with an empty TEXTPATH (no file to copy)."* It updates a moment after you change the records, the exclusion or the path field. If it can't count, it reads "Couldn't count records with a path", and Export stays available (the export itself checks again).
- **Zero coverage blocks Export.** If none of the records in scope has a value in the path field, Export is disabled and the footer reads *"None of the records in scope have a value in TEXTPATH."*
- **Other blockers.** Export is also blocked, with the reason shown under the field and in the footer, when the path or name field is missing (including when you remove the path field from the export fields), the folder name isn't valid, or Files per subfolder isn't a whole number from 1 to 100,000.

### Running it

1. **Export** is enabled once everything is ready. If it's greyed out, the footer says why.
2. The first click asks you to confirm, naming the format, record count and file: *"Export 12,345 records as DAT to SMITH_PROD_001.dat?"* Click **Confirm export** to start, or **Not yet** to back out. Changing any setting cancels a pending confirm.
3. While it runs, the footer shows progress (records written, %, bytes), and **all settings are locked**. You can leave the page; the export keeps going, and the progress is still there when you come back. Your settings are kept too, whether or not an export is running, until you open a different project. You always confirm again after coming back, and an "Include anyway" choice for privileged records is asked again.
4. **Cancel** stops it after the current chunk. The partly written file is deleted, so a cancelled export never leaves a half-finished file behind.

### Privilege safeguard

Exporting privileged documents by mistake can waive privilege, so Export checks for them before it asks you to confirm.

- **Which tags count.** A tag counts as a privilege tag when a word in its name starts with **priv**: *Privileged*, *Priv*, *Attorney-Client Privileged*, *AC/Priv*, *Priv-WP*, *Privilege – AC*. Words starting **privat** or **privac** don't count (*Private*, *Privacy Officer*), and nor does a name that opens with **Not** or **Non** (*Not Privileged*, *Non-Priv*). When in doubt the rule leans towards flagging: a false alarm costs you one click.
- **Export stops and shows the count.** If any records in the export carry a privilege tag, the first click on **Export** shows a warning instead of the normal confirm, for example *"312 records in this export are tagged Privileged (298) or Priv – AC (14)."* **Confirm export** stays disabled until you choose one of two buttons:
  - **Exclude them** leaves every record carrying those tags out of the export. The confirm is cancelled, the record count drops to match and the preview clears. Click **Export** again to check and confirm the smaller set.
  - **Include anyway** keeps them in. The warning changes to *"Including 312 privilege-tagged records. This will be recorded in the audit trail and manifest."*, and **Confirm export** becomes available.
- **The exclusion stays visible.** While records are excluded, a chip under the record choices reads *"Excluding records tagged Privileged"*. It applies to whichever records option you pick. Click its **×** to remove the exclusion.
- **Any change after Include anyway asks again.** Changing any setting cancels the decision, and the next **Export** click shows the warning again. Your choice to include privileged records only ever applies to the exact export you made it for.
- **The decision is recorded.** The manifest (JSON and CSV) and the audit trail list the privilege tags found and which were excluded or included.
- **Export refuses an unconfirmed run.** If privileged records would be exported without your confirmation, the export doesn't run. This can happen if someone tags more records between your confirm and the start, and the footer then shows why. Your settings are kept. If Export can't check for privileged records at all, it shows an error and doesn't let you confirm.

### When it finishes

- **Done:** the footer shows the file's path, confirms the manifest was saved, and offers **Show in folder**.
- **Done, with files copied:** while it runs the progress line adds "· 2,400 files copied". When it finishes, a line reads *"Copied 4,980 text files · 10 records had no text file"*; parts that are zero are left out. Records with no text file don't make it a warning. If any file was **missing**, the line adds *"· 2 missing (see SMITH.dat.files.csv)"* and the result is a warning. If the export and its files are complete but the files list couldn't be written, that is a warning too.
- **Done, with a warning:** if any values contained characters the format can't hold (see DAT above), the warning names the affected fields and counts, and says what the characters became: a space, or, in an ANSI export, `?` for a character Windows-1252 has no equivalent for. One count covers both, per value. The file is valid, but it isn't identical to your data, which a reviewer needs to know. You'll also see a warning if the file was written but its manifest couldn't be.
- **Failed:** the error is shown, and your settings are untouched so you can fix the problem and retry.

## History and productions

Every export is recorded in the project, and the **History** panel on the Export page lists them, newest first.

- **This is a production.** Tick it in the Destination section to record the export as a production. A **Volume** field appears (for example `VOL001`). Leave it unticked for an ordinary export.
- **Volume names.** A volume name is 1 to 64 letters, digits, `.`, `_` or `-`; a space or any other character is refused with "Volume name must be 1–64 letters, digits, '.', '_' or '-'". Names are unique across the project, ignoring case: if `VOL001` already exists, Export is blocked with "Volume VOL001 already exists". The check runs a moment after you stop typing, and runs again after a production finishes, so the volume you just recorded counts as taken straight away, and Export reads "Checking volume name…" until it finishes. If the check itself fails you get an error message, but Export is not blocked, because the export refuses a duplicate volume on its own.
- **Records already produced.** With **This is a production** ticked, the confirm adds an informational note when some of the records are already in earlier productions, for example "4 of these records are already in production VOL001 (4), QA-T1 (4)." ("1 of these records is already in production VOL001 (1)." for one). It counts the records that will actually be written (after excluded tags), doesn't stop the export, and is simply left out if it can't be worked out.
- **When it finishes.** A production adds "Recorded as production VOL001" to the footer, followed by the Bates range ("Bates PROD000001 – PROD000500") when the export was sorted. If the export succeeded but could not be added to history, the footer says so in a warning; the file itself is fine.
- **What History shows.** Each row has the date (hover for the exact time), the volume if any, the number of records, the format, the Bates range, and the first 12 characters of the file's SHA-256 (hover for the full value). Up to 200 exports are listed; if there are more, a note reads "Showing 200 of <total>". Before your first export it reads "No exports yet."
- **Open folder** opens the folder the export was written to. If the folder has been moved or deleted you get the usual error message.
- **Load settings** puts that export's settings back into the page: format, encoding, byte-order mark, fields and their order, header renames, sort, Tags column and its tag filter, excluded tags, and a tag or saved-search scope. If the export copied text files, **Copy text files** comes back ticked with its path field, name field, folder and files per subfolder; an export that didn't copy leaves it unticked. A field that has since been renamed or removed is flagged, and Export stays blocked until you fix it. The destination folder must still not exist when you run it. It does **not** restore the destination: one you have already chosen is kept, unless the format changes, in which case you choose a new one. Nor does it restore the privilege acknowledgement (you will be asked again), the production checkbox and volume (so you can't reuse a volume by accident), or a selection. An export that used a selection or a search falls back to **All records**, and a note under Records says "This export used a selection, which can't be restored — showing All records." (or "…used a search…") until you change the scope. Load settings never changes the search on the Records page. If a field was deleted since the export, the field list flags it and Export stays blocked until you fix it.
- **Re-export same documents.** Production rows have a third action. It loads that export's settings (as **Load settings** does) and sets Records to **Production** with that volume chosen, so the new file holds exactly the same documents. They come out in their original order unless the loaded settings include a **Sort by**. A re-export is a copy, not a new volume: the production checkbox stays unticked. It also **asks for a new destination**: any destination you had chosen is cleared, so you can't silently overwrite the production's own file. If nothing has changed since, the new file's SHA-256 in History matches the original's; a different hash means something did change. The re-export applies the original's excluded tags too, so a document that has since been given one of those tags is left out, and the hash won't match.
- **Load settings and productions.** An export that used **Not yet produced** or **Production** comes back with that same choice (and the same volume).
- **Settings unavailable.** If an old row's saved settings can't be read, it is marked "Settings unavailable" and Load settings is disabled; Open folder still works.
- **History can't be deleted.** It is the project's record of what went out.
- **Re-exporting uses current values.** Loading a past export's settings and running it again exports the data as it is now, not as it was. Compare the SHA-256 in History: if it matches the earlier export, nothing changed.

## What to expect from a large export

Measured on a mid-range laptop (Ryzen 7, NVMe SSD) with a 30-field production:

| Records | Time (DAT / CSV) | File size (DAT / CSV) |
|---:|---:|---:|
| 100,000 | about 1 second | about 54MB / 45MB |
| 250,000 | about 3 seconds | about 134MB / 113MB |
| 500,000 | about 5 seconds | about 270MB / 225MB |

- **Time grows in step with the record count,** so 1 million records takes about 10 seconds. The time includes writing the manifest and hashing the file.
- **Memory stays the same however large the export.** It's written in a stream, never held in memory all at once, so a large export won't slow the rest of the app.
- **Exporting part of a project is quicker:** a 50,000-record selection or a search covering about 10% of a 500K project takes about a second.
- **Cancel takes effect almost immediately,** and removes the partly written file.

Wider records (long text fields), a slower disk, or a network destination will take longer. The preview's size estimate is a good guide to the file size.

## The manifest

Every successful export writes two files next to the output, named after it:

```
SMITH_PROD_001.dat
SMITH_PROD_001.dat.manifest.json
SMITH_PROD_001.dat.manifest.csv
```

The JSON is for systems; the CSV is for opening in Excel. Both record:
- the output file name and format, delimiters, encoding and BOM
- the record and field counts, and the exported fields in order
- a plain-English description of the scope, for example *"Tagged 'Privileged' (tag 3)"*
- any sanitized-value counts
- the file size, the DatoLens version, and the **SHA-256** of the file

To check that a file you received is the one that was exported, compute its SHA-256 (`certutil -hashfile FILE SHA256` on Windows, `sha256sum FILE` elsewhere) and compare it with the manifest.

The project's **Audit Trail** report also records every export, with its hash.
