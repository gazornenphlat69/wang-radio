Drop a fresh daily station ID batch here: waing-YYYY-MM-DD-01.mp3 and so on,
plus waing-YYYY-MM-DD.manifest.json written last, listing each file and its size.
The station checks this folder at startup and every few minutes; once a complete
batch is here it swaps it into DailyIDs, removes the previous day's IDs, and
clears this folder. Because this folder sits in the station folder, it works as
the drop point when that folder is shared between computers.
Audio and manifest files in this folder are not committed (see .gitignore).
