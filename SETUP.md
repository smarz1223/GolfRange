# Golf Range: setup

Everything is flat files, so you can drag and drop them straight into GitHub.

Files in the repo: `index.html`, `config.js`, `CNAME`, `SETUP.md`
Not in the repo: `Code.gs` (you paste it into Apps Script in step 2; keeping a copy in the repo is fine too)

## 1. Create the Google Sheet
1. In Google Sheets, make a new blank spreadsheet. Name it **Golf Range Log**.
2. Copy the Sheet ID from the address bar. It is the long text between `/d/` and `/edit`:
   `https://docs.google.com/spreadsheets/d/`**`THIS_PART`**`/edit`

## 2. Add the Apps Script backend
1. In that Sheet, open **Extensions > Apps Script**.
2. Delete everything in the editor and paste in all of `Code.gs`.
3. Replace `PASTE_YOUR_SHEET_ID_HERE` with your Sheet ID (keep the quotes). This is the fix for the "synced but the sheet is empty" problem on the gym app: the script opens your Sheet by ID, not whichever file it happens to be attached to.
4. Click **Save**. In the function dropdown pick **setupSheets**, then click **Run**. Google asks for permission once: choose your account, **Advanced**, **Go to project**, **Allow**. Two tabs, **Shots** and **Sessions**, appear in your Sheet.
5. Click **Deploy > New deployment**. Gear icon > **Web app**.
   - Execute as: **Me**
   - Who has access: **Anyone**
6. Click **Deploy** and copy the **Web app URL** (ends in `/exec`).

If you ever change `Code.gs`, use **Deploy > Manage deployments > pencil icon > Version: New version > Deploy**. Otherwise the URL keeps running the old code. A brand new deployment gives a brand new URL, and the app would need that new URL.

## 3. Point the app at the script
Either:
- open `config.js` and paste the URL between the quotes, or
- skip that and paste it in the app under **Settings > Script URL > Save and sync** (works per device and wins over `config.js`).

The status pill at the top right reads **Synced** when it works. After Save and sync, Settings shows "Connected. N shots synced."

## 4. Publish with GitHub Pages
1. Create a new public repo under `smarz1223` named `golfrange`.
2. Drag in `index.html`, `config.js`, `CNAME`, `SETUP.md`.
3. Repo **Settings > Pages**: Source = **Deploy from a branch**, branch **main**, folder **/ (root)**.
4. Custom domain: `golfrange.redplanetanalytics.com` (the `CNAME` file already says this). Tick **Enforce HTTPS** once it is available.

## 5. Cloudflare DNS
Add a record:
- Type **CNAME**, Name **golfrange**, Target **smarz1223.github.io**
- Proxy status: **DNS only** (grey cloud), same as the other sites.

## 6. At the range
Open `https://golfrange.redplanetanalytics.com`, tap **Share > Add to Home Screen** for an app-style icon. Pick clubs, enter your ball count, tap **Start round**.

## How it works
- Each tap logs the shot on your phone first, then syncs to the Sheet a second later. If the signal drops, shots wait on the phone and send when it returns.
- Shot rows are matched by ID (`roundId|shotNumber`), so fixing a shot overwrites its row instead of adding a duplicate.
- Your bag and the 18-hole layout live at the top of the script in `index.html`. To change a club distance, edit the `CLUBS` list there on GitHub.
- The script URL is public in `config.js` and the endpoint has no password, so anyone with the URL could add rows. That matches the gym app.
