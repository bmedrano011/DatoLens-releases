# Reports

## What it is

**Shareable records of your QC work**: proof of what was checked, what was found, what was done to the data and what changed. Every report can be saved as **PDF, HTML, JSON or CSV**.

Each report ends with a **SHA-256 hash** of its content, so anyone can confirm later that it hasn't been altered. Generating a report is itself recorded in the audit trail.

## Where it lives

**Reports** in the sidebar. It needs an open project. The page shows a card for each report; the **Profiling** card is marked coming soon.

You can also make a Validation Summary from the Validate page, with **Generate Report**.

## Generating a report

1. Click a report's card, set its options and format, and click **Generate**.
2. Choose where to save the file.
3. The report then builds in the background. The Reports page shows its progress with **Cancel**, and the sidebar shows **Generating…** wherever you are in the app.

Only one report generates at a time. Finished reports are listed under **Recent reports**, where you can open one again or remove it from the list.

## The five reports

| Report | Answers | Build it after |
|---|---|---|
| **Validation Summary** | Did this data pass QC? | Running checks on Validate |
| **Audit Trail** | Who did what to this data, and when? | Anything |
| **Gap / Duplicate** | Which control numbers are missing or repeated? | Running Bates Number Gaps, Bates Number Duplicates or MD5 Hash Deduplication |
| **Comparison** | What's been fixed since last time? | Two Validation Summaries, with changes between them |
| **Email Analysis** | Whose email is this, and who's outside the company? | Loading data with email fields |

## Validation Summary

**The proof-of-QC report** for a production: the verdict, the checks performed, issues by file and, optionally, every finding. Tick **Include record-level detail** to list each finding; leave it off for a short summary.

**The verdict:**

| Verdict | Means |
|---|---|
| **FAIL** | At least one error hasn't been acknowledged. |
| **INCOMPLETE** | A check's last run was cancelled, so its results are partial. |
| **PASS WITH WARNINGS** | No errors remain, but some warnings do. |
| **PASS** | No unacknowledged errors or warnings. |
| **NOT RUN** | No checks have been run on this project. |

A verdict higher in the table wins: a cancelled check with an open error is FAIL. **Info findings never change the verdict**, and neither do findings you've [acknowledged](validate.md#acknowledging-issues). The report explains the verdict in a legend under it.

**Checks Performed** lists every check that ran, with when it last ran and "cancelled, incomplete" for a cancelled one. The report also summarises what was loaded: the documents, the load files and how many records have native, text and image paths.

Each Validation Summary also quietly records the current issue counts, which is what the Comparison report measures against.

## Audit Trail

**A chain-of-custody record** of every action on the project: loads, validation runs, acknowledgements, tags, bulk operations, field changes, exports, searches, opened native files and generated reports.

- **Options:** an optional date range and action type. The report holds up to 5,000 entries.
- **Contents:** the project, when it was generated and the filters used; a count of each kind of action, with a chart; and every entry in time order, described in plain English.
- **Cancelled runs are marked.** A cancelled export reads "Export cancelled (DAT) after N records · no file written", and a cancelled File Path Verification or Image Load Check ends "· cancelled, incomplete".

## Gap / Duplicate

**Production QC focused on control numbers.** Choose which report:

- **Control-number gaps:** every gap Bates Number Gaps found, with the numbers either side and how many are missing. Values with no number are listed as notes.
- **Duplicates:** the sets of records that share a control number (from Bates Number Duplicates) or a hash (from MD5 Hash Deduplication).

These reports use your **existing** results; they don't run the checks. Run the checks on Validate first.

## Comparison

**What changed since your last Validation Summary**: which issues were resolved, which are new, and a headline such as "96% of issues resolved since 2026-07-01".

- Counts per severity and per check, before and after, each marked new, resolved, unchanged, increased or decreased.
- Acknowledged issues are left out, as in the Validation Summary.

**If it says "No prior validation report to compare against",** that's expected: the comparison needs an earlier Validation Summary to measure from. The workflow:

1. On Validate, run your checks.
2. Generate a **Validation Summary**. This records where you stand.
3. Fix the data and run the checks again.
4. Generate a **Comparison**. It measures from the most recent Validation Summary.

Generating a Comparison straight after a Validation Summary, with nothing changed, gives a valid report where everything is unchanged.

## Email Analysis

**Who's in an email collection**: which domains dominate, which addresses are internal and which external, and the top senders and recipients.

**Options:**

1. **Email fields to scan**: filled in with every field typed email. Add or remove fields as needed.
2. **From field** (optional): picked for you when one is named like From or Sender. It drives the top senders table.
3. **Recipient fields** (optional): picked for you when named like To, Cc, Bcc or Recipient. They drive the top recipients table.
4. **Internal domains**: for example `acme.com, acme-legal.com`. Everything else counts as external. Subdomains count too: `mail.acme.com` is internal when `acme.com` is listed.

Generate stays disabled until there's at least one email field and one internal domain. The domain list isn't saved, so enter it again each time you open the dialog.

**Contents:**

- **Domain frequency:** every domain found, ranked, each marked internal or external (the top 100, with a chart of the top 10).
- **Internal / external split**, with a chart.
- **Top senders** and **top recipients**.
- **Communication direction** (internal to external, and so on), when both a From field and a recipient field are set.
- **Malformed addresses**, counted separately.

A cell with several addresses counts each one, and `"Smith, John" <j@acme.com>` counts as `j@acme.com`.
