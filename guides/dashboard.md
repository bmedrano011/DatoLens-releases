# Dashboard

## What it is

**Your data's quality at a glance**, from the profile DatoLens makes of every field when you load a file. It reads that profile only and changes nothing.

## Where it lives

**Dashboard** in the sidebar. Until data is loaded, it offers **Go to Load Data**.

The heading says how many records and fields the project has, and when the data was profiled.

## What it shows

**Six figures across the top:**

| Figure | Means |
|---|---|
| **Total Records** | Records in the project. |
| **Total Fields** | Fields in the project. |
| **Overall Completeness** | The average of every field's completeness. |
| **PII Fields** | Fields that look like they hold personal information: SSNs, credit card numbers, phone numbers or email addresses. |
| **Emoji Rows** | Records with emoji or symbol characters, which often point to an encoding problem. |
| **Duplicates** | Shows N/A in this beta. To find duplicates, run Bates Number Duplicates or MD5 Hash Deduplication on the Validate page. |

**Completeness Heatmap:** every field, coloured by how complete it is, so empty or nearly empty fields stand out. Hover over a field for its numbers.

**Anomaly Summary:** the warnings found while profiling, such as mixed date formats, stray spaces, values that are all the same length (possible truncation), emoji problems, low completeness and possible personal information.

The fuller results, with the data quality score, the production readiness checklist and a table of every field, are shown on the Load page when a load finishes; see [After a load](load.md#after-a-load).

To check the data rather than profile it, use [Validate](validate.md).
