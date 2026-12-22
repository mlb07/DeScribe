<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/logo-dark.png">
    <img src="docs/images/logo-light.png" alt="DeScribe" width="180">
  </picture>
</h1>

**Snap a photo of handwritten notes. Get them typed up in a Word document.**

![DeScribe on a laptop: typed-up notes with two unsure words in yellow, and a QR code for sharing](docs/images/describe.png)

*Every note in this picture is made up.*

## Why I built it

During a consulting internship, I was the one typing up the handwritten notes from workshops: thousands of
words on sticky notes, cards and forms, much of it in terrible handwriting. It took hours each time.

I built DeScribe to do the typing for me. It cut hours out of the job, and other people on the team used it too.
The work went from retyping everything to checking the few words the AI wasn't sure about.

## What it does

**Reads messy handwriting**
- Reads sticky notes, cards, notebook pages, whiteboards and printed forms, even several notes in one photo
- Uses the meaning of the whole sentence, plus your team's own words and abbreviations, to work out unclear words
- Highlights the words it isn't sure about in yellow, so a person can check them
- Keeps the writer's own words: it fixes spelling but doesn't rewrite or add anything

**Puts it straight into Word**
- Adds each photo to a real `.docx` file in your OneDrive, with no copying or pasting
- Keeps lists, sub-points and arrows, and files notes from a printed form under the form's own headings
- Keeps any edits you make in Word, and waits while the file is open on the Mac so nothing gets overwritten

**Lets a whole team work at once**
- Anyone on the same Wi-Fi can join a list by scanning its QR code, with nothing to install
- Everyone adds photos and edits the same document, and each change shows on every screen live
- No login: each phone or laptop gets its own private space, and nobody sees anyone else's lists
- Share a list with its QR code, and add a password to it if you want

**Handles big batches**
- Pick 40 or more photos at once: they go in once each, in order
- Upload scanned PDFs of up to 100 pages
- If the phone locks or the app closes, waiting photos pick up where they left off

**Makes fixing things quick**
- Edit, split, join, drag or delete lines on a phone or laptop, and the Word file updates
- Tap a line to put the next photo right under it
- Group files into projects, and restore anything you delete from the Archive

## How it works

```mermaid
flowchart LR
    A["Photo or PDF<br>(phone or laptop)"] --> B["DeScribe<br>(runs on a Mac)"]
    B --> C["Claude reads<br>the handwriting"]
    C --> D["Unsure words<br>marked in yellow"]
    D --> E["Added to the<br>Word file"]
    E --> F["OneDrive syncs it"]
    D --> G["Every screen<br>updates live"]
```

The server is plain Node.js and the app is plain JavaScript, with no web framework. It uses the Claude API to
read handwriting, and three small libraries to edit Word files, split PDFs and check the AI's answers.

## Try it

You need [Node.js](https://nodejs.org) 20.12 or newer. OneDrive's "Open in Word" and the open-file check are made for a Mac.

```bash
npm install
npm start
```

Open the address it prints. It starts in a free **practice mode**, where photos turn into sample text.

### Add your own API key

**DeScribe doesn't come with an API key, so it won't read real handwriting until you add yours.**

1. Get a key from the [Claude Console](https://console.anthropic.com) and add some credit. Each photo costs about 1 to 2 cents.
2. Copy `.env.example` to a new file named `.env`.
3. Paste your key after `ANTHROPIC_API_KEY=` and restart the app.

Git ignores `.env`, so your key stays on your computer. Never put it in any other file.

Sharing by QR code, projects and editing also need `SAVE_FOLDER` set to a folder, such as one in your OneDrive.

The [full guide](docs/guide.md) covers setup and every feature.

## Tests

```bash
npm test
```

115 automated tests cover adding photos, editing, sharing, privacy, passwords, PDFs and the Word files themselves. They
use a stand-in for the AI, so they cost nothing to run.

## Good to know

- Photos are sent to Anthropic's Claude API to be read, so get permission before using it on confidential notes.
- Everyone's Word files are saved on the Mac that runs DeScribe, so whoever uses that Mac can see them all.
- It's made for a trusted Wi-Fi network: anyone on it can add photos, which uses your API credit. You can set an
  optional passcode. Don't put it on the open internet as it is.
- AI makes mistakes. Yellow marks the words it doubts, but skim the rest before you rely on it.
- All names and notes in this repo are made up.
