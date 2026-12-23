# DeScribe guide

Everything DeScribe does, in detail. For the short version, see the [README](../README.md).

## Start it

In Terminal, from this folder:

```bash
npm install
npm start
```

It shows the address to open in Safari on your iPhone (same Wi-Fi as your Mac).

## Practice mode (free)

DeScribe comes with no AI key. Until you add your own, everything works but photos turn into sample text.

## Switch on the real reading

1. Get a key at https://console.anthropic.com and add some credit (about 1-2 cents per photo).
2. Make a copy of `.env.example` named `.env`.
3. Paste your key after `ANTHROPIC_API_KEY=`.
4. Stop the app (Control-C) and run `npm start` again.

## Trying a different AI model

The app uses Claude Sonnet 5.5, which was the most accurate on the card test. To try another, change the
`AI_MODEL=` line in `.env` to `claude-haiku-5-5` (cheaper) or `claude-opus-5-5` (strongest), then restart the app.
The options are listed in `.env.example`.

Optional second opinion: set `AI_CHECK_MODEL=` to a stronger model and it re-reads any photo where `AI_MODEL`
marked a guess. It's off, because on the card test the cheap model was unsure on every photo, so it saved nothing.

## Saving into OneDrive

Set `SAVE_FOLDER=` in `.env` to a folder inside your OneDrive (for example
`~/Library/CloudStorage/OneDrive-YourCompany/DeScribe`) and restart. Then:

- Every document is a real Word file in that folder, and OneDrive syncs it everywhere.
- Each photo is added to the end of the Word file, so anything you fix in Word is kept.
- The phone's document list shows the Word files in that folder. Drop any Word file in
  there and you can add photos to it too.
- The main screen shows what's really in the file, including your Word edits.
- If the file is open in Word on this Mac, photos wait until you close it (Word would
  otherwise save over them). The phone shows "Waiting" and adds them once it's closed.
- Close the file in Word on your phone or other computers before snapping more photos.
  DeScribe can't see those, and Word could save over the new text.
- Every reading is also saved in `documents/readings-backup`, so nothing is ever lost.

## One bullet per paper

Each separate paper in a photo (a sticky note, a card, a page) becomes bullet points. A paper
of running words is one bullet. A paper that starts with words and then lists things gets the
list as sub-bullets underneath. A paper that is only a list (bullets, dashes or numbers) keeps
every item the writer listed as its own bullet. Numbered lists become bullets too (numbers
split across cards used to all show "1.").
Bullets sit together in one tight list in Word, with no blank lines between them.

On the phone, tap a line's bullet dot to remove the bullet, or tap the faint ○ on a plain line
to add one. Each top-level bullet is its own card, with a ✕ to delete it (and its sub-bullets).

## Projects

A project is a folder that holds several files, like DeScribe/Board Retreat/Day 1.docx in
OneDrive. In the ☰ DeScribe menu under "Projects & lists": "+ New project"; each project has QR,
Rename and Delete, and "+ New file here"; each file has Move (into a project, to another one, or
out) and Delete. Deleting a project moves the whole folder to the Archive, and Restore brings it
all back. A file deleted from a project goes back into that project when restored. A project's
QR code opens the project for guests so each person picks a file; a file's QR code opens only that
file. Any number of people can work on the same file at once and all see changes live. Files open
in Word on this Mac can't be moved, and their project can't be renamed or deleted, until closed.

## PDFs

The Upload button (and dragging onto the page on a laptop) takes PDFs as well as photos, for
example scans of notes or forms. The phone or laptop splits a PDF into pages, and each page then
goes in exactly like a photo: in order, under a picked line if there is one, saved on the device
first, never added twice. Each page costs about the same as a photo (around 1.5 cents). A blank
page is shown as "blank" and adds nothing. Up to 100 pages and 100 MB per PDF; one page can be up
to 20 MB. Password-locked and damaged PDFs are refused with a message, before anything is paid
for. The splitting uses pdf-lib (installed with `npm install`).

## Lots of photos at once

