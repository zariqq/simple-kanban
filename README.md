# Kanban

A multi-project task board in one HTML file. No build step: open `kanban.html` in a browser.

| Feature | Caveats |
|---|---|
| Multiple projects with progress bars | No shared boards or collaboration |
| Columns: add, rename, reorder, delete (in Edit mode) | In Progress and Done can't be deleted; deleting a column deletes its tasks |
| Tasks with priority, due date, tags, checklist, notes | No due-date reminders |
| Drag and drop | May not work on touch devices; change the column in the task panel instead |
| Search and priority filter | Works within the open project only |
| English / Russian, light / dark | Project, task and custom column names aren't translated |
| Saves automatically | Stored in browser `localStorage` (or the artifact database when run as a Claude artifact); no export or backup |
