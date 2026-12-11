# LoomPulse

**Loom-stoppage tracker for silk weaving units** — built for the LEAP hackathon.

🔗 **Live demo:** https://jayanthinag.github.io/LooMPulse--leap/

## The problem
In handloom and powerloom units, looms stop many times a day — yarn breaks, power cuts, waiting for material, repairs — but nobody records why or for how long. Owners can't see how much time, how many sarees, and how much money is being lost.

## What LoomPulse does
- **Operator screen** — tap **STOP**, pick a reason (Kannada or English), tap **START**. That's it.
- **Andon board** — every loom shown live in colour, with alerts for long stoppages.
- **Owner dashboard** — time, sarees and rupees lost, broken down by cause, shift and loom.
- **All units** — compare several weaving units side by side.
- **Orders and capacity** — see whether lost time puts orders at risk.
- **Waste and recovery** — track yarn waste and what's recovered.
- **My earnings** — weavers see their own output and earnings.
- **Kaizen board** — log improvement ideas and track fixes for the top causes.
- **QR stickers** — print a QR code for each loom so operators open the right screen instantly.

## Tech
- A single `index.html` file — plain HTML, CSS and JavaScript, no build step.
- Data is stored in the browser (`localStorage`), so it works without a server.
- Fonts: Google Fonts (Anek Kannada, Devanagari, Tamil, Telugu). QR codes: qrcode.js from cdnjs.

## Run it
- **Online:** open the live demo link above.
- **Offline:** download `index.html` and double-click it to open in any browser.

## Deploy your own copy
1. Upload `index.html`, `README.md` and `.nojekyll` to a GitHub repository.
2. Go to **Settings → Pages → Deploy from a branch → `main` / root → Save**.
3. Your site will be live at `https://<username>.github.io/<repo-name>/` in a minute or two.
