# Built with help from Claude (AI). I wrote the requirements and tested it; the code was AI-generated.

# Pocket Budget (Baht)

A personal expense and wallet tracker (K PLUS, MyMo, Cash) in Thai baht.
No account, no server. Data stays on each device. Sync is by export/import file.

## Put it online (GitHub Pages, free)

1. Sign in at https://github.com and create a new **public** repository, for example `pocket-budget-thb`.
2. On the repo page, click **Add file > Upload files**. Drag in all files from this folder:
   `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`. Click **Commit changes**.
3. Go to **Settings > Pages**. Under **Source**, choose **GitHub Actions**. Find **Static HTML**, click **Configure**,
   then click **Commit changes…** and **Commit changes** again.
4. Open the **Actions** tab and wait for the green check (about 1 minute). Your app is at `https://<your-username>.github.io/pocket-budget-thb/`.

## Install

- **Android (Chrome):** open the link, tap the menu (three dots), then **Add to Home screen** or **Install app**.
- **iPhone (Safari):** open the link, tap **Share**, then **Add to Home Screen**.
- **PC (Chrome or Edge):** open the link, click the install icon at the right end of the address bar
  (or menu > **Install Pocket Budget (Baht)**). It opens in its own window and appears in the Start menu.

After the first visit it works offline.

## Sync between phone and PC

1. On the device with the newest entries, tap **Backup & sync**, then **Export file**.
2. Send the file to the other device (Google Drive, Messenger, email).
3. On the other device, tap **Backup & sync**, then **Import file**, and pick the file.

Import merges. It adds entries the device does not have, applies deletions, and keeps the newer budgets.
It never wipes data. Peso and baht backups are separate and cannot be mixed. If you added entries on both devices, export and import in both directions.

The export file is also your backup. Keep a recent one somewhere safe.
Clearing your browser data for the site deletes the app's data on that device.

## Updating the app

Upload the changed files to the same repo. Then in `sw.js` change `pocket-budget-thb-v1` to
`pocket-budget-thb-v2` (and so on) so devices fetch the new version.
