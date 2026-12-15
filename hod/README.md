# KIOT Task Tracker for the HOD (installable app)

A single-user version of the v3 prototype for the HOD's day-to-day use. It installs on a phone as an app (PWA), works offline, and keeps all data on the phone. No AI assistant.

Live URL once GitHub Pages is on: `https://waltervetrivel.github.io/task_tracker_prototype/hod/`

## What's in it

- Tasks with priority, due date, categories, description, portfolio, status, reminders and follow-ups (child tasks).
- Sub-tasks: each has a short description, one person and its own status. The HOD updates sub-task status and adds milestones as people report progress, and can send a sub-task back with a note. A task is Awaiting review once every sub-task is done; the HOD marks it Completed.
- Home alerts (overdue, due today, waiting for review), search, sort, filter, group, list and details views, swipe to complete or delete, long-press to select several.
- Calendar month and day views.
- People: add by hand, or from the phone's contacts on Android Chrome. Profile with phone and email, WhatsApp and Gmail nudges.
- Trash (30 days), activity log per task, dark mode.
- More → Backup and settings: save a backup file, share it, restore from one, export a spreadsheet (CSV), allow notifications, install, erase.

## How data is stored

Everything is saved in the browser's `localStorage` on the phone, under the key `kiot-hod-tracker`, in the same JSON format as the backup file. Nothing is sent anywhere. Clearing the browser's site data (or uninstalling the app on iOS) deletes it, so the app reminds the HOD to back up when the last backup is more than 7 days old.

## Reminders

Reminders show under the bell. If notifications are allowed, a reminder also pops up as a phone notification while the app is open or was used recently. A PWA can't fire notifications on a schedule while it is fully closed without a push server, so that waits for the back-end.

## Backup format (for the future back-end)

A backup is one JSON file, `kiot-tasks-backup-YYYY-MM-DD-HHMM.json`:

```jsonc
{
  "format": "kiot-task-tracker",   // always this
  "schemaVersion": 1,              // bump on breaking changes; importers must reject newer versions
  "exportedAt": "2026-12-15T08:03:00.000Z",
  "timeZone": "Asia/Kolkata",
  "app": {"name": "KIOT Task Tracker (HOD)", "version": "1.0.0"},
  "ownerId": "me",                 // the person id of the phone's owner (the HOD)
  "people": [{"id", "name", "role": "hod|faculty", "designation", "department", "phone", "email", "photo": "data:image/jpeg;base64,...", "portfolios": [{"name", "level": "college|dept"}]}],
  "tasks": [{
    "id", "parentId",              // parentId set for follow-ups
    "title", "priority": "urgent|moderate|low",
    "status": "todo|progress|done", // stored status; for tasks with sub-tasks only "done" (completed by the owner) matters
    "currentStatus": "todo|progress|review|returned|done", // derived, read-only convenience
    "dueDate": "YYYY-MM-DD", "createdOn": "YYYY-MM-DD", "createdBy": "<person id>",
    "categories": ["..."], "description", "portfolio",
    "subtasks": [{"id", "personId", "description", "status": "todo|progress|done|returned", "sendBackNote", "milestones": [...]}],
    "milestones": [{"id", "date": "YYYY-MM-DD", "time": "HH:MM", "text", "by": "<person id>"}],
    "reminders": [{"id", "date": "YYYY-MM-DD", "time": "HH:MM", "isDefault": true}]
  }],
  "trash": [{"deletedOn": "YYYY-MM-DD", "deletedBy", "tasks": [/* the deleted task first, then its follow-ups, same shape as tasks */]}],
  "activity": [{"id", "date", "time", "kind", "taskId", "by", "personId", "subtask", "note", "status", "dueDate", "priority"}],
  "categories": ["Academics", "..."],
  "settings": {"theme": "system|light|dark", "listView", "sort", "groupBy", "calendarView"},
  "state": {"seenReminders": [], "readEvents": [], "lastBackupAt", "createdAt"}
}
```

Dates are local calendar dates (no time zone) and times are local 24-hour `HH:MM`. Ids are strings and only need to be unique within the file; when importing into a database, keep them as external ids or map them, and map `"me"` to the HOD's account.

## Deploying on GitHub Pages

1. Repository Settings → Pages → Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
2. Open the live URL above on the phone. Android Chrome: menu ⋮ → **Install app**. iPhone Safari: Share → **Add to Home Screen**, then always open it from the home-screen icon (on iOS the installed app has its own storage, separate from Safari).

## Updating the app

Edit `hod/index.html`, then bump `VERSION` in `hod/sw.js` (and `APP_VERSION` in `index.html`). Phones download the new version in the background and show "A new version is ready · Reload". Data is not touched by updates.

`hod/index.html` was generated from the v3 prototype (`/index.html`) and then maintained here; it doesn't need a build step.
