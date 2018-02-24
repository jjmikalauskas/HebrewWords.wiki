Welcome to the HebrewWords wiki!

Future enhancements:

If user is an admin, their inserts and edits go into main db immediately.
If user is NOT an admin, inserts and edits go into a pending table which contains the main table columns PLUS a rowID. A rowId of 0 would indicate an INSERT, any other rowId would update that rowId.

Admins can see all pending requests and either approve or decline each one. Obviously, approval will either insert or update the row, declines would delete the pending row or...?





