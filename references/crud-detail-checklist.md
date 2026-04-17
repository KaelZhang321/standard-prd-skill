# CRUD Detail Checklist

Use this checklist whenever a page has list, form, detail, dialog, or table behavior.

## Query

- Does the page load by default?
- What triggers query?
- What filters exist?
- Which filters are exact match vs fuzzy match vs range vs enum?
- What is the default sort order?
- What does empty state look like?

## Create

- Where is the create entry?
- Which fields are required?
- Which defaults are applied?
- What is only temporary before save?
- What refreshes after save?

## Read / View

- Which fields are reflected back to the user?
- Does the detail view show all config or only summary?
- Are logs, history, or operation traces included?

## Update

- Which fields are editable?
- Which are readonly?
- Which are state-locked?
- What must be revalidated on save?

## Delete

- What exactly is deleted?
- Is delete soft or hard?
- Is there a confirmation prompt?
- Are related records cleaned up?
- What refreshes after delete?

## Shared

- visible fields
- hidden system fields
- prompt copy
- state permissions
- export/send behavior
- edge cases
