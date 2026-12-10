# TaskFire

A todo app with boards that can have child boards – each with its own todos and categories. When a todo is due
it **catches fire** and rises to the top board, where you see it. Everything lives in your own files, no server.

[Readme Deutsch](README.md) · [Download (Releases)](https://github.com/softindustries-de/TaskFire/releases/latest)

The app itself is in German.

![Main view with boards, todos and editor](images/main.png)

## How it works

- **Boards** in a tree, e.g. Privat › Haus › Garten. Every board has categories (Backlog, this week, waiting for …);
  the todos in it are sorted by importance.
- **Fire**: when a todo reaches its reminder or due date it burns (🔥) and rises to the top board – or to a board
  marked as extinguishing board. A board shows new fires with a blue number, todos that just arrived with 🚨.
- **Send back** (↩) puts the fire out and returns the todo to a category of its board; the quick choice moves the
  reminder (tomorrow, next week …).

## Todos

- Title, notes, **reminder** and **due date**, **importance** with 1–5 stars
- **Checkpoints** (sub tasks) to tick off
- **Links** to web pages, files and folders, attachments in the database folder; Outlook mails by drag & drop
- Short ids like `B-12` to find a todo again
- **Search** across all child boards with a "from X stars" filter, also in deleted todos – with restore

## Tags

Checkpoints starting with a character become coloured tags: e.g. `@call the installer` for people,
`$power supply 60 W` for shopping. The tag view (#) collects all open points per tag across all todos – handy as a
shopping or call list.

![Tag view](images/tags.png)

## Working together

- A database can be **shared**; every person enters their name on their devices.
- **Hand over**: a todo goes to another person and lands in their **inbox**. Status (open, accepted),
  **questions** and answers go through the todo; you keep a reference.
- **I'll take it** for todos on shared project boards.
- When a handed over todo is done, the person who handed it over is told.

## Sync without a server

Every device writes its own file into a sync folder – Syncthing, OneDrive, Dropbox or a network drive – and reads
the files of the others. Categories and links added differently on two devices are merged as well; only really
different changes of the same entry are shown side by side in the editor to choose from. Several databases
(e.g. work and private) in folders of their own are possible.

## Notifications

- A notification as soon as a todo catches fire – once, whichever device you see it on first
- Tray icon and the number of new todos on the taskbar icon; closing hides the app in the tray

## Phone

TaskFire also runs on Android: boards, todos and editor as pages of their own, swipe to switch, the back button
goes back one page.

<p>
  <img src="images/phone-1.png" alt="Todo list on the phone" width="260">
  <img src="images/phone-2.png" alt="Editor on the phone" width="260">
</p>

## Installation

- **Windows**: download `TaskFire_<version>_x64-setup.exe` from the
  [releases](https://github.com/softindustries-de/TaskFire/releases/latest) and run it. Updates come automatically
  (with a question, optionally also pre-releases).
- **Android**: APK on request.

Under **Einstellungen** (⚙) set the sync folder, your name, font size and how long deleted todos are kept.

**Coming from version 0.x**: version 2 is a new development (Tauri instead of Avalonia). Existing databases are
migrated once, optionally with a searchable archive of the deleted todos; the old version stays available in the
releases.

## Thanks to

- [Tauri](https://tauri.app/) and [React](https://react.dev/)
- Version 0.x: [AvaloniaUI](https://avaloniaui.net/), [ReactiveUI](https://www.reactiveui.net/),
  [LiteDB](https://www.litedb.org/), [Velopack](https://velopack.io/)