There is no limit: pick 30, 40 or more from Photos. Each photo is saved on the phone the moment
you pick it, so if the phone locks or the app is closed, the ones still waiting are picked up
again when you reopen DeScribe ("Picking up 29 photos that were still waiting"). A bar shows
"Adding photos: 12 of 40". They always go in once each, in the order picked.

## On a laptop

Open the same address in the laptop's browser (same Wi-Fi). The list shows on the left and a QR
code on the right. Scan it with your phone's camera: DeScribe opens on the phone, already
on the same list. Every change on either screen (photos, edits, bullets, deletes) shows on the
other one live. On the laptop you can edit lines the same way, add photos with the Photos button,
or drag photos from Finder or the Photos app onto the page. A phone can show the code too: menu →
"Connect another phone (QR code)".

## Who sees what

Nobody has to log in. The first time a phone or computer opens DeScribe, it quietly gets a
private space of its own:

- **Everyone else's lists are hidden.** You see the lists you made, plus the last list or project
  you scanned a QR code for. You can share, lock and delete your own lists.
- **The Mac DeScribe runs on sees everything**, because every Word file is saved there. Projects
  and the Archive are managed on that Mac.
- **Your space belongs to one browser.** Safari and a Home Screen icon can count as two, and
  clearing the browser's data starts a new space. The old lists stay safe on the Mac.

Anyone on your Wi-Fi can add photos, and each one uses your AI credit. To stop that, set
`APP_PASSCODE=` in `.env`. Then people need the passcode or a QR code to get in, and whoever has
the passcode sees every list, like the Mac does.

## Sharing with other people (QR codes and passwords)

