# Tagging

## What it is

**Labels you attach to records** — Privileged, Hot, Needs Review, Produced — so you can mark documents as you work through them and pull them back up later. A record can carry any number of tags, and tags are shared across the project rather than per-user.

Tags are stored in the `.dlens` file, so they survive closing and reopening the project.

## Where it lives

Everything is on the **Records** page:

- **Right-click a row** → **Add tag…** — tags that one record.
- **Tag selected (N)** in the toolbar — appears once you've ticked rows; tags all of them at once.
- **Tags** column in the grid — coloured chips showing what each record carries.
- **Tags** quick-filter in the toolbar — narrows the grid to records with the chosen tags.
- **Manage tags…** in the toolbar — rename, recolour, and delete tags.

## Applying and removing tags

Both entry points open the same picker, listing every tag with a checkbox:

- **Ticked** — every record in your selection has this tag.
- **Dash (indeterminate)** — some do, some don't.
- **Unticked** — none do.

Clicking a **ticked** tag removes it from everything in the selection. Clicking anything else applies it to everything in the selection. The picker re-reads membership after each change, so reopening always shows the current state.

The bottom row creates a new tag — type a name, pick a colour — and applies it to the current selection in one step.

## Seeing tags in the grid

The **Tags** column sits just after the validation status column and shows up to **three** coloured chips per record, with a **+N** chip for the rest (hover it for the remaining names). Records with no tags show a muted dash.

You can hide the column from the toolbar's column menu like any other.

## Filtering by tag

Two ways, for two different needs:

**Toolbar quick-filter** — pick one or more tags from the **Tags** control. Selecting more than one matches records with *any* of them. This replaces whatever filter is active on the grid, so it's the fast path when tags are the only thing you're filtering on. Clearing it restores the unfiltered grid.

**Advanced search** — open **Advanced** and choose **Tags** as the field. This gives you `has tag` / `does not have tag` as operators, and because it's a normal search condition you can **combine it with field conditions**: *"has tag Privileged AND Custodian contains Smith"*. Tag conditions also work in saved searches, recent searches, and combined searches.

Use the drawer when tags are one part of a larger query; use the toolbar control when they're the whole query.

## Managing the catalogue

**Manage tags…** lists every tag with its colour and how many records carry it.

- **Rename / recolour** — edit inline. Duplicate names are rejected (case-insensitively).
- **Delete** — asks to confirm, showing how many records will be untagged. Deleting a tag removes it from every record; the records themselves are untouched.

Changes appear immediately in the grid chips and the filter controls.

## What gets audited

**Tagging and untagging records are audited** — they change your data, so each shows in the audit trail as *"Tagged N records with 'X'"* or *"Untagged N records from 'X'"*, and appears in the **Audit Trail Report** on `/reports`.

**Editing the catalogue is not audited.** Creating, renaming, recolouring, or deleting a tag is treated as a preference, like a saved search — the same way DatoLens treats other organisational settings.

## Not in this beta

- **Tag hierarchies / nesting** — tags are a flat list.
- **Per-user tags** — DatoLens is single-user; there is no ownership or attribution on a tag.
- **Bulk tagging from a search without selecting** — select the matching records first (the toolbar's **Select all** covers the whole filtered set, across pages).
