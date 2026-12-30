# ICE NOTES

**Your Thoughts. Your Space.**

ICE NOTES is a complete, offline-first Android notes, tasks and meeting notebook.
It uses no ICE NOTES account and no cloud database. All personal data stays
in the app's private storage on the phone. Internet access is used by the
Browse Surfing web browser to load web pages, including inside notes and Studio rooms,
by optional speech pack downloads, and by AI Studio when you download a local AI model
or connect an approved online AI provider. AI Studio works offline with a local model.

## New in 7.0.0

* **API-key AI sign-in was removed.** ICE NOTES no longer asks for or stores API keys
  for ChatGPT, DeepSeek, Gemini, Claude, Groq, Mistral or OpenRouter. The old
  `ai_accounts` table (and every saved key in it) is dropped by database migration
  9 to 10. Old backup files that hold an `aiAccounts` list are ignored on restore, so
  API keys are never restored.
* **Offline AI engine.** AI Studio runs a local language model on the phone with
  MediaPipe LLM Inference (Google's on-device runtime, `tasks-genai` 0.10.35). After a
  model is downloaded, AI works with no internet.
* **Download local models with your permission.** Open AI Studio > More > Models, or
  Settings > AI Studio > AI models. Each model shows its download size, the free
  storage on the phone, and the RAM it needs. The app asks before it downloads. A
  progress dialog shows the size done, and Cancel removes the partial file. You can
  switch the active model, remove a downloaded model, and turn on **Low-memory mode**
  (smaller model context; the model reloads to free RAM).
* **Models in the catalog:** Qwen2.5 0.5B (about 547 MB), SmolLM 135M (about
  167 MB) and Qwen2.5 1.5B (about 1.6 GB), from Hugging Face `litert-community`
  (public files, no login). Model files are stored in `files/ai_models/` and are not
  part of backups.
* **AI Studio screen.** One screen with Offline / Online mode chips, tool chips, a
  note picker, custom instructions, chat history and a result card. Tools: **Chat,
  Summarize, Rewrite, Title, Tasks, List, Meeting** (meeting transcript summary) and
  **Ask note** (a question about the picked note). Only the picked note is used in a
  tool prompt. Locked notes cannot be picked. Results can be saved as a new note or
  copied.
* **Notes from Chat.** In Chat, ask the AI to make a note and it saves the note in ICE
  NOTES (same `<<<NOTE ... >>>` block as before). Long-press a reply to save it as a
  note or copy it.
* **Chat history** is kept in `ai_chats` / `ai_messages`. Tap History to open or
  delete one chat. Erase all history from AI Studio > More or Settings > AI Studio.
  Notes made by the AI stay in the notes list.
* **Online AI connection framework (honest status).** The code has an official
  account-authorization structure: OAuth 2.0 Authorization Code with PKCE
  (`OAuthPkce.kt`), Android Keystore token storage (`KeystoreVault.kt`), a provider
  manager with connection status (`OnlineAi.kt`) and a router (`AiRouter`). No online
  provider is available for ICE NOTES today:
  * **OpenAI · Sign in with ChatGPT** — not available. OpenAI has no public
    Authorization Code sign-in for third-party apps; it needs an approved partner
    OAuth client. ICE NOTES has none.
  * **Google · Gemini** — not available. Signing in with a Google account does not
    grant Gemini inference; Gemini needs a Google Cloud project with billing.
  * **Anthropic · Claude** — not available. Third-party apps cannot use Claude
    subscription sign-in for inference; it needs an approved Claude Platform OAuth
    client with billing.
  Online mode shows these statuses in plain words. It has no fake sign-in button, no
  API-key fallback, no cookie or session-token use, and it never imitates private web
  APIs. It never sends a note online without an approval dialog, and it never switches
  providers on its own.
* **Home shows AI Studio only when a model is ready.** The AI Studio button on Home
  and the AI Studio item in the More tools menu are hidden until a local model is
  downloaded. They hide again when all models are removed.
* **Privacy and security.** No API keys are stored. Any future online token is kept
  encrypted with an AES-256-GCM key in the Android Keystore; disconnect clears the
  tokens. No analytics are sent. Erase chat history deletes all AI chats and messages.
  Clear all local data also removes downloaded model files and vault entries.
* **Database v10 (non-destructive).** `MIGRATION_9_10` drops `ai_accounts` and keeps
  all notes, folders, tasks, IDs, books, Studio data, fonts, `ai_chats` and
  `ai_messages`.
* **Earlier fixes kept:** Free Write Clear then Save, local IDs, custom fonts,
  coloured file cards and the orange theme.

Not done in 7.0.0 (honest list):
* Nothing in 7.0.0 was run on a phone or emulator. It was checked by a debug build,
  Room schema export, APK inspection and code reading only. Model download, model
  loading, replies, note saving and settings screens were not tried on a device.
* Local replies come from small 135M-1.5B models. They can be wrong, slow on low-end
  phones, and they need free RAM (see the model list). Long prompts are cut to fit the
  model context (about 1,000 tokens; less in Low-memory mode).
* Online AI cannot be used yet because no provider has approved an official OAuth
  client for ICE NOTES. The OAuth/PKCE code is built but is not connected to any live
  provider.
* AI tools use one picked note at a time. AI cannot read the whole notes database,
  edit existing notes directly, make tasks or open other apps. Saved results are new
  notes.
* Streaming replies, image input, voice input and custom model files from the phone
  are not built. The reply appears when the model finishes.
* Model files are not included in backups.

## New in 5.0.0

* **Local IDs with passwords.** When you join the app for the first time, the
  Join screen asks for your name (optional) and a password (at least 4
  characters). ICE NOTES makes an ID code for you, for example `ICE-7K2QXA`.
  The database keeps only a salted PBKDF2 hash to check the password. An
  encrypted copy is kept so a backup can give the password back.
* **Multiple IDs in Settings.** Settings has a new IDs section. "My ID" shows
  your ID and lets you send it or copy it. "Manage IDs" lets you create more
  IDs, use another ID (it asks for that ID's password), send or copy any ID, and
  delete an ID. Deleting the last ID opens the Join screen again. Notes and
  files stay on the phone when an ID is deleted. Sending an ID uses the Android
  share sheet and sends only the ID code and name, never the password.
* **Use a backup when you join.** The Join screen has "Use a backup". Pick a
  backup file (encrypted backups ask for the backup password). ICE NOTES
  restores all data, the IDs and their passwords, and imported fonts, then shows
  the IDs with their passwords and opens the app.
* **Backup keeps IDs, passwords and fonts.** Export backup now writes a
  `profiles` list (ID, name, password) and a `fonts` list (each imported `.ttf`
  or `.otf` file as base64 text). Restore adds missing IDs, makes one ID active,
  and writes missing font files. A plain backup file has the ID passwords in
  readable text; use a password-protected backup to encrypt the whole file.
* **Free Write canvas like the Studio room.** The Free Write page is now an
  endless dotted board that matches the Room board, with two-finger pan and
  zoom. The Move tool drags images and file cards; tap a card to open it or
  remove it. New Image and File buttons copy the picked file into app storage
  and place it on the canvas. The pen row still has 10 pen and pencil brushes
  and the eraser, and there are 5 highlighter colours (yellow, green, blue, pink,
  orange) plus the 10 highlighter styles and the Opacity slider. Paper choices
  are Dotted board (default), Blank, Grid and Ruled. New drawings save a PNG
  preview plus a `.ice.json` state file (strokes, cards, paper and camera), so
  cards stay movable after you open the drawing again. Old PNG-only drawings
  still open and save as before.
* **Coloured file cards.** In Studio rooms and Free Write, file cards now have
  a colour per type: PDF red, Word/Docs blue, Excel/spreadsheet green,
  PowerPoint/slides orange, MP4/video purple, audio pink, image teal, text grey,
  ZIP amber. Each card has a coloured badge with the short type (PDF, DOC, XLS,
  PPT, MP4 and more), a kind label (for example "Word file"), a colour strip, a
  folded corner and a footer pill.
* **Fonts in Settings and in shared notes.** Settings > Note fonts can now add
  font files (`.ttf` or `.otf`) and remove them. Fonts are still picked for each
  note from the note menu, and PDF export uses the note font. Share protected
  note now carries an imported font inside the `.icenote` file, so the receiver
  gets the same font and can still change it from "Font for this note".
* **Database v8 (non-destructive).** `MIGRATION_7_8` adds the `user_profiles`
  table with a unique index on `userId`. Existing notes, folders, tasks, books,
  rooms, journals and settings are kept. Clear all local data keeps the IDs.

Not done in 5.0.0 (honest list):
* Nothing in 5.0.0 was run on a phone or emulator. It was checked by a debug
  build, Room schema export and code reading only.
* IDs are profiles for identity, backup and sharing; all IDs on one phone still
  share the same notes workspace. Separate private data for each ID is not built.
* A shared ID cannot be added automatically from a message; "Send ID" and
  "Copy ID" only share the ID text.
* Free Write file cards open with another app on the phone; there is no built-in
  viewer. Cards can be moved but not rotated. Free Write still has one page.
* Backup still keeps paths (not file content) for recordings, attachments,
  images, Studio files, drawings and Free Write card files. Only imported fonts
  and the database data are inside the backup file.
* Deleting a Free Write drawing in Studio does not delete its `.ice.json` sidecar
  file. The file is small and unused; it can stay in app storage.

## New in 4.0.0

* **Medium orange theme.** The blue accents are gone. Light mode uses white and
  very light grey backgrounds, dark charcoal text, white cards and medium orange
  `#E8722A` as the accent. Dark mode uses deep charcoal backgrounds, soft white text
  and orange `#FF8A3D`. Selection, chips, buttons, links and bottom navigation use
  orange. Default folder colours are warm orange tones.
* **Lock Note.** Open a note, tap the three-dot menu and choose Lock note. Enter a
  password twice (at least 4 characters). The title, body, labels and attachments
  list are then stored encrypted (AES-256-GCM, key from PBKDF2-HMAC-SHA256 with a
  random salt) in the local database. The note card shows a lock icon and the text
  "Locked note" with no preview. The note is not searched. Opening it asks for the
  password before any text is shown. "Remove lock" in the same menu turns it back
  into a normal note. A locked note is never saved before it is unlocked.
* **Share protected note.** The three-dot menu has Share protected note. Choose a
  share password (separate from the note password), confirm it, and ICE NOTES makes
  an encrypted `.icenote` file. The file holds no readable text and no password.
  Share it with WhatsApp or any app. When the receiver opens the file with ICE NOTES
  installed, ICE NOTES asks for the password and, after the correct password, adds
  the protected note and opens it. Send the password in a separate message. If ICE
  NOTES is not installed, the phone cannot open the file; the receiver must install
  ICE NOTES first.
* **Font for each note.** The three-dot menu now has "Font for this note" (12
  built-in fonts: Clean sans, Classic serif, Courier, Typewriter, Handwritten,
  Playful, Condensed, Light, Medium, Bold display, Calligraphy, Default) and
  "Font size" (Default, Small, Medium, Large, Extra large). Each note stores its own
  font and size, so changing one note does not change other notes. "Import font file"
  accepts your own `.ttf` or `.otf` file; it is copied into the app and works
  offline. Imported fonts can be removed in Settings > Custom note fonts. PDF export
  uses the note font when the font is a built-in Android font. The font is not
  embedded in shared text or protected files; a receiver uses the same font name if
  the phone has it.
* **Free Write upgraded.** Free Write now has 10 pen brushes (Standard pen, Fine
  pen, Ballpoint, Fountain pen, Pencil, Marker, Calligraphy, Brush pen, Technical
  pen, Soft brush) and 10 highlighters (Standard, Soft, Transparent, Wide, Fine,
  Pastel, Gradient, Underline, Brush, Custom), plus the eraser. There is an Opacity
  slider (8% to 100%) and a Paper button with Blank, Grid, Ruled and Dotted paper.
  The paper pattern is saved in the drawing PNG. Undo/redo still cover every stroke.
* **Password-protected backups.** Settings > Export backup now offers a plain
  backup or a password-protected backup. A protected backup is encrypted as a whole
  with AES-256-GCM; the password is not stored in the file. Restore detects an
  encrypted backup and asks for the password. Wrong passwords do not change data.
  Backups now also keep locked notes in encrypted form, note fonts and font sizes.
* **Database v7 (non-destructive).** `MIGRATION_6_7` adds `notes.isLocked`,
  `lockSalt`, `lockHash`, `fontFamily` and `fontSizeSp` with safe defaults. Existing
  notes, folders, tasks, books, meetings and settings are kept.

Not done in 4.0.0 (honest list):
* Multiple user profiles with a login screen (planned, not built). One installation
  still has one workspace.
* Built-in viewers for PDF, Office, spreadsheets, video and audio inside ICE NOTES.
  Files in Studio still open with another app on the phone, as before.
* AI-generated fonts. The app supports your own `.ttf` / `.otf` font files and 12
  built-in fonts, with no AI server.
* Free Write shapes, straight lines, arrows, text box, image insert, lasso, and
  multiple pages in one drawing. Drawings still save as one PNG page.
* Font asset packing inside shared files, Google Drive backup upload, drag-and-drop
  folder moves, book reading progress.
* Locked notes hide their text from lists, search and previews, and the body is
  encrypted on disk. The folder name, colour and dates of a locked note stay
  readable in the database.

The orange theme, Lock note, Share protected note, note fonts, custom font import,
Free Write brushes, paper patterns and encrypted backups were checked by build,
schema export and code reading only. They were not run on a phone.

---

## New in 3.0.0

* **Light, Dark and System theme.** The app now follows the Android system light/dark
  setting by default. Settings > Appearance mode has Light, Dark and System default.
  The theme changes at once on every screen. Light mode uses a white / very light
  grey background, dark charcoal text and a light sky blue accent. Dark mode uses a
  deep charcoal background, soft white text and the same light sky blue accent.
  Status bar and navigation bar icons switch to match.
* **Home screen redesigned.** The eight quick-action tiles are gone. Home now has:
  the Ice Notes wordmark with Settings and a More tools menu, a greeting with the
  date, one universal search bar, one prominent Create button, Pinned folders,
  Recently edited notes, Upcoming tasks and Recent meetings. The Create button opens
  a bottom sheet with New note, New task, New meeting, New folder and New journal
  entry. Books, Journal, Websites and Free write are in the More tools menu, so no
  feature was removed.
* **Bottom navigation**: Home, Notes, Studio, Tasks, Library (folders and
  subfolders). Settings is a full page opened from the top-right button on Home;
  Back returns to Home.
* **Task reminders restored.** The task editor (under More options) has a Reminder
  field with date and time picker and a clear button. The reminder is saved with the
  task and scheduled as a local notification. Completing or deleting a task removes
  its reminder. No new permission was added.
* **Cleaner cards.** Smaller corner radius and spacing on note, task and meeting
  cards for a simpler list look. The Library screen heading now says Library.

Still not done in 3.0.0: real book reading progress (no page-progress data is stored),
chapter reordering, drag-and-drop folder moves, a separate daily planning page.
The light and dark palettes, the Home redesign, the Create sheet, the Library tab
and task reminders were checked by build and code reading only, not on a real phone.

---

## New in 2.2.0

* **Studio navigation bug fixed.** The cause was a race in `MainActivity`:
  `openTab()` changed the bottom-nav selection, which called `showTab()` through the
  listener, and then called `showTab()` again before the first fragment transaction
  was committed. Two Studio fragments with the same tag were added; hiding one left
  the other on top of other tabs, so Studio or other screens could look blank or
  frozen. Now one function opens every tab, a silent guard stops the double call, and
  the fragment transaction is synchronous (`commitNowAllowingStateLoss`). Any stale
  duplicate fragments are removed when a tab is shown. The current tab survives
  rotation and app resume.
* **Midnight Aurora theme.** New colour palette across all screens: deep navy
  background `#071426`, surfaces `#0D1E35` and `#142A46`, electric blue `#269BFF` as
  the primary accent, cyan `#27D7E8` for links and secondary accents, coral `#FF6B83`
  for warnings, plus readable light text `#F4F8FF` and `#A9BBD2`. Status and
  navigation bars are dark with light icons.
* **Home.** Added a Settings button in the header. The 4 main quick actions stay on
  top (New note, New task, Meeting, Studio); Books, Journal, Websites and Free write
  moved to a compact "More tools" row. Recent meetings now show "Transcript ready"
  or "No transcript".
* **Studio and Books.** Search field that filters books, rooms, files and drawings
  together with clear no-match messages. Books have bigger covers, show the pinned
  state and last edited time, and book options now include Change cover and
  Pin/Unpin book (in Studio and in Books). Pinned books stay on top. Rooms get a
  distinct accent colour per room. Studio files have a Newest / Name A–Z sort switch.
* **Meetings.** New "Save as note" button turns the transcript into a normal editable
  note (primary action). The user picks the folder; the default is a new "Meeting
  Notes" folder. The note gets the meeting title, the transcript text, the audio file
  name and the label `meeting`. Saving again updates the same note instead of making
  a duplicate. A success dialog has an "Open note" button. An empty transcript shows
  a clear message and does not create a note. New "Find in transcript" searches and
  selects a word or phrase. The meeting title is now optional at creation (defaults
  to "Meeting" and can be renamed). The Meetings list has a search field and shows
  transcript status.
* **Tasks.** Quick add at the top: type "What's the task?" and press Add (or the
  keyboard Done key). A basic task is created at once, with an Undo message.
  Completing a normal task also shows Undo. In the full task editor, due date,
  priority, list, repeat, linked note and subtasks are folded under "More options";
  only a title is needed.
* **Database v6 (non-destructive).** `MIGRATION_5_6` adds `books.isPinned` (default 0)
  and `meetings.noteId` (nullable). Existing notes, tasks, books, meetings and other
  data are kept.

Still not done in 2.2.0: light theme colours (the Midnight Aurora palette is always
on, so the Appearance mode switch does not change the colours yet); reading progress
for books (no real page-progress data is stored, so none is shown); reordering
chapters; drag-and-drop folder moves; task reminders remain removed by earlier
request. Speech-pack download and all new screens were checked by build and code
reading only, not on a real phone.

---

## New in 2.1.0

* **Meeting notes — Change into text in many languages.** Tap Change into text on a
  recording and pick a language. English is built into the app and works with no
  internet. Other languages (Hindi, Gujarati, Telugu, English (India), Spanish,
  French, German, Italian, Portuguese, Dutch, Russian, Ukrainian, Polish, Czech,
  Turkish, Arabic, Persian, Chinese, Japanese, Korean, Vietnamese, Catalan, Kazakh,
  Uzbek, Kyrgyz, Georgian, Tajik, Esperanto) download once from the Vosk model list,
  stay in the app's private storage, and then work offline. The app asks before a
  download and shows progress and clear errors. Transcript blocks show the language.
* **Tasks — new Week and Month views.** The Tasks tab has List, Week and Month
  buttons. Week shows a Monday-to-Sunday strip with dots for busy days and a card
  for each day with its tasks and "+ Add task". Month shows a month grid with task
  counts and a day agenda. Tap a day to select it, tick a task to finish it, tap a
  task title to edit it. Task cards now have a priority colour stripe and a red
  outline for overdue tasks, a gold outline for tasks due today.
* **Books.** The cover now opens like a real hard cover around the left spine (3D
  turn), the chapters rise in one by one, and "Close book (show cover)" in the book
  menu turns the cover back. Chapters give a small press animation. Book cards in
  lists show a spine shadow, and tapping a book card turns its mini cover before it
  opens. The cover shows total word count.
* **Back now returns to Home.** In Studio, Notes, Tasks or Settings, the phone Back
  gesture or button returns to Home first; a second Back leaves the app. This also
  covers opening Studio from a Home quick action.
* **Simpler Home.** The Home screen now has one clean Quick actions grid (New note,
  New task, Meeting, Studio, Books, Journal, Websites, Free write) instead of many
  large cards and repeated sections. Then Upcoming tasks, Recent notes, Folders and
  Meetings. Each section has a See all link.
* **Simpler task cards** and a new view switch. No new permissions were added
  (internet was already used by Browse Surfing).

---

## Master upgrade in 2.0.0

New in 2.0.0 (database version 5, no data loss on upgrade):

* **Notes**: labels/tags with a label filter, grid or list view, word and character
  count, H3 headings, text colour and highlight, quote/code/table/divider blocks as
  text, undo/redo, find in note, note links with backlinks, related-by-label notes
  and a graph view. `[[Note title]]` text marks a link.
* **Folders**: subfolders with a parent picker (no circular moves), descriptions,
  expand/collapse tree, breadcrumb in a folder, and safe delete choices (keep notes,
  move notes to trash, or cancel).
* **Tasks**: repeating tasks (daily, weekly, monthly), link a task to a note, and a
  month calendar with tasks, reminders and notes created per day plus add-task-on-day.
* **Journal**: private daily journal entries with date, title, rich text and labels,
  with search. Available from Home.
* **Templates**: built-in templates (study, chapter, meeting, daily journal, weekly,
  project, reading, checklist, blank) plus your own saved templates. Use a template
  from the note menu, save a note as a template, and delete templates in Settings.
* **My Websites**: save websites with title, URL, description, category, labels and
  favourite; search, edit, delete and open in the phone browser. Available from Home.
* **Global search**: now also covers labels, files, websites and journal entries,
  with recent searches stored on the phone and a Clear button.
* **Privacy**: optional local PIN app lock (asked each time the app starts), reminder
  text hidden in notifications by default, and Clear all local data in Settings.
* **Backup and restore**: now also includes note labels, subfolders, task recurrence
  and note links, journal, templates, websites, books, Studio rooms/items, drawings
  and Studio file records.

Still not built (honest list): inline device images inside the note body (files are
attachments), real spreadsheet-style tables (tables and code blocks are formatted
text), document camera scanning/OCR, voice notes attached to notes, drag-and-drop
folder moves, accent colour/density/reduced-animation settings, and task reminders
(removed earlier by request; overdue tasks show in the Overdue tab). The app lock
asks for the PIN when the app starts, not every time it comes back from the background.

---

The launcher icon is your supplied image: the black serif capital "I" from the
PrintableParadise.com letter I silhouette (Bookman Old Style Bold). The exact glyph
outline was taken from that reference and is stored in `icon-source.svg`,
`res/drawable/ic_launcher_foreground.xml` and PNG launcher icons for every screen
density.

---

## 1. What is inside

### Home dashboard
Greeting and date, search entry, one clean Quick actions grid (New note, New task,
Meeting, Studio, Books, Journal, Websites, Free write), upcoming tasks, recent notes,
folders and recent meetings. Floating glass five-item bottom navigation
(Home, Notes, Studio, Tasks, Settings), floating action button for a new note.
Folders open from the folder button in the Notes header or from Home.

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
Title, description, priority (low, medium, high), due date and time, list name,
subtasks with their own checkboxes and five sections: Today, Upcoming, Overdue,
Completed, All. A progress bar shows completed work. Meeting action items are tasks
linked to the meeting. Tasks have no reminder feature: the reminder field was removed
from the to-do editor on request, and old task reminders are cleared on upgrade.
When a task becomes overdue, it leaves the main area (Today, Upcoming, All and the
Home list) and appears only in the Overdue tab. Complete it or move its due date to
bring it back.

### Studio
A tab for visual thinking. Studio has **rooms**: each room is an endless board (no
edges, pan with one finger on empty space, pinch to zoom, a dot grid shows motion).
Inside a room you can add:
* **Images** from the phone gallery, copied into app storage.
* **Files**: Word documents, PDFs, Excel, PowerPoint, text and any other file kind.
  The file is copied into app storage and shown as a card with its file type and
  name. Double-tap the card to open it with an app on the phone. Deleting the card
  also deletes the copied file from room storage.
* **Text cards** with a note about the image; double-tap a card to edit it.
* **Emoji** from a set of 32, such as smileys, stars, fire, rocket and ice.
* **Shapes**: arrow, 3D cube, circle, rectangle, triangle, star, diamond and heart.

Tap anything to select it. Drag the round handle above it to rotate it (snaps to 15°
steps near the snap points). Drag the corner handle to resize it. Things can be moved
anywhere on the endless board. Tap **Connect**, then tap two things to draw a link
line with an arrowhead between them; tap the same pair again to remove the link.
Deleting a thing also removes its links. Rooms can be created, renamed and deleted;
everything is stored in the local Room database. There is no limit on rooms, things
or links.

Studio also keeps **My books** (open any book from Studio, or start a new one) and
**Files**. Tap **+ Add file** and pick the file kind: Any file, PDF document, Word
document (.doc, .docx), Excel spreadsheet (.xls, .xlsx, .csv), PowerPoint slides,
Text file or Image. The phone's file picker opens in Downloads, and you can browse to
any folder. The chosen file is copied into the app's private storage and shown with a
type badge, its kind, size and date. Tap a file to open it with an app on your phone;
long-press to open, share or remove it from Studio. The original file in your
Downloads or other folder is not changed. If the phone reports a generic file type,
ICE NOTES finds the type from the file extension (.pdf, .docx, .xlsx and so on) so
the correct viewer app opens.

### Books
A full book writer. Create as many books as you like, each with its own title,
author and cover colour. Inside a book you write **chapters** and, inside every
chapter, **sub-chapters**. Each chapter and sub-chapter is a page where you can write
a story, a note or any text. Chapters are numbered (1, 2, 3…) and sub-chapters use
1.1, 1.2, 2.1 and so on. Ten built-in fonts are available for each book (Classic
Serif, Clean Sans, Light Sans, Condensed, Medium Sans, Bold Display, Typewriter,
Courier, Handwritten and Playful); pick one from the Font button or the book menu.

Book animations: the cover turns in 3D when you open a book, the chapter list flies
in one card after another, and chapter pages slide in and out with a page-turn
style transition. Books are listed on Home, in Studio under My books, and in the
Books screen. Everything is stored offline in the local database.

### Browse Surfing (only in notes and Studio rooms)
A real web browser and a note on one split screen. The top pane is a web browser
with an address bar: type a web address or search words and tap **Go**. The other
pane is your note. In landscape the two panes sit side by side; the **Top / bottom**
button switches between stacked and side-by-side split. Browse Surfing is not on
the Home screen; it opens only from a note or from a Studio room.

There are two ways to open it:
* **From a note:** open or create a note, then tap **Browse** in the format bar.
  The note is saved first. Selected text goes into that note. Tap **Add image to
  note** to keep an image from the page as an attachment of that note. Tap **Save
  to this note** to return to the note editor.
* **From a Studio room:** open a room and tap **Browse** in the bottom toolbar.
  Select text and tap **Add to room board** to put it on the board as a text card.
  Tap **Add image to board**, pick an image on the page, and it is saved onto the
  room board as an image card.

To keep text from a web page:
1. Open any web page in the browser pane.
2. Long-press the words you want and drag the handles to select them.
3. Tap **Add selected text**. The full selected text goes into the note pane. The
   app remembers the last selection, so tapping the button does not lose the words.
   You can also copy text and tap **Paste**, or type in the note.
4. Tap **Save to this note** (note) or **Add text to room board** (Studio room).

The browser is Android's system WebView (JavaScript and local storage on, zoom on,
http and https pages). It needs an internet connection, so ICE NOTES requests the
INTERNET permission for this feature only. Old links that use another app are handed
to the phone. Android Share and text selection **Share → Ice Notes** still work as
before.

### Free Write
A hand-writing and drawing canvas with eight pens and an eraser: Pen, Fineliner,
Pencil, Marker, Highlighter, Calligraphy, Neon and Crayon, plus nine ink colours and a
size slider. Strokes follow a finger or stylus. Undo and redo cover every stroke, and
Clear starts a fresh page. Done pages are saved as PNG files on the phone and listed
under My free writes in Studio, where they can be reopened, renamed or deleted.
Free Write works fully offline.

### Reminders
Real Android alarms and notifications for notes and meetings. Date and time picker,
snooze for 10 minutes from the notification, dismiss, delete and automatic
re-scheduling after a reboot, app update or time change. If the system restricts
exact alarms, a normal alarm is used instead so a reminder is delayed, not lost.
Task reminders were removed from the to-do list.

### Meeting notebook
Meeting title, date, participants, description and agenda. Microphone recording with
start, pause, resume, stop, a live timer and a permanent notification while recording.
Recordings can be played, renamed, deleted and shared. Notes can be written during the
recording with optional timestamps. Action items are real tasks linked to the meeting.
**Change into text:** every saved recording has a **Change into text** button. Tap it
and the app converts that recording into text fully on the phone, with no internet.
An English speech model is bundled inside the app; no download and no account are
needed. The text is added to the transcript and you can edit it by hand. If the
recording has no clear speech, the app says so and nothing is invented.

**Which voices are recorded:** recording uses the phone microphone. It keeps your
voice and the voices of other people in the room. Ask everyone for consent first.
Android does not allow apps to record phone call audio or the call audio of other
apps (for example WhatsApp, Meet or Discord). If a call is on speaker, the microphone
may pick up some of it, but this is not guaranteed.

Live dictation uses the phone's speech recognition service and appends the recognised
text with a timestamp. If recognition is unavailable or fails, the app says so and
you can type or edit the transcript by hand.

### Sharing and export
Native share sheet for notes, multiple notes, task lists, meetings, transcripts and
audio recordings. TXT, PDF (generated with `android.graphics.pdf.PdfDocument`) and a
JSON backup. Files can be saved to `Downloads/ICE Notes` on Android 10+, or to the
app's external Downloads folder on Android 8–9. Backup and restore are in Settings.

### Settings
Light, dark and system theme; default note colour; default notes view (grid/list);
default sorting; notification switch; "Show reminder text in notifications" (off by
default); exact-alarm help; battery-optimisation shortcut; high-quality recording
switch; storage totals; export and restore backup; note templates; clear all local
data; app lock PIN; linked notes and graph; privacy and permission notes; about and
app version. Every row changes real app behaviour.

### Navigation
Five bottom tabs: Home, Notes, Studio, Tasks, Settings. Folders open from the folder
button in the Notes header or from Home. The meeting notebook is reachable from Home
and from the Notes toolbar. The FAB always creates a new note.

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
| Recording to text | Vosk 0.3.47 offline engine + bundled English model (`assets/model-en`) |
| On-device AI | MediaPipe LLM Inference (`com.google.mediapipe:tasks-genai` 0.10.35), local `.task` models in `files/ai_models/` |
| Online AI framework | Official OAuth 2.0 Authorization Code + PKCE, tokens in Android Keystore (no provider approved yet) |
| Live dictation | Android `SpeechRecognizer` with `EXTRA_PREFER_OFFLINE` |
| Sharing | Android Sharesheet and FileProvider |
| Browse Surfing browser | Android system WebView (split-screen browser + note pane, also in notes and Studio rooms) |
| Min SDK | 26 (Android 8.0) |
| Target / compile SDK | 34 (Android 14) |
| Build | Gradle 8.6, Android Gradle Plugin 8.3.2, KSP |

No analytics, advertising, tracking or cloud service is present. Network use is:
the system WebView loading web pages in Browse Surfing; the download of an image
only when the user picks it from a page; optional speech pack downloads; model
downloads in AI Studio only after the user agrees; and (in future, if a provider is
approved) online AI requests. The offline speech engine, its English model and the
MediaPipe LLM runtime (arm64-v8a only) are packaged inside the APK, which raises the
APK size to about 87 MB. Local AI model files are not in the APK. The APK supports
arm64 phones only; 32-bit phones are not supported by this build.

---

## 3. The supplied icon

`res/drawable/ic_launcher_foreground.xml` contains the supplied image: the letter
"I" in Bookman Old Style Bold, black on a white page. The glyph outline was extracted
from the exact PrintableParadise.com letter I silhouette (the earlier drawing had
an off-centre stem and read like another letter; this one is symmetric and centred).
The same shape is kept in `icon-source.svg`, and `icon-preview.png` shows the icon.

In addition to the adaptive icon (`mipmap-anydpi-v26/ic_launcher.xml` and
`ic_launcher_round.xml`, with a monochrome layer for Android 13 themed icons), ready
PNG launcher icons are included for mdpi, hdpi, xhdpi, xxhdpi and xxxhdpi, so every
launcher shows the same letter "I".

![ICE NOTES icon](icon-preview.png)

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
and works offline except the Browse Surfing web browser. To publish on Play, sign
with your own release key.

---

## 5. Permissions and why they exist

| Permission | Reason |
| --- | --- |
| `INTERNET` | Browse Surfing web browser (loads web pages you open and images you pick), optional speech pack downloads, and optional AI Studio model downloads (only after you agree). Local AI needs no internet after download |
| `RECORD_AUDIO` | Meeting recording and dictation, only after you press the button |
| `POST_NOTIFICATIONS` | Reminders and the visible recording indicator |
| `SCHEDULE_EXACT_ALARM` | On-time reminders. A normal alarm is used if denied |
| `RECEIVE_BOOT_COMPLETED` | Restore reminders after a restart |
| `VIBRATE`, `WAKE_LOCK` | Reminder vibration and alarm delivery |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE` | Recording keeps running with a visible notification |

No location, camera, contacts or storage permission is requested. INTERNET is used
by the Browse Surfing browser pane (also inside notes and Studio rooms), by
optional speech pack downloads, and by AI Studio to download a local model when you
tap Download. Local AI runs with no internet. Notes, tasks, books, recordings and
AI Studio with an installed model work without internet.

---

## 6. Database

Room database `ive_notes.db`, version 10, schema exported to `app/schemas`.
Tables added in later versions: `user_profiles` (v8), `ai_chats` and `ai_messages`
(v9). Version 10 drops `ai_accounts` (the old API-key table). The AI tables are
listed below.

| Table | Important columns |
| --- | --- |
| `notes` | id, title, content (rich JSON), plainText, folderId, createdAt, updatedAt, isPinned, isFavourite, isArchived, isTrashed, trashedAt, colour, attachments |
| `folders` | id, name (unique), colour, icon, createdAt, isPinned, isFavourite |
| `tasks` | id, title, description, priority (1–3), dueDate, isCompleted, completedAt, reminderTime, folderId, listName, meetingId, createdAt, isTrashed |
| `subtasks` | id, taskId, title, isDone |
| `reminders` | id, title, body, noteId, taskId, meetingId, reminderTime, repeatType, isEnabled |
| `board_rooms` | id, name, createdAt, updatedAt |
| `board_items` | id, roomId, type (TEXT, IMAGE, FILE, EMOJI, SHAPE), x, y, rotation, scale, text, imagePath, shape, color, width, height |
| `board_links` | id, roomId, fromId, toId, color |
| `sketches` | id, title, path, createdAt, updatedAt |
| `books` | id, title, author, font, accent, createdAt, updatedAt |
| `book_chapters` | id, bookId, parentId (null for a chapter, set for a sub-chapter), title, content, position, createdAt, updatedAt |
| `studio_files` | id, name, path, mime, size, addedAt |
| `meetings` | id, title, participants, meetingDate, description, agenda, notes, transcript, audioPath, createdAt, updatedAt |
| `recordings` | id, meetingId, title, path, durationMs, createdAt |
| `user_profiles` | id, userId (unique), name, passwordHash, salt, passwordEnc, createdAt, isActive |
| `ai_chats` | id, title, provider, model, createdAt, updatedAt |
| `ai_messages` | id, chatId, role (user or assistant), content, createdAt, noteId (0 when none) |

Every schema change must increase `version` and add a `Migration` in
`AppDatabase.kt`. Destructive fallback is deliberately not enabled, so an upgrade
never wipes notes. Version 1→2 adds the `subtasks` table, 2→3 adds Studio boards and
sketches and removes task reminders, 3→4 adds books, book chapters and Studio
files, and 4→5 adds note tags, subfolders, task recurrence/note link, journal,
templates, bookmarks and note links with safe `ALTER TABLE ... DEFAULT` statements.
5→6 adds pinned books and meeting note links; 6→7 adds locked notes and note
fonts; 7→8 adds `user_profiles`; 8→9 adds `ai_accounts`, `ai_chats` and
`ai_messages` with indexes on `ai_chats.updatedAt` and `ai_messages.chatId`;
9→10 drops `ai_accounts` (old API keys removed) and keeps `ai_chats` and
`ai_messages`.
The 4→5 migration was tested on a copy of the old schema in SQLite: old rows keep
their data with safe defaults.

---

### Theme palette (1.7.0)
The theme uses the high-contrast card from your colour image: dark teal `#0B2026`,
sage `#9FB0AD`, steel blue `#7A9DB1` and muted purple `#9681AC`. Light theme uses
sage as the background with dark teal text (about 7.4:1 contrast). Dark theme uses
dark teal as the background with sage and near-white text. Steel blue and sage are
the accent colours. Text links use a darker steel teal (`accent_text`) in light
theme so small text stays readable.

## 7. Files and storage

* Database: `databases/ive_notes.db`
* Recordings: `files/recordings/meeting_<id>_<time>.m4a`
* Offline speech model: copied once from `assets/model-en` to `files/speech-model-en`
* Attachments: `files/attachments/`
* Studio files: `files/studio_files/`
* Studio board images: `files/board_images/`
* Studio room files: `files/board_files/`
* Free Write drawings: `files/sketches/` (PNG preview plus a `.ice.json` state file for new drawings)
* Free Write card files and images: `files/sketch_files/`
* Imported fonts: `files/fonts/`
* Local AI models: `files/ai_models/` (downloaded `.task` files; not in backups)
* Shared exports: `cache/exports/`
* Backups: wherever you save them through the system file picker

A JSON backup contains the database content and recording paths, not the audio or
image bytes. The app tells you this in the restore result when a file is missing.
Audio and images can be shared separately from the share sheet.

---

## 8. Honest limitations

* **This APK is arm64 only.** It installs on 64-bit ARM phones. 32-bit phones are
  not supported by this build (the native AI and speech libraries are kept arm64 only
  to stay under GitHub's 100 MB file limit).
* **AI Studio was not run on a phone in this build.** Model download, loading and
  replies use the MediaPipe runtime and were checked by build and code reading only.
* **Online AI is not available today.** OpenAI Sign in with ChatGPT, Google account
  access to Gemini and Claude subscription sign-in are not offered to third-party apps
  without approval. ICE NOTES shows an honest "Not available" status and has no fake
  sign-in button. No API keys, cookies or private web APIs are used.
* **Local AI models are small and need RAM.** The catalog offers 135M-1.5B models.
  Answers can be wrong or slow. Phones need about 0.5-2.5 GB free RAM depending on the
  model; Low-memory mode reduces the context size. A downloaded model takes 167 MB to
  1.6 GB of storage.
* **AI tools work on one picked note.** Locked notes cannot be sent to AI. AI cannot
  edit an existing note or make tasks; save a result as a new note instead.
* **Model files are not in backups.** After restoring on a new phone, download the
  model again. Chat history is in backups; old `aiAccounts` entries in old backups are
  ignored.
* **AI chat history is stored unencrypted** in the local database, like notes. Any
  future OAuth tokens are encrypted with the Android Keystore. Chat history can be
  erased at any time.

* **Phone call audio cannot be captured.** Android does not let a normal app record
  phone call audio or another app's call audio (for example WhatsApp, Meet or
  Discord). ICE NOTES records the phone microphone, which keeps your voice and other
  voices in the room when the phone is on speaker. It records only after an explicit
  Start. Ask participants for consent.
* **Recording to text: English is built in; other languages download once.**
  Change into text asks for a language. English needs no internet. Other languages
  need one download (about 31 MB to 158 MB, from the Vosk model list on
  alphacephei.com) before they work offline. Without a connection the download
  fails with a clear message and the transcript is not changed. Model accuracy
  differs by language and depends on clear speech, room noise and distance from the
  microphone. These downloads were not tested on a phone in this build.
* **Live dictation depends on the device.** Live dictation uses the installed speech
  service. Some phones need a downloaded language pack and some have no offline
  service at all. If recognition fails, the app reports the error and keeps the
  manual transcript editable. Nothing is invented.
* **Exact alarms can be restricted by the system.** The app falls back to a normal
  alarm and offers a shortcut to the relevant system settings.
* **Android 8–9 save exports to the app's external Downloads folder**, because
  writing to public Downloads would need storage permission on those versions.
* Task lists are stored as a list name on each task; there is no separate list
  management screen.
* **Browse Surfing needs internet for web pages.** The browser pane uses Android's
  system WebView. Pages load only when the phone has a connection and the phone's
  WebView is up to date. Notes, books, tasks, Studio and recordings still work fully
  offline. Selected text is read from the page's text selection; text inside images
  or canvas drawings on a page cannot be selected.
* **Image capture lists images on the page.** Tap Add image to note or Add image to
  board, pick an image from the list, and the app downloads it. Some sites block
  downloads or use unusual image formats; the app then says the image could not be
  downloaded. SVG images are not supported on the board.
* **Studio files need a viewer app on the phone.** ICE NOTES stores the file and hands
  it to another app to open. If the phone has no PDF, Word or Excel viewer, the app
  says that no app can open the file.
* **Studio files open with another app on your phone.** ICE NOTES stores and lists
  the file; PDF, Word and Excel files need a viewer app installed on the phone. If
  no app can open a file, the app says so.
* Backups do not embed audio, image or attachment files, by design, so backups stay
  small. File paths are kept and a missing file is reported as a warning on restore.
  Restored Studio board links are not recreated, and book sub-chapters are restored
  as top-level chapters.
* Tables, code blocks and quotes are stored as formatted text lines, not as live
  spreadsheet cells or syntax-highlighted code.
* The app lock is a local PIN asked when the app starts. It is an extra privacy
  layer, not a replacement for your phone lock screen.
* IDs are local profiles: all IDs on one phone share the same notes workspace. A
  plain backup file stores ID passwords in readable text, so use a
  password-protected backup to keep them private. Sending an ID shares only the ID
  code and name, never the password.
* Free Write file cards open with another app on the phone, and they can be moved
  but not rotated. Free Write still has one page.

---

## 9. Verification performed

Performed in this environment:

* `:app:assembleDebug` — **BUILD SUCCESSFUL**, APK produced (86,729,709 bytes,
  md5 `1c8f1974b80ff9ab52bca5290ba415f3`).
* `aapt2 dump badging` — package `com.ivenotes.app`, versionCode 18,
  versionName 7.0.0, minSdk 26, targetSdk 34, permissions as listed above.
* Room schema exported to `app/schemas/com.ivenotes.app.data.AppDatabase/10.json`;
  `ai_accounts` is gone and `ai_chats` / `ai_messages` match `MIGRATION_9_10`.
* `aapt2 dump permissions` — INTERNET is present for Browse Surfing and optional
  model downloads; no storage, location, camera or contacts permission is present.
* The APK contains the adaptive icon and PNG launcher icons for mdpi to xxxhdpi.
* The APK contains `lib/arm64-v8a/libllm_inference_engine_jni.so` (MediaPipe LLM
  Inference), the Vosk native library and the bundled English model under
  `assets/model-en`. arm64-v8a only is kept so the APK stays under GitHub's
  100 MB file limit.
* Model catalog URLs were checked from this machine: the three Hugging Face files
  (`Qwen2.5-0.5B-Instruct_multi-prefill-seq_q8_ekv1280.task`,
  `SmolLM-135M-Instruct_multi-prefill-seq_q8_ekv1280.task`,
  `Qwen2.5-1.5B-Instruct_multi-prefill-seq_q8_ekv1280.task`) answer HTTP 200
  without login, with the sizes shown in the app.

Not performed here: running the app on a device or emulator. This build environment
has no KVM and no usable hardware acceleration, so the APK was not executed. The
manual checks below still need a real phone.

### Manual check list
1. First launch: create an ID with a password; check Settings > My ID shows the ID.
2. Settings > Manage IDs: create a second ID, use it with its password, send an ID,
   delete one ID. Delete the last ID and check the Join screen returns.
3. Export a backup, clear app data or use the Join screen "Use a backup", restore
   it, and check the ID and its password come back.
4. Add a font in Settings > Note fonts, set it on one note, export a backup, restore
   and check the font is still listed.
5. Open Free Write: pinch to pan and zoom, draw with pens and the 5 highlighter
   colours, insert an image and a file, drag the cards with Move, tap a file card
   to open it, save and reopen the drawing.
6. Add a PDF, Word, Excel, PowerPoint and MP4 file to a Studio room and a Free
   Write page; check each card colour and badge, and open the file.
7. Share a protected note with an imported font to another ICE NOTES copy; open it
   with the share password, check the font, then change the font from the menu.
8. Check Home has no AI Studio button at first. Open Settings > AI Studio > AI
   models, tap a model and read the size, free storage and RAM text. Tap Download,
   watch the progress, then check the model is "in use" and the AI Studio button
   appears on Home.
9. Turn on airplane mode. Open AI Studio > Chat, send "Make a note about my plan for
   tomorrow"; check the reply appears, the Saved note button opens the new note and
   the note is in the notes list. Long-press a reply > Save as note.
10. Pick a note, run Summarize, Rewrite, Title, Tasks, List and Ask note; check a
    result appears and Save as note makes a new note. Check that a locked note is not
    in the note picker.
11. Open History, open an older chat, delete a chat; check AI-made notes stay. Use
    More > Erase chat history and check the history is empty.
12. Switch Offline/Online and tap Online providers: check all three show "Not
    available" with the reason and there is no sign-in button or API-key field.
    Turn on Low-memory mode, run a tool, then remove the downloaded model and check
    the AI Studio button hides from Home again.
13. Export a backup, restore it in a second copy and check the AI chats return while
    old API-key entries are not restored. Check Settings > Clear all local data
    removes `files/ai_models` (only on a test device).
13. Open Free Write with an existing drawing, add a file and write a stroke, tap
   Clear then Save, reopen the drawing from Studio and check the page is empty.
14. Create and edit a note, close the app, reopen it — the note is still there.
2. Create a folder, rename it, move a note into it.
3. Create a task with a subtitle; check that the task editor has no reminder field.
4. Open Studio, create a room; add an image, text, emoji, arrow and cube; drag,
   rotate and resize them; connect two things; close and reopen the room.
5. Open Free Write; try each brush, colour and size; undo, redo; save; reopen it
   from My free writes in Studio.
6. Add a note reminder; wait for it; test Snooze in the notification.
7. Record a meeting, pause, resume, stop, play it back.
8. On the saved recording tap Change into text; confirm text appears in the transcript
   while the phone is in airplane mode.
9. Export a note as TXT and PDF; share it.
10. Export a backup, delete a note, restore the backup.
11. Switch light, dark and system themes.
12. Turn on airplane mode; notes, tasks, Studio, Free Write, recordings and Change into
    text still work.
13. Restart the phone and confirm a future reminder still fires.
14. Create a book, open the cover, add a chapter and a sub-chapter, write text,
    change the font, close and reopen the book.
15. In Studio tap + Add file → PDF document, pick a PDF; repeat with Word and Excel
    (.docx, .xlsx, .csv). Check that each file appears and opens with a viewer app.
16. Check that Home has no Browse Surfing card. Open any browser link with Share →
    Ice Notes; the full shared text goes into a new note body, not only the title.
17. Add a task due yesterday; check that it is not in Today, Upcoming, All or Home,
    and that it is in Overdue.
18. Open a note (or create a new one), tap Browse in the format bar, select text on a
    page and tap Add selected text, then Save to this note. Reopen the note and check
    the text. Tap Browse again, tap Add image to note, pick an image, and check that it
    appears in the note's attachments.
19. Open a Studio room, tap Browse, select text and tap Add text to room board; check
    that a text card appears on the board. Tap Browse again, tap Add image to board,
    pick an image, press Back and check that an image card appears on the board.
20. In a Studio room tap File, pick a PDF, a Word .docx and one more file kind. Check
    that each file appears as a card with its type badge and name, double-tap each
    card to open it, drag it, and delete one card to confirm its copied file is gone.
21. Switch light, dark and system themes. Check the sage, dark teal, steel blue and
    purple palette, readable buttons, chips, links and bottom navigation in both.
22. Check that Home no longer has the Browse Surfing card, and that Browse opens
    only from a note format bar and from a Studio room toolbar.

### Manual checks for 2.0.0
23. Open Notes, create a note, add labels, colour and highlight text, use H3, Quote,
    Code, Table and Divider, undo and redo, use Find, then close and reopen the note.
    Check that formatting, labels and word count are correct.
24. Open a folder menu, create a subfolder inside a folder, check the tree arrow and
    breadcrumb, and delete a folder with the Keep notes choice.
25. Create a task that repeats every day with a due date today; tick it done and
    check that a new copy appears for tomorrow. Open the calendar from Tasks, tap a
    day and check its tasks, reminders and notes.
26. Open Journal from Home, write an entry with labels, close and reopen it.
27. Open My Websites from Home, save a site, favourite it, search it, then tap it.
28. Open a note menu, link it to another note, check Linked notes and backlinks and
    open Graph view; tap a node.
29. In a note menu choose Use a template and Save as template. Check Note templates
    in Settings lists both built-in and saved templates.
30. Search for a label, a website, a journal word and a Studio file name. Check that
    recent searches appear when the search field is empty and Clear removes them.
31. In Settings turn on App lock with a 4-digit PIN; close and reopen the app and
    check the PIN screen. Check Clear all local data only on a test device.
32. Export a backup, change some data, then restore the backup and check notes with
    labels, subfolders, tasks, journal, websites, books and Studio rooms.

### Manual checks for 2.1.0
33. From Home tap Studio. Press Back once: Home shows again. Press Back again: the
    app leaves. Do the same from Notes, Tasks and Settings.
34. In Tasks tap Week. Use ‹ and › for other weeks. Tap a day, tick a task, add a
    task on another day, and check it appears on that day.
35. In Tasks tap Month. Move to the next month, tap a day, tick a task and use
    "+ Add task on this day".
36. Create a meeting, record a short sentence, tap Change into text, choose English,
    and check the transcript. Then choose your language, accept the download on
    Wi-Fi, and check the transcript again. (Not tested on a phone here.)
37. Open Studio > Books > a book. Tap the cover and check the 3D cover turn. Use the
    book menu > Close book (show cover) and open it again. Tap a chapter.
38. Check Home: 8 quick action tiles work, sections are not repeated, and See all
    links open the right screen.

### Manual checks for 2.2.0
39. From Home tap Studio. Press Back to Home. Repeat 20 times. Then bottom nav
    Studio → Notes → Studio 20 times. Open Studio → a book/room/file → Back. Put the
    app in the background, rotate the phone, resume. Studio must open every time and
    never show a blank or doubled screen.
40. Check every screen with the Midnight Aurora theme: text is readable, buttons,
    chips, bottom navigation and task cards are clear. Open Studio search, type a
    word, check that non-matching items disappear and unmatching sections say "No
    matches".
41. On a book card long-press: Change cover and Pin book. Check the cover colour
    changes and the pinned book moves to the top. Tap the cover in a book and check
    the 3D turn; use the book menu to close the book and show the cover again.
42. In Studio > Files switch Newest / Name A–Z and check the order.
43. Record a meeting, change it into text or type a transcript, tap Save as note and
    pick a folder (or Meeting Notes). Tap Open note and check the note opens in the
    Notes editor. Go back and tap Save as note again: there must be no second note.
    With an empty transcript, check the clear message and that no note is made.
44. Tap Find in transcript and search a word; check it is selected. Share the
    transcript from the top share menu.
45. In Meetings list type in the search field and check the list and count filter.
46. In Tasks type a task title in "What's the task?" and tap Add. Check the task
    appears with no due date or priority. Tap Undo. Then open a task, check that More
    options hides due date, priority, list, repeat, linked note and subtasks.
47. Tick a normal task and tap Undo in the message. Check it reopens.
48. Upgrade install over 2.1.0: check that existing notes, tasks, books, meetings and
    settings are still there (database 5 → 6).

---

## 10. AI Studio security documentation

| Topic | What the app does |
| --- | --- |
| API keys | Removed in 7.0.0. No API-key screen, no key storage. `ai_accounts` is dropped by migration 9 to 10. Old `aiAccounts` backup entries are ignored on restore. |
| Online authorization | Official OAuth 2.0 Authorization Code with PKCE only (`OAuthPkce.kt`): random verifier, S256 challenge, state check, system browser for sign-in, token exchange over HTTPS. No provider is approved, so no sign-in button is shown. |
| Token storage | `KeystoreVault.kt` encrypts any future token with AES-256-GCM using a key generated in the Android Keystore (alias `ice_notes_ai_vault`). Tokens are stored as ciphertext only, never as plain text. |
| Disconnect | `OnlineProviders.disconnect` clears access token, refresh token and expiry from the vault. Clear all local data calls `KeystoreVault.clearAll`. |
| No unofficial access | No browser cookie or session-token extraction, no private web API imitation, no use of Claude.ai or ChatGPT subscription credentials. Unavailable providers stay off. |
| Notes privacy | Notes stay in the app database. Only the one note the user picks is put into a prompt. The whole database is never uploaded or sent. Locked notes are excluded from the picker. |
| Online approval | Before any online request that includes a note, the app shows a dialog naming the provider and the note. There is no silent switch to online or to a paid service. |
| No silent fallback | `AiRouter` returns a blocked reason when the chosen mode has no ready engine. Offline failure does not call online, and online failure does not change local notes. |
| Analytics | None. No note content is transmitted for analytics or crash reports. |
| Chat history | Stored locally like notes (`ai_chats`, `ai_messages`). Can be erased with AI Studio > More > Erase chat history or Settings. |
| Model files | Downloaded only after the user confirms the size dialog, from public Hugging Face URLs over HTTPS into app-private storage. The user can remove them. Low-memory mode can be turned on to reduce RAM use. |

---

## 11. AI testing report

Environment limits: no device or emulator is available in this build environment
(no `/dev/kvm`), so runtime behaviour was not executed. The table says exactly what
was checked and what still needs a phone check.

| # | Required test | Status in this build | Evidence / what still needs a phone |
| --- | --- | --- | --- |
| 1 | App launches without internet | Not run at runtime | Build passes; core app has no network call on launch. Phone check needed. |
| 2 | Local AI works after model installation | Not run at runtime | MediaPipe runtime + `.task` catalog integrated and compiled; model load/reply needs a phone check. |
| 3 | Notes remain accessible offline | Not run at runtime | Notes use local Room DB only; note storage is unchanged. Phone check needed. |
| 4 | OAuth cancellation is handled | Code-level only | `OAuthPkce.parseRedirect` handles `error` and `error_description`; no provider is live to trigger it. |
| 5 | Invalid authorization is handled | Code-level only | State mismatch and missing code throw a clear error; no live provider. |
| 6 | Expired tokens are handled | Code-level only | `OnlineProviders.status` returns EXPIRED when the stored expiry is past; no live provider. |
| 7 | Unauthorized providers cannot receive notes | Code-level + design | `AiRouter` returns Online only for a connected, approved provider; all providers have `signInAvailable = false` and no client id, so no online send path exists. |
| 8 | Disconnect removes stored credentials | Code-level only | `OnlineProviders.disconnect` and `KeystoreVault.clear` remove tokens; Clear all local data clears the vault. |
| 9 | Online failure does not damage local notes | Code-level + design | The online path is blocked before any note upload; notes are written only by the explicit Save as note / AI note actions. |
| 10 | No paid API is called accidentally | Code-level | No paid API endpoint, API key field or HTTP AI client is left in the app after removing the old API-key code. |

Build checks that passed: `:app:assembleDebug` BUILD SUCCESSFUL; schema v10
exported; APK badging shows versionName 7.0.0 / versionCode 18; both arm native
native library for MediaPipe LLM Inference is inside the APK; model catalog URLs answer
HTTP 200 from this machine.
