# Fields

## What it is

**The list of your project's fields**, with their types and how complete they are. Here you add fields, rename them, correct their types and remove them.

## Where it lives

**Fields** in the sidebar. It needs an open project. Before anything is loaded, it says "No fields yet" with a link to Load.

The table can be sorted and searched, and shows each field's type, how complete it is and how many values are blank.

## Field types

Every field has one of five types. DatoLens detects them when you load, and you can change them.

| Type | Used for |
|---|---|
| **Text** | Anything else. |
| **Number** | Sorting and comparing as numbers, so 2 comes before 10. |
| **Date** | Sorting and comparing by date, and the Date Consistency check. |
| **Email** | The Email Analysis report. |
| **Path** | File paths: the File Path Verification check, **Open native file** on Records, and copying files on export. |

**To change a type,** click the type chip on a field's row and pick another, or edit the field.

**Your choice is kept.** Once you set a type yourself, loading more data or profiling again never changes it back.

## Adding a field

Click **New field**, give it a name, a type and an optional description. The new field is empty on every record; fill it with a [bulk operation](bulk-operations.md).

Bulk operations can also create fields for you, for example when you split a field or write results to a new field.

## Renaming a field

Edit the field and change its name. The rename applies everywhere straight away.

**Names must be unique, including against deleted fields.** A deleted loaded field still exists underneath, so its name can't be reused; restore it or choose another name. The dialog warns you as you type.

## Deleting and restoring

What deleting does depends on where the field came from:

| Field | Delete |
|---|---|
| **From a load file** | Hides it. Its values are kept, and you can restore it. |
| **Created in DatoLens** | Removes it and all its values from every record. This can't be undone. |

The dialog says which applies before you confirm. To see hidden fields, turn on **Show deleted**: they're shown greyed out with a **Restore** button.

Adding, editing, deleting and restoring fields are all recorded in the audit trail.
