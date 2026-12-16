# SubJournal

Keep track of your subscriptions: what each one costs, when it renews, and a direct link to the service's own account page to change or cancel it.

## What it does

- **My subscriptions:** every subscription on one ruled line, showing its status, next renewal, price and cost per month, with the monthly and yearly totals.
- **Browse & subscribe:** a catalog of common services with typical plan prices. Pick a plan and the service's sign-up page opens while SubJournal adds the plan to your list.
- **Scan email:** finds subscriptions in your email (receipts, renewals, trials, cancellations) and lets you review them before anything is added.
  - Import `.mbox`, `.eml` or `.emlx` files exported from any mail app: Apple Mail/iCloud, Google Takeout, Outlook, Thunderbird.
  - Or connect Gmail with your own Google OAuth client ID (see below).
- **Catalog builder:** add services that aren't listed, fix links and prices, and share them as a "catalog pack" JSON file that anyone can import.

## Your data stays with you

SubJournal has no server and no account. Everything you enter, and every email you scan, stays in your own browser. Use **Catalog builder → Export full backup** to move your data to another device or browser.

## Install it as an app

SubJournal works offline and can be installed like an app:

- **Chrome or Edge (Mac, Windows, Android):** click the install icon in the address bar, or open the browser menu and choose **Install SubJournal**.
- **Safari on Mac:** **File → Add to Dock**.
- **iPhone / iPad:** in Safari, tap **Share → Add to Home Screen**.

## Gmail scanning

Gmail access uses Google's read-only Gmail permission, which Google classes as restricted. Each person who wants Gmail scanning creates their own free OAuth client ID; the steps are on the **Scan email** screen. Until an app passes Google's verification, Google limits it to 100 test users added by hand. Importing exported email files has no such limit.

## Notes

- Plan prices are typical US prices from mid-2026 and change often; each service's own site is the final word. Anyone can correct them through **Edit**.
- Service names belong to their owners; SubJournal only links to their public sign-up and account pages.

## Development

It's one static page (`index.html`), plus `manifest.webmanifest`, `sw.js` and `icons/`. No build step: open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```

After changing `index.html` or an icon, bump `VERSION` in `sw.js` so installed copies pick up the update.

The design follows the [Hallmark](https://github.com/nutlope/hallmark) skill's Ink theme. To lint it with Node.js and `puppeteer-core` installed:

```bash
node ~/.claude/skills/hallmark/scripts/sloplint.mjs index.html --genre editorial --scope app --render
```
