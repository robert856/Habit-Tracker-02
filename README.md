# Habit Tracker 02

A minimal, black-and-white habit tracker in a single HTML file. Open `index.html` in a browser; there's nothing to build or install.

## How it works

- **Check off today:** tap a habit. Its circle fills in and the name is crossed out.
- **This week:** the 7 small dots on each row are Monday to Sunday of the current week.
- **Reorder:** grab a habit or category name and drag it, including into another category. On touch screens, press and hold briefly first.
- **Rename:** hold a name and let go without moving it, or double-click it. Enter adds a new habit below; Delete removes it, with Undo.
- **Add:** the small **+** at the bottom adds a habit or a category.
- **Habit history:** tap a habit's dots to see its streak, % this month, a month calendar (tap a day to fix it) and a year grid.
- **Summary:** tap the date to see every habit's % for the week, month or year.

## Saving

When opened as a Claude artifact, data syncs to your account. Opened as a plain file, it is saved in the browser's localStorage (key `habit-tracker-v1`).

## Sync between devices (free)

The GitHub Pages version syncs through a free Firebase project (Google sign-in + Firestore). Until `FIREBASE_CONFIG` in `index.html` is filled in, it saves only in the browser. Use **Backup** at the bottom to download your habits as a file, and **Restore** to load one.
