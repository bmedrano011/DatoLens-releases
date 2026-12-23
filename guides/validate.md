# Validate

## What it is

**Checks that catch the problems that get a production rejected**: missing or repeated Bates numbers, bad dates, blank required fields, missing files, broken load-file structure, and image load files that don't match the data. Nine built-in checks cover the common cases, and you can add your own rules.

A check only reads your data. It never changes a record. Each run is recorded in the audit trail.

## Where it lives

**Validate** in the sidebar. It needs an open project with data loaded; until then the page says "Load data before running validation presets."

## Running checks

The page lists the checks as cards under **Select presets to run**.

1. **Tick the checks you want** and fill in each one's fields (see the table below). A card can't run until its fields are chosen.
2. Click **Run validation (N presets)** to run the ticked checks.

Or click **Run Suite (N applicable)** to run every check whose fields are already set, whatever is ticked. Hover over it to see which checks it will run. Standard DAT QC and Relativity Load File Check need no fields, so they're always included.

While a check runs, the page shows its name and progress. **File Path Verification** and **Image Load Check** have a **Cancel** button, because they read files from disk and can take a while.

**Your choices are saved in the project.** The ticks and every check's fields are still there when you reopen it.

## The nine checks

| Check | You choose | What it flags |
|---|---|---|
| **Bates Number Gaps** | Begin and end fields | A break in the numbering between one record's end number and the next record's begin number, for example `DOC-0001` then `DOC-0003`. The message reads "Gap detected: … → … (N missing numbers)". |
| **Bates Number Duplicates** | The control number field | The same number on more than one record. |
| **Date Consistency** | A date field | Mixed formats and future dates (warnings), impossible dates such as 02/30 (errors), and dates before 1970 (info). |
| **Empty Required Fields** | One or more required fields | Records where a required field is blank or only spaces. |
| **MD5 Hash Deduplication** | The hash field (picked for you when one is named like MD5 or Hash) | Records sharing a hash, which are likely duplicate documents (warnings). |
| **File Path Verification** | A path field, and optionally a natives root | Paths that don't point to a real file (error), or point to a folder or a file that can't be read (warning). Blank paths are skipped. |
| **Standard DAT QC** | Nothing | Problems left over from the DAT: blank rows, rows with far fewer or more fields than the rest, delimiter characters inside values, and characters that were decoded wrongly. |
| **Relativity Load File Check** | Optional: required fields, Bates field and pattern, date and path fields, attachment ranges | The things that stop a Relativity import. See below. |
| **Image Load Check** | An Opticon (.opt) file, begin and end fields, and optionally an image root | Records whose images don't line up with their Bates range, and missing image files. See below. |

**Bates numbers are read from their last run of digits**, so a prefix and a suffix are both ignored: `ABC000123.pdf` is number 123. A value with no digits can't be placed in the sequence; the check says how many there were in one note.

### File paths and the natives root

**File Path Verification** needs a field whose type is **path**. If the card says "No path-typed fields in this project", open **Fields** and change the field's type to Path first.

Relative paths are looked up from the **natives root**. Leave it blank to resolve each record from the folder its load file came from, or click **Suggest** to fill it in from the first loaded record.

### Relativity Load File Check

Six checks in one, for productions going into Relativity:

- **Required fields** exist and are filled in.
- **Dates** are `MM/DD/YYYY` or ISO (`YYYY-MM-DD`). Leave the date fields blank to check every field typed date.
- **Bates numbers** match your pattern: one or more prefixes, a pad width (the exact number of digits) and an optional suffix. Leave the prefix blank for a loose check.
- **Paths** point to real files. Leave the path fields blank to check every field typed path.
- **Attachment ranges** (BegAttach / EndAttach): a range with only one end filled in, or one that runs backwards, is an error. Turn this on with **Check attachment ranges**.

### Image Load Check

Checks a production's **Opticon image load file** against your data, then checks that every image file exists. DatoLens only reads the `.opt` file and checks that each image file is there. It never opens, stamps or changes an image.

1. Click **Choose OPT file…** and pick the production's `.opt` file.
2. Choose the **Begin field** and **End field**. They're filled in from Bates Number Gaps if you set those.
3. **Image root** (optional): the folder the image paths in the OPT start from. Leave it blank if the paths are relative to the OPT file's own folder.

| What it flags | Severity |
|---|---|
| A line in the OPT that can't be read (the first 1,000 are listed, then a count) | Error |
| The same image key on more than one line | Error |
| No images start at a record's begin number | Warning |
| A record's begin number is in the middle of an image document | Error |
| A record's images end somewhere other than its end number, or run past one page when the end number is blank | Error |
| The page count on the OPT's first line for a document disagrees with its image lines | Warning |
| The Bates range covers a different number of pages than the OPT has for that record | Error |
| An image document in the OPT with no record starting at that number | Error |
| An image file that's missing (error), or a folder or unreadable file (warning) | Error or warning |

**If the first 200 image files are all missing, the check stops** with one error, because the images are almost certainly being looked for in the wrong folder. The message names the folder it used. With no image root, it suggests setting one; with an image root, it asks you to check that it's the folder the OPT paths start from.

If the OPT file can't be read at all, the check stops and **keeps your previous results**.

## Reading the results

After a run, the page shows **Validation Results**:

- **A chip for each check and field**, with its issue count and a coloured edge for its worst severity. Click a chip to show only those issues.
- **Severity tabs** (Error, Warning, Info), and **rule** and **field** filters. **Clear filters** shows everything again.
- **The table**: severity, record, field, rule and message. Click a record to open it in the Records grid. A finding about the whole dataset, rather than one record, shows **dataset** in the Record column.
- **Each card** shows its last run's issue count and time, with a **Re-run** button for that check alone.

The buttons above the results:

| Button | Does |
|---|---|
| **Generate Report** | Makes a Validation Summary report (see [Reports](reports.md)). |
| **Re-run all** | Runs every check that has results again. |
| **Configure** | Goes back to the check list, keeping the results. |
| **Clear results** | Removes all results. |

### Cancelling

**Cancel** stops the whole run, not just the current check. A warning, a banner above the results and a **Cancelled** chip on the card all say that check's results are incomplete. The checks after it don't run. Run it again to finish.

## Acknowledging issues

Some findings are expected: a known gap, or a duplicate you've already reviewed. **Acknowledge** them so they stop drowning out new issues.

- Click the status icon on a row and click **Acknowledge**, with an optional note saying why.
- Use **Unacknowledged / Acknowledged / All** above the table to choose what's shown. Acknowledged rows show struck through, with your note, under All.
- **An acknowledgement survives a re-run** as long as the finding is the same. If its message changes, for example a gap that now misses a different count, it shows as new again.
- Acknowledging is recorded in the audit trail. Acknowledged errors no longer fail the Validation Summary report.

## Custom rules

Under **Custom Rules**, click **New rule** to make your own check from a template:

| Template | Flags |
|---|---|
| **Email domain check** | Addresses outside your internal domain. |
| **Bates format** | Values that don't match a prefix, a number of digits and an optional suffix. |
| **Allowed values (pick list)** | Values that aren't on your list. |
| **Exact length** | Values that aren't exactly N characters long. |
| **Numeric threshold** | Numbers greater than, less than or equal to a value you choose. |
| **Advanced: custom pattern** | Values that match, or don't match, a regular expression. |

Give the rule a name, a field and a severity, then click **Test rule** to see how many records it flags in a sample before you save it. Switch a rule on or off with **Enabled**.

Custom rules run from their own **Run custom rules (N enabled)** button. **Run Suite** doesn't include them. Their findings appear in the same results table and can be acknowledged the same way.
