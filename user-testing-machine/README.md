# User Testing Machine

A lightweight, Hotjar-style user testing tool. Point participants at a website, prototype or Figma file, give them tasks, and record their screen and voice while they think out loud.

It's one file (`index.html`) with no backend and no build step.

## How it works

1. **Set up a study.** Open the app, then add the link to test, your tasks and a welcome message. Choose whether to record the screen and/or the microphone.
2. **Share it.** Click **Get participant link**. The whole study is encoded in the link, so nothing needs to be stored on a server.
3. **Participants take the test.** They grant screen and mic access and see the page with a floating, draggable task panel. They mark each task **Done** or **Skip**.
4. **Collect results.** At the end, participants can watch their recording and download it (`.webm`) along with a results file (`.json`) that has per-task outcomes and timings.

## Supported links

- **Figma.** `figma.com/file/...`, `/design/...` and `/proto/...` links are converted to an embed automatically. The file must be shared as "anyone with the link can view."
- **Prototypes.** Framer, Webflow, ProtoPie, your own staging sites and so on.
- **Websites.** These work only if the site allows being shown in an iframe. Many large sites, like Google and Amazon, block it and will show up blank.

## Recording notes

- Screen + mic recording works best in **Chrome or Edge** on desktop. Participants should pick **"This tab"** when asked what to share.
- Recordings stay on the participant's device until they download and send them.
- The app must be served over **https** (or localhost) for recording to work. GitHub Pages is fine.

## Running it

- **Locally:** open `index.html` in Chrome, or run `npx serve .`.
- **Online:** enable GitHub Pages for this repo and open `/user-testing-machine/`.

## Ideas for next versions

- Upload recordings automatically to a backend (Supabase or S3) instead of downloading them
- A researcher dashboard listing all sessions
- Click and scroll heatmaps (for pages you control, via a small script snippet)
- Post-task questions (ease rating, free-text feedback)
- Timestamped notes and highlights on recordings
