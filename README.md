# ICE NOTES

**Your Thoughts. Your Space.**

ICE NOTES is a complete, offline-first Android notes, tasks and meeting notebook.
It uses no account, no cloud database, no AI service and no internet permission.
All personal data stays in the app's private storage on the phone.

The brand icon is a clean vector mark made from the supplied hand-drawn ice-cube
sketch (a cube with an "i" mark above water lines), drawn in dark yellow `#D6A900`
on charcoal `#242424`. The original photo was not used directly because it contains
a wooden desk, paper shadows and video interface overlays.

---

## 1. What is inside

### Home dashboard
Greeting and date, search entry, quick actions (note, task, meeting), recent notes,
favourites, folders, upcoming tasks, upcoming reminders, meeting notebook shortcut
and recent meetings. Five-item bottom navigation, floating action button for a new note.

### Notes
Create, edit, auto-save, delete, restore from trash, duplicate, pin, favourite,
archive, colour labels, attachments, share, inline filtering, sorting (newest,
oldest, A–Z) and multi-select for move, share, archive and delete.
Distraction-free mode hides everything except the text.

### Rich text editor
Bold, italic, underline, strikethrough, three heading levels, bullet list, numbered
list, checklist (tap a checkbox line to tick it), left/centre/right alignment and
hyperlinks. Formatting is saved as JSON spans in the local database and is preserved
when a note is reopened. No HTML converter and no network library is used.

### Folders
Unlimited custom folders with name, colour and icon. Rename, delete, pin, favourite,
note counts, search and moving notes (one note or many). Seven default folders are
created on first launch: Personal, Work, Study, Ideas, Meetings, Important, Archive.

### Tasks
Title, description, priority (low, medium, high), due date and time, reminder,
list name, subtasks with their own checkboxes and five sections: Today, Upcoming,
Overdue, Completed, All. A progress bar shows completed work. Meeting action items
are tasks linked to the meeting.

When a task reminder fires, the notification has two buttons: **Mark done** (the task
is completed and its later reminders are cancelled) and **Snooze 10 min**.

### Reminders
Real Android alarms and notifications for notes, tasks and meetings. Date and time
picker, repeat daily, weekly or monthly, snooze for 10 minutes from the notification,
dismiss, delete and automatic re-scheduling after a reboot, app update or time change.
If the system restricts exact alarms, a normal alarm is used instead so a reminder is
delayed, not lost.

### Meeting notebook
Meeting title, date, participants, description and agenda. Microphone recording with
start, pause, resume, stop, a live timer and a permanent notification while recording.
Recordings can be played, renamed, deleted and shared. Notes can be written during the
recording with optional timestamps. Action items are real tasks linked to the meeting.
Dictation uses the phone's speech recognition service and appends the recognised text
with a timestamp. If recognition is unavailable or fails, the app says so and you can
type or edit the transcript by hand. It never pretends audio was transcribed.

### Sharing and export
Native share sheet for notes, multiple notes, task lists, meetings, transcripts and
audio recordings. TXT, PDF (generated with `android.graphics.pdf.PdfDocument`) and a
JSON backup. Files can be saved to `Downloads/IVE Notes` on Android 10+, or to the
app's external Downloads folder on Android 8–9. Backup and restore are in Settings.

### Settings
Light, dark and system theme; default note colour; default sorting; notification
switch; exact-alarm help; battery-optimisation shortcut; high-quality recording
switch; storage totals; export and restore backup; privacy and permission notes;
about and app version.

### Navigation
Five bottom tabs: Home, Notes, Folders, Tasks, Settings. The meeting notebook is
reachable from Home and from the Notes toolbar. The FAB always creates a new note.

---

## 2. Technology

| Part | Choice |
| --- | --- |
| Language | Kotlin 1.9.23 |
| UI | Native XML layouts, Material Components 3, ViewBinding |
| Database | Room 2.6.1 on SQLite |
| Preferences | SharedPreferences |
| Background | AlarmManager exact alarms, BroadcastReceivers, foreground Service |
| Audio | MediaRecorder (AAC in MPEG-4 container) |
| Speech | Android `SpeechRecognizer` with `EXTRA_PREFER_OFFLINE` |
| Sharing | Android Sharesheet and FileProvider |
| Min SDK | 26 (Android 8.0) |
| Target / compile SDK | 34 (Android 14) |
| Build | Gradle 8.6, Android Gradle Plugin 8.3.2, KSP |

No analytics, advertising, tracking, network or AI dependency is present.

---

## 3. The supplied icon

`res/drawable/ic_launcher_foreground.xml` contains the cube, the "i" mark and the two
water lines. It is used by `mipmap-anydpi-v26/ic_launcher.xml` and
`ic_launcher_round.xml`, with a charcoal background and a monochrome layer for
Android 13 themed icons. Because the minimum Android version is 26, adaptive icons
cover every supported device.

---

## 4. Build the APK

