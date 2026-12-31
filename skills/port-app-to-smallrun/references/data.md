# Move the data

There is no database shell on SmallRun, and the app cannot open a database
connection to another host. So the data goes with one deploy, as files.

1. **Export** with the old platform's own tool, as JSON, CSV or a SQLite file.
   The user runs what needs their sign-in. Take the production data, not a
   development copy.
2. **Look at it** before you write the import: identifiers, times and their
   time zone, booleans, `null` against an empty text, numbers kept as text.
3. **Put it in a folder that no route sends to visitors**, for example
   `import/`. It holds people's data, so list it in `.gitignore`. The SmallRun
   CLI leaves out what `.gitignore` lists: add the line `!import/` to
   `.smallrunignore`, and take it out again in step 6.
4. **Import at startup**, in one transaction, and only while the target tables
   are empty. So a restart in the middle or a second deploy imports nothing
   twice. Keep the old identifiers. For PostgreSQL, set each sequence past the
   highest identifier after the import.
5. **Compare** the number of rows of each table with the export, and one record
   by hand. Log the numbers, never the rows.
6. **Remove** the folder and the import code, and deploy again.

Records written on the old platform after the export are missing. For the last
move the user stops writes there first, then exports again. The import runs only
into empty tables, so it needs an app with no data yet: do the trial run with a
local copy, not with the app that will stay.
