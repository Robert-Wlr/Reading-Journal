# Reading Journal

**A calm, paper-warm reading tracker.** Time your sessions or log pages and let your personal pace fill in the rest. Build a gentle daily streak, scan books by ISBN, design quote cards in beautiful fonts and read to rain, a crackling fire, birdsong, a ticking clock or brown noise. No account, no ads – your data stays on your device.

![Reading Journal](social-preview.jpg)

**[Open the app](https://robert-wlr.github.io/Reading-Journal/)** · **[About / Vorstellung](https://robert-wlr.github.io/Reading-Journal/about.html)**

## Features

- **Session timer** – keeps running in the background and shows roughly which page you should be on
- **Pace-based estimates**
  - Enter the page and the app estimates your reading time; adjust it with the pencil if needed.
  - Enter only the time (e.g. from an e-reader) and the app works out the matching page in your printed copy.
- **Reading streak** – daily goal in minutes or pages, and a celebration screen that grows with your streak
- **Books** – add them by barcode scan, ISBN or title search (Open Library and Google Books); everything stays editable
- **Quote cards**
  - scan a book page with your camera; the text is recognised on your device (OCR)
  - 13 typefaces, adjustable weight, italic or upright
  - five colours, three formats
  - share as an image
- **Ratings & year in review**
  - rate finished books with half stars
  - share your reading year as an image (story or square)
- **Focus sounds** – rain, campfire, birds, clock and brown noise as seamless loops (cached for offline use)
- **Night mode and statistics**
- **Automatic cloud backup** – connect Dropbox or Google Drive and every entry is saved there; export/import as a file still works

| | | | |
|---|---|---|---|
| ![](shot-heute.jpg) | ![](shot-timer.jpg) | ![](shot-fertig.jpg) | ![](shot-rueckblick.jpg) |

## Sounds

The focus sounds in `sounds/` are free-to-use recordings, loudness-matched and looped seamlessly in the app.

## Install

Open the app link, then:

- **Android (Chrome):** menu ⋮ → *Install app* / *Add to home screen*
- **iPhone (Safari):** Share → *Add to Home Screen*

## Privacy

There is no server, account or tracking. All data is stored in your browser on your device (IndexedDB). Cloud backup is optional: if you connect Dropbox or Google Drive, the app writes one backup file into its own app folder there – it cannot see the rest of your files.


## Setting up cloud backup (for your own copy)

The app talks to Dropbox and Google Drive directly from the browser. Each service needs a small, free "app registration" that tells it which website may connect. You only do this once. Replace `https://robert-wlr.github.io/Reading-Journal/` with your own address if you host a copy yourself.

### Dropbox (recommended – stays signed in)

1. Go to [dropbox.com/developers/apps](https://www.dropbox.com/developers/apps) and click **Create app**.
2. Choose **Scoped access** and **App folder**, give it a name (e.g. *Reading Journal*) and create it.
3. Tab **Permissions**: tick `files.content.write` and `files.content.read`, then click **Submit**.
4. Tab **Settings** → *OAuth 2* → **Redirect URIs**: add
   - `https://robert-wlr.github.io/Reading-Journal/`
   - `https://robert-wlr.github.io/Reading-Journal/index.html`

   *Allow public clients (Implicit Grant & PKCE)* must be set to **Allow**.
5. Copy the **App key** (not the secret) and put it into `index.html` as `DBX_KEY`.
6. In the app: ⚙ Settings → **Connect Dropbox**. The backup lives in `Apps/<your app name>/reading-journal.json`.

The app can stay in *Development* status – that is fine for personal use.

### Google Drive (optional)

1. Open [console.cloud.google.com](https://console.cloud.google.com), create a project (e.g. *Reading Journal*).
2. **APIs & Services → Library** → search *Google Drive API* → **Enable**.
3. **Google Auth Platform** (OAuth consent screen) → **Get started**: app name, your e-mail, audience **External**, create.
4. **Audience → Test users**: add your own Gmail address. (Optional: set the app to *In production* to avoid having to confirm again every week – the app only uses the hidden app-data folder.)
5. **Clients → Create client** → type **Web application** → *Authorised JavaScript origins*: `https://robert-wlr.github.io` (no path, no trailing slash) → create and copy the **Client ID** (ends in `.apps.googleusercontent.com`).
6. In the app: ⚙ Settings → paste the Client ID → **Connect Google Drive**. On first sign-in Google shows "Google hasn't verified this app" – tap **Continue**.

Note: Google signs web apps out after about an hour. The app renews this quietly when it can; occasionally a short Google window appears – one tap and it continues.
