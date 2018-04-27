To mark an update as `soft delete`:

The API:
1. Checks if the collection has status field.
2. Checks if the delta data has the status field. (_Meaning the status was changed_).
3. Looks for all status value with `soft_delete = true`.
4. Checks if the new status value (_from delta data_) is one of status values from Step 3.
5. Sets `action` to `SOFT_DELETE`.