# Shift Pay

A simple phone app for tracking work shifts (security and food delivery) and the pay owed for them.

- No login and no account. Each phone keeps its own data.
- Works offline once it has been opened.
- Installs to the home screen like a normal app (iPhone and Android).

## What is in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, colours and icon for "Add to Home Screen" |
| `sw.js` | Makes the app open without internet |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | App icons |

Keep all files together in one folder. The app must be served over **https** for install and offline to work (both options below give you https).

## Put it online (one time)

### Option A: Netlify (easiest, drag and drop)
1. Make a free account at https://app.netlify.com
2. Open https://app.netlify.com/drop
3. Drag this whole `shift-pay` folder onto the page.
4. Netlify gives you a link like `https://something.netlify.app`. You can rename it in Site settings, for example `https://shift-pay-yourname.netlify.app`.

### Option B: GitHub Pages
1. Create a new public repository, for example `shift-pay`.
2. Upload all files from this folder.
3. Go to Settings → Pages → Build and deployment → Source: **Deploy from a branch**, Branch: **main**, folder **/(root)** → Save.
4. After a minute the app is at `https://YOUR-USERNAME.github.io/shift-pay/`.

Send that link to the person who will use the app.

## Install on the phone

**iPhone (Safari):** open the link → tap Share (square with arrow) → **Add to Home Screen** → Add.

**Android (Chrome):** open the link → tap ⋮ → **Install app** or **Add to Home screen**.

Open it from the new icon. It runs full screen, without the browser bar.

## Using the app

- **First open:** the app asks for your name (and an optional profile photo). Both stay in the app until you change them in **Settings**.
- **Add shift** (green button): security, food delivery, or **Other** for any other work type. Names you typed before appear as suggestions.
- **Dashboard:** greeting, money owed, overdue, this week, the next shift on a card (tap **Details** to flip it), today and coming up.
- **Calendar:** every shift, pay date and payment on its day. Tap a day to see all its details.
- **Shifts:** all shifts with search and filters. Each one has a **PDF** button.
- **Payments:** the full payment record (paid, part paid, pending, overdue, not due yet), with **Mark paid**, Excel export and a PDF of the list.
- **Analytics:** graphs of earnings by month, hours by weekday, work type and company, plus what stands out.
- **Settings:** profile name and photo, pay delay, currency, backup, restore, Excel, PDF of all records, sample data.
- The app reopens on the same page and month you left it on.

## Keep the data safe

Data is saved on the phone only. If the app or the browser's website data is deleted, the shifts are gone.

- Use **Menu → Back up data** every week or two. Save the file to Files, Google Drive or email it to yourself.
- New phone: install the app, then **Menu → Restore from backup** and pick the file.

## Updating the app later

Replace `index.html` on Netlify or GitHub, and change `VERSION` at the top of `sw.js` (for example `shiftpay-v3`) so phones pick up the new version. The saved shifts are kept.
