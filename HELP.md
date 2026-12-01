# Help & Troubleshooting

## Common Issues

### Forgotten Password
> [!CAUTION]
> Because Vault Ledger uses zero-knowledge encryption, your password **cannot** be recovered. If you lose it, your data is permanently lost.

### Data Persistence
Data is stored in your browser's IndexedDB. Clearing your browser data/cache will delete your vaults unless you have exported them. (Storage standard decided 2026-10-18: the family is migrating to SQLite + SQLCipher; this IndexedDB guidance applies until the migration lands — see the storage-standard note in the README.)

## Support
For technical issues, please refer to the [SUPPORT.md](./SUPPORT.md) file.

### Data Export Formats — ⚠️ exports are plaintext

You can export a vault's items as **JSON**, **CSV** or **plain text (.txt)** from the sidebar.
Exports contain your **decrypted** data in plaintext — that is what makes them portable, and it
means an export file is exactly as sensitive as the data itself. Store exports somewhere you
trust (for example an encrypted drive) and delete them when you no longer need them.

### Data Import Formats

Vault Ledger supports importing data in **JSON**, **CSV**, **plain text (.txt / .md)** and
**iCalendar (.ics)** formats from the sidebar's import menu. Plain-text imports create one note
per non-empty line; .ics imports create one task per calendar event. The Ledger tab also has its
own CSV import for expenses (see the CSV format below).

#### CSV Format
The first row must be a header. Supported columns:
- **type**: task, note, habit, or expense (defaults to note)
- **title**: The main heading of the item
- **content** or **description**: Detailed text
- **date** or **duedate**: ISO string or numeric timestamp
- **priority**: low, medium, high, critical
- **tags**: Semicolon-separated tags (e.g. "work;urgent")

**Example Tasks CSV:**
```csv
type,title,description,priority,tags
task,Buy Milk,Gallon of organic milk,high,personal;store
task,Code Review,Review UI PR,critical,work
```

#### JSON Format
Must be an array of objects.
```json
[
  {
    "type": "note",
    "payload": { "title": "My Note", "content": "Sample content" },
    "tags": ["sync"]
  }
]
```
