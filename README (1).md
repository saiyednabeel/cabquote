# CabQuote Pro

Fare and profit calculator for outstation car bookings (groom/dulha and regular trips). One file, no build step.

## Host it free on GitHub Pages (no coding tools needed)
1. Sign in at github.com (create a free account if needed).
2. Tap **+** (top right) > **New repository**. Name it `cabquote`, choose **Public**, and click **Create repository**.
3. Click **uploading an existing file** (or **Add file > Upload files**). Choose `index.html` and `README.md`. The file must be named exactly `index.html`.
4. Click **Commit changes**.
5. Open **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main**, folder **/ (root)**, then **Save**.
6. Wait 1 to 2 minutes and refresh. GitHub shows your link: `https://YOUR-USERNAME.github.io/cabquote/`
7. Open the link on your phone. In Safari: Share > **Add to Home Screen** to get an app icon.

To update later: open the repository, click `index.html`, use the pencil icon (or upload the new file again), and commit.

## Good to know
- The link is public, so anyone who has it can open the app. Your rates, costs and API key are saved only in the browser on each device, never in the code or on GitHub.
- Never paste an API key into the code. Enter it in the app's settings.
- Test **Get km** on the GitHub link. It will not work inside Claude's preview.
- The Tailwind warning in the console is harmless. See `optional-production-build/` only if you want it gone.

## What it does
- Customer bill from km, tolls, days, night halts, waiting hours and groom extras (washing, extra booking charge).
- Private cost and profit panel with your target profit and the price that earns it. Tap Hide before showing the phone to a customer.
- Copy the quote or send it on WhatsApp to the customer's number (profit is never in the message).
