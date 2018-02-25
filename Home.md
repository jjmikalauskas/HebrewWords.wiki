Welcome to the HebrewWords wiki!


Future enhancements:

1) The app's main page will display the hebrew definitions and allow users to search by a search textbox and sort by some of the columns.  This page will also allow users to insert new definitions or edit existing definitions.

2) If user is an admin, their inserts and edits go into main db immediately.
If user is NOT an admin, inserts and edits go into the Pending table (see 3 below) to wait for admin approval.

3) The "Pending" table will hold all NEW or EDITED rows from non-admins.  It will have all the columns of the main definition table, PLUS a rowId, which will have a 0 indicating a NEW row to insert, or the ID of an existing row in the main DB that we will update.

4) Admins will also be allowed to see a Pending Requests page that will display all the new and edited definitions and be allowed to approve or decline each one.  Obviously, approval will insert or update the row in the main definition table and delete the pending row, declines would delete the pending row (or leave for history??).  Should we send an email to the user indicating approved or declined??
