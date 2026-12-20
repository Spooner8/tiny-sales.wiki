🇬🇧 English · [🇩🇪 Deutsch](Data-Backup-Updates-DE)

# Data, backup and updates

All of this is under **Einstellungen → Daten** (and **System** for updates).

## Backup and restore

![Settings: Daten](images/settings-data.png)

- **Backup erstellen** saves a copy of the database where you choose. Make backups regularly, and before big changes.
- **Backup wiederherstellen** replaces the content of the current database with the backup (it is not merged). Your previous data is saved first, and the app tells you where.

## Excel import and export

Articles, customers and option groups can be exported to an Excel file (`.xlsx`). The exported file is also the template: edit it in Excel or LibreOffice and import it again (`.xlsx` or `.ods`). This is the way to change many entries at once or to enter many articles.

- Before anything is written, the app shows all changes. A file with an error is not imported at all.
- Nothing is ever deleted by an import.
- Keep the layout of the exported file exactly: same sheet, same column headers in the same order, starting in A1. Only further option columns (**Option 4**, …) may be added at the end.
- Product subgroups are assigned by the IDs listed on a sheet of the article file.

### Entering many articles with variants

1. Enter the product subgroups in the app.
2. Enter the option groups with all their values (in the app or with their own Excel file) before importing articles.
3. Export the article file afresh, so the lists contain the new values.
4. Add one row per article. Leave **Art-Nr.** and **Variante von** empty and give all rows of a product the same **Name**. The row without options becomes the base article, each row with options a variant with its own generated number.
5. Import the file once.

Two different products in one file need different names, otherwise they become one.

## Database location

By default the database is in `%APPDATA%\ch.swen-loeffler.tinysales\`. Under **Einstellungen → Daten → Datenbank** you can choose another place, for example a NAS shared by several computers. If the database cannot be opened at startup, the app shows the reason and offers the fix (for example trying again once the NAS is reachable).

## Updates

The app checks for a new version at startup, and on demand under **Einstellungen → System**. It downloads, verifies and installs the update and restarts. Before the database is changed by an update, a copy is saved next to it (`tiny-sales-before-update-<time>.db`).

> With a database shared by several computers, update **all** computers at the same time. An app refuses a database that a newer version has already changed.

## Test mode

Under **Einstellungen → System** a test mode with a separate database lets you try things out without touching your real data.
