# VisionX · Vision 1 mini-app

A responsive, locally stored English practice app for Iran’s Grade 10 *Vision 1*. Includes the supplied 40-word vocabulary dataset, four textbook lessons, sound via Web Speech API, flashcards, quiz, sentence builder, interactive reading, mistake bank, Eitaa/Telegram-style host bridge, and optional Cloudflare Worker/D1 API.

## Run
Open `public/index.html` through any static file server (for example `python -m http.server 8000` in `visionx/`, then visit `/public/`). Browser `fetch()` is restricted for `file://` URLs. Once loaded, app data/progress are stored locally and modes work offline; speech requires a browser with Web Speech API. No external CSS, JS, font, or icon dependencies.

## Lessons
1. Saving Nature — will future; singular/plural nouns.
2. Wonders of Creation — adjective types; comparative/superlative.
3. The Value of Knowledge — past progressive; reflexive pronouns.
4. Traveling the World — can, may, must, should; adverbs.

## Host integration / server
`public/eitaa.js` detects an Eitaa WebApp bridge or the Telegram WebApp bridge when present, calls `ready()`/`expand()`, handles back navigation, and accepts `?initData=...`; standard browsers fall back to local mode. Do not trust client-supplied initData on a production server: validate host signatures server-side before associating a user. Optional endpoints and D1 schema are in `server/`; deploy using Wrangler after setting a real D1 database ID and applying the schema. The app itself does not require a backend.