Each list and each project has one QR code (and link) that never changes, so you can print it or
send it. Whoever opens it is a guest: they see and edit only that list (or that project's files),
can snap and add photos, and can download the Word file. They can't make, move or delete lists,
see the Archive, change passwords or make QR codes. Only the list's maker or the Mac can.

Passwords are optional. When you make a list or project ("New", "+ New list", "+ New project",
"+ New file here") you can give it a password, or leave it empty to keep it open. Later, the 🔑
button next to it in the ☰ menu sets, changes or removes it. Guests must enter the password
before they see anything; you never need it. A list inside a project with a password needs the
project's password too. Changing a password makes every guest enter the new one. Ten wrong
tries from one device and it has to wait 15 minutes. Passwords are stored only as a scrambled
fingerprint (a salted scrypt hash), never as typed.

"Reset link" under the QR code makes a new code: the old one stops working at once, and anyone
using it is shut out until they scan the new one.

## Word: open it, or download a copy

The Word button gives you three choices: open the file in the Word app, open it in Word on the
web, or download a copy. Opening uses the file's OneDrive address, which DeScribe reads from the
OneDrive app's settings on this Mac when it starts (it is never written into the code), so it
needs you signed in to your work account in Word or the browser.

On the Mac DeScribe runs on, "Open in the Word app" is done by DeScribe itself: Word on a Mac
only finds the file when its name is given exactly as typed, and browsers turn letters like "é"
into codes. On a phone or another computer the button uses Word's own link (`ms-word:`): names
exactly as typed on a Mac, iPhone or iPad, and Microsoft's standard coded form on Windows. Guests only get Download, since
the file lives in your OneDrive. While the file is open in Word on this Mac, new photos wait
until you close it.

## Deleting lists, and the Archive

Tap "☰ DeScribe" at the top to open the side menu. Under Lists, tap a list to open it, or
Delete to remove it (it asks first). Deleting never destroys anything: the Word file moves to
the DeScribe/Archive folder in OneDrive, so it can still be opened in Word. Under Archive, tap
Restore to put a list back. A list open in Word on this Mac can't be deleted until it's closed.
Same names never overwrite: an archived copy gets the date added, and a restored one becomes
"Name 2" if the name is taken.

## Printed forms with section headings

When a photo is of a printed form divided into sections (for example "WHAT WORKED WELL",
"NEXT STEPS"), the handwriting in each section goes under that heading in Word. Every line
written in a section is its own bullet. If the document already has the heading (any capitals,
with or without a colon), new notes go at the end of that section, so a second sheet fills the
same sections; otherwise the heading is added as a plain bold line. Handwriting outside the
sections (a margin, beside the title) goes under the picked line, or at the end. The printed
questions and directions themselves are never typed in.

## Adding a photo in the middle

Tap a line on the main screen (then Done). It stays marked, and a bar says "New photos go
under: …". Photos you snap now go directly under that line, as normal bullets, and each next
photo goes right after the previous one. Tap ✕ on the bar to go back to adding at the end.
If the picked line was changed in Word meanwhile, the photo is added at the end and the app
says so.

The owner's picked line is the same on all the owner's screens: pick a line on the laptop and
snap on the phone, and the photo goes under it (the phone shows the bar too). Clearing it with
✕ clears it everywhere, and it follows its line when lines are added, moved or deleted. Each
list has its own. A guest's pick stays on their own device and never moves the owner's. The
Mac keeps it in memory, so after DeScribe restarts, tap the line again.

## Editing on the phone

Every line on the main screen can be edited, and each change is saved into the Word file a
moment after you stop typing (and straight away when you leave the line or tap Done).

- Unsure words show in yellow in the app only. The Word file never gets any highlighting.
  Tap a yellow word once it's right, or change it, and the yellow goes.
- Return splits a line in two (same list). Backspace at the start of a line joins it to the
  line above. Emptying a line deletes it. Each card has a Delete button (it asks first).
- Edits made in Word show up too. If a line was changed in Word since the phone last showed
  it, the phone's change is not saved; it shows the latest version and what you had typed.
- Lines with pictures or page breaks, and tables, are left for Word: they can't be edited here.
- A line you retype here becomes plain text in Word (bold or colours on that line go);
  bullets and numbering always stay.

## Moving lines

Hold a line still for a moment (finger on the phone, mouse button on a laptop) and it lifts;
drag it, and a blue bar shows where it will land. Let go to drop it, or press Esc to cancel.
A bullet takes its sub-bullets with it, and a line can go anywhere: within its card, into
another card, under another heading, or to the very top. Dropped at the top or under a plain
line, a sub-bullet becomes a main bullet. Near the top or bottom of the screen the page
scrolls. Yellow guesses go with the line. The move is saved into the Word file and shows on
every screen. While you're typing in a line, holding selects text as usual, and a quick swipe
still scrolls.

## Files you can edit in TextEdit

- `crew-words.txt`: your crew's words and abbreviations, one per line.
- `crew-info.txt`: a sentence or two about your team.

To start, copy `crew-words.example.txt` and `crew-info.example.txt` from the `examples` folder into
the main folder, name them `crew-words.txt` and `crew-info.txt`, then put in your own. Your copies stay on your Mac (they aren't uploaded to
GitHub). Without them the app still works; the AI just has less to go on.

Changes apply to the next photo, with no restart.

## What's where

- `public/`: what you see on the phone.
- `lib/word.js`: makes the Word file.
- `lib/reader.js` and `lib/prompt.js`: read the handwriting.
- `lib/documents.js`: stores your documents in a `documents` folder.
- `lib/app.js`: handles what the phone asks for, and who (you or a guest) may do what.
- `lib/access.js`: passwords and the signed guest tickets.
- `lib/onedrive.js`: finds the OneDrive web address for "Open in Word".
- `lib/pdf.js`: checks PDF pages before they're read.
- `test/`: automated checks. Run them with `npm test`.

## Runs on its own

You can have macOS start DeScribe when you log in and restart it if it ever crashes, using a
LaunchAgent (a small settings file that tells macOS to keep a program running). That file isn't
included here. The commands below assume you made one at
`~/Library/LaunchAgents/com.yourname.describe.plist`.

- Restart it (after changing `.env`): `launchctl kickstart -k gui/$(id -u)/com.yourname.describe`
- Turn it off: `launchctl bootout gui/$(id -u)/com.yourname.describe`
- Turn it back on: `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.yourname.describe.plist`

Phone address that doesn't change: `http://YOUR-MAC-NAME.local:4000` (your Mac's name is in System Settings → General → Sharing)