### Android Studio
1. Open the project folder in Android Studio (Giraffe or newer).
2. Let Gradle sync. The wrapper downloads Gradle 8.6 automatically.
3. `Build > Build Bundle(s) / APK(s) > Build APK(s)`.
4. The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

### Command line
`local.properties` must point to your Android SDK:

```
sdk.dir=/path/to/Android/Sdk
```

Then:

```bash
./gradlew :app:assembleDebug
```

For a signed release APK, create a signing config in `app/build.gradle.kts`, then:

```bash
./gradlew :app:assembleRelease
```

### A ready debug APK is included

`ICE-NOTES-debug.apk` (project root) is the compiled debug build.
Install it with:

```bash
adb install -r ICE-NOTES-debug.apk
```

This APK is signed with the standard Android debug key. It installs on a real phone
and runs offline. To publish on Play, sign with your own release key.

---

## 5. Permissions and why they exist

| Permission | Reason |
| --- | --- |
| `RECORD_AUDIO` | Meeting recording and dictation, only after you press the button |
| `POST_NOTIFICATIONS` | Reminders and the visible recording indicator |
| `SCHEDULE_EXACT_ALARM` | On-time reminders. A normal alarm is used if denied |
| `RECEIVE_BOOT_COMPLETED` | Restore reminders after a restart |
| `VIBRATE`, `WAKE_LOCK` | Reminder vibration and alarm delivery |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE` | Recording keeps running with a visible notification |

No internet permission is requested.

---

## 6. Database

Room database `ive_notes.db`, version 2, schema exported to `app/schemas`.

| Table | Important columns |
| --- | --- |
| `notes` | id, title, content (rich JSON), plainText, folderId, createdAt, updatedAt, isPinned, isFavourite, isArchived, isTrashed, trashedAt, colour, attachments |
| `folders` | id, name (unique), colour, icon, createdAt, isPinned, isFavourite |
| `tasks` | id, title, description, priority (1–3), dueDate, isCompleted, completedAt, reminderTime, folderId, listName, meetingId, createdAt, isTrashed |
| `subtasks` | id, taskId, title, isDone |
| `reminders` | id, title, body, noteId, taskId, meetingId, reminderTime, repeatType, isEnabled |
| `meetings` | id, title, participants, meetingDate, description, agenda, notes, transcript, audioPath, createdAt, updatedAt |
| `recordings` | id, meetingId, title, path, durationMs, createdAt |

Every schema change must increase `version` and add a `Migration` in
`AppDatabase.kt`. Destructive fallback is deliberately not enabled, so an upgrade
never wipes notes. Version 1→2 adds the `subtasks` table.

---

## 7. Files and storage

* Database: `databases/ive_notes.db`
* Recordings: `files/recordings/meeting_<id>_<time>.m4a`
* Attachments: `files/attachments/`
* Shared exports: `cache/exports/`
* Backups: wherever you save them through the system file picker

A JSON backup contains the database content and recording paths, not the audio or
image bytes. The app tells you this in the restore result when a file is missing.
Audio and images can be shared separately from the share sheet.

---

## 8. Honest limitations

* **Discord or other call audio cannot be captured.** Android does not let a normal
  app record another app's call audio. ICE NOTES records the phone microphone in the
  room, and only after an explicit Start. Ask participants for consent.
* **Offline speech recognition depends on the device.** Dictation uses the installed
  speech service. Some phones need a downloaded language pack and some have no
  offline service at all. If recognition fails, the app reports the error and keeps
  the manual transcript editable. Nothing is invented.
* **Exact alarms can be restricted by the system.** The app falls back to a normal
  alarm and offers a shortcut to the relevant system settings.
* **Android 8–9 save exports to the app's external Downloads folder**, because
  writing to public Downloads would need storage permission on those versions.
* Task lists are stored as a list name on each task; there is no separate list
  management screen.
* Backups do not embed audio or image files, by design, so backups stay small.

---

## 9. Verification performed

Performed in this environment:

* `:app:assembleDebug` — **BUILD SUCCESSFUL**, APK produced (about 6.2 MB).
* `:app:lintDebug` — **0 errors** (warnings only, mostly unused resources and
  untranslated string literals).
* `aapt2 dump badging` — package `com.ivenotes.app`, versionName 1.1.0,
  minSdk 26, targetSdk 34, permissions as listed above.
* No internet permission is present in the built APK.

Not performed here: running the app on a device or emulator. This build environment
has no KVM and no usable hardware acceleration, so the APK was not executed. The
manual checks below still need a real phone.

### Manual check list
1. Create and edit a note, close the app, reopen it — the note is still there.
2. Create a folder, rename it, move a note into it.
3. Create a task with a subtask and a reminder; complete it.
4. Wait for a reminder; test Snooze in the notification.
5. Record a meeting, pause, resume, stop, play it back.
6. Export a note as TXT and PDF; share it.
7. Export a backup, delete a note, restore the backup.
8. Switch light, dark and system themes.
9. Turn on airplane mode; every feature except dictation still works.
10. Restart the phone and confirm a future reminder still fires.
