# trayce. · Served ≠ Eaten

**We trace every tray.** trayce. is an AI tray-return system that shows school kitchens what children actually eat, why they leave the rest, and how to fix the dish.

It won the **IE University Challenge 2026**, out of 70+ teams and 500+ third-year students. This repository holds the interactive demo, which I built as a mobile-first web app in React and TypeScript.

## Watch the film

https://github.com/user-attachments/assets/316aea78-9c13-4f56-adf2-bedef4eb3a9d

## The problem

In Madrid, many low-income families rely on school lunches to feed their children. For some, it is the only full meal of the day. But served is not the same as eaten. Children leave much of it on the tray, so the food is wasted and the nutrition their families are counting on never reaches them.

## How it works

1. **Scan.** A camera at the tray return scans every tray and measures how much of each dish comes back. It films food only, never faces.
2. **Feedback.** A touchscreen asks the child how lunch was and, if they left it, why: taste, texture, temperature or portion. Three taps, no name, and the answer is matched to their tray.
3. **Insights.** The kitchen app shows which dishes come back, how much protein, fibre and iron is lost with them, and why children leave them.
4. **AI fix.** The AI suggests a better recipe for the worst dish, one that fits the kitchen and stays within budget.
5. **Verify.** The camera keeps scanning trays to check that the new recipe is really eaten.

## The challenge

The IE University Challenge asks every third-year student at IE to build a real venture around a global problem. Our team took on child malnutrition. Over the semester we interviewed schools and caterers and analyzed the competition, costs and opportunities. The result was a fully evaluated business plan, which the jury selected as the winner.

## Try the demo

Live: https://sanadhamadd.github.io/trayce/ (QR code: `public/qr.svg`)

The demo walks through all five steps for one Madrid school. It runs in the browser only (Vite + React + TypeScript), and all data is illustrative and lives in `src/data.ts`.

- Restart the demo on a phone: tap the yellow **t.** button → **Restart the demo**.
- Run locally: `npm install`, then `npm run dev`.
- Redeploy after edits: `npm run build`, then push the `dist/` folder to the `gh-pages` branch.
