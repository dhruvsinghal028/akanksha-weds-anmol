# आकांक्षा संग अनमोल: wedding invitation website

A one-page Hindi invitation made with plain HTML, CSS and JavaScript. There is nothing to install or build.

## See it on your computer
Double-click `index.html`. It opens in your browser. An internet connection is needed for the Hindi fonts.

If your computer has animation effects turned off (Windows: Settings → Accessibility → Visual effects → Animation effects), the site shows its calmer version: no envelope animation, falling petals or confetti. Turn the setting on to see them.

## Two versions of the invitation
| | Hindi (everyone) | English (Delhi guests) |
|---|---|---|
| Open | `index.html` | `delhi/index.html` |
| Online address | `.../akanksha-weds-anmol/` | `.../akanksha-weds-anmol/delhi/` |
| Content file | `js/config.js` | `delhi/config.js` |
| WhatsApp preview | top of `index.html` | top of `delhi/index.html` |
| Preview picture | `assets/og-image.jpg` | `assets/og-image-delhi.jpg` |
| Events | all five ceremonies | Reception and Phere only |

Both use the same design, music, pictures and scripts. Only the content files differ, so **a change to text in one does not change the other**. If you change the venue, a time or a map link, change it in both content files.

## Change text, dates or links
Open `js/config.js` (Hindi) or `delhi/config.js` (English) in any text editor. Change only the text inside `"quotes"`, save, and refresh the browser.

| To change | Look for |
|---|---|
| Names and parents | `couple` (English page: `delhi/config.js`) |
| Any Hindi sentence | `text` |
| Date shown in the three hearts | `reveal` |
| Countdown date (for example 11 January) | `countdown`: change both `target` and `label` |
| Ceremony date, time, venue, message | `events`. `dateLabel` and `timeLabel` are what guests read. `start` and `end` set the calendar entry, so change both kinds together |
| Venue map button | `mapsUrl`: paste a Google Maps share link, or use `""` to hide the button |
| Hashtags, music | `hashtags`, `music` |

If the page suddenly shows only a short, plain version, a quote or comma is probably missing in `config.js`. Undo your last change.

Two places are **not** controlled by `config.js`, so update them too if names, the date or the venue change:
- the **WhatsApp preview** block at the top of `index.html`
- the short fallback just below `<body>` in `index.html`, shown if a browser can't run the page

## Change a ceremony picture
1. Use landscape 4:3 pictures, such as 1200 × 900, under about 300 KB each, with **no writing in them**. The website adds the ceremony name along the bottom left, so keep that area simple.
2. Keep your full-size files in `originals/`, which is not published. Put only the resized copies in `assets/events/`. AI images are often 16:9 and several MB, so they need cropping and shrinking first (Claude can do this).
3. In `config.js` → `events`, change each `image` to the new file name.

File names are **case-sensitive** online: `Phere.WEBP` and `phere.webp` are different files.

## Put it online with GitHub Pages
The address below assumes the repository is named `akanksha-weds-anmol`:

**https://dhruvsinghal028.github.io/akanksha-weds-anmol/**

1. Sign in to GitHub. Click **+** (top right) → **New repository**.
2. Name it `akanksha-weds-anmol`, choose **Public**, and click **Create repository**.
3. On the next page, click the **uploading an existing file** link.
4. From this folder, drag in **only** these:
   - `index.html`
   - `css`, `js`, `assets`, `audio`, `tools`, `delhi` (folders)
   - `README.md` and `.nojekyll`

   > ⚠️ **Do not upload `sample_card`, `code_artifact.md`, `PLAN.md`, `CLAUDE.md`, `STATUS.md`, `originals` or `dev`.** The repository is public. These hold another couple's photos, your private notes, very large source images and test scripts.
5. Click **Commit changes**.
6. Open the repository's **Settings** → **Pages**. Under *Build and deployment*, set **Source** to *Deploy from a branch*, choose branch **main** and folder **/ (root)**, then click **Save**.
7. Wait a few minutes and open the address above.

To update the site later, use **Add file → Upload files** and upload the changed files into the same folders. For a small text change, open the file on GitHub, click the pencil icon, edit and commit.

If you pick a different repository name, replace the old address everywhere in the WhatsApp preview block of `index.html`.

## WhatsApp link preview
- It works only after the site is online.
- WhatsApp remembers old previews. After changing the picture or the preview text, change `?v=1` to `?v=2` in `index.html`. To test, send the link with something extra at the end, such as `?x=2`.
- The picture is `assets/og-image.jpg` (1200 × 630). Keep it under 300 KB. To redesign it, edit `tools/og-image.html`, then run this in PowerShell from this folder:

  ```powershell
  & "C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --headless=new --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 --virtual-time-budget=8000 --screenshot="$PWD\tools\og.png" "$PWD\tools\og-image.html"
  ```
  Then save `tools/og.png` as `assets/og-image.jpg` (open it in Paint → Save as JPEG) and delete the PNG.
- The English card's picture is made from `tools/og-image-delhi.html` the same way. Save it as `assets/og-image-delhi.jpg`.

## Check on real phones before sending
Send the live link to yourself on WhatsApp and check on both an Android phone and an iPhone, if you can:
- [ ] The link shows the preview picture and title. Check **both** links (the Hindi one and the one ending in `/delhi/`).
- [ ] Tapping the envelope starts the music.
- [ ] Scratching a heart does **not** scroll the page, while swiping elsewhere does.
- [ ] The share button, "लोकेशन देखें" and "कैलेंडर में जोड़ें" buttons work.
- [ ] Tapping the hashtag copies it.
- [ ] Both map buttons open the **correct** venue.

## Privacy and music
- Anyone can open a GitHub Pages site and its public repository, including family names and venues. The page asks search engines not to list it, but this does not make it private.
- Make sure you are allowed to publish `audio/Mangal-Rang-Ramayana.mp3`. If it is copyrighted, GitHub can be asked to take it down.
