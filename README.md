# Ahmed XM Blockchain Estate

Luxury Web3 real estate landing page — ten bespoke crypto-themed residences.

**Live units:** Bitcoin Villa · Ethereum Residence · Solana Court · BNB Lodge · XRP Manor · Cardano House · Dogecoin Terrace · Litecoin Home · Chainlink Apartments · Polygon Heights

---

## Files in this folder

| File | Purpose |
|---|---|
| `index.html` | The full single-file luxury landing page (open directly in any browser) |
| `AI-VIDEO-WORKFLOW.md` | Step-by-step guide to add Seedance 2 AI video loops using the exact YouTube workflow |
| `README.md` | This file — quickstart + deployment |

---

## Quickstart

1. Double-click `index.html` to preview locally in your browser. Everything works offline — no build step, no dependencies.
2. Edit copy, prices, or residence details directly in `index.html` (or open it in Claude Code and ask it to make changes).
3. To add cinematic AI video backgrounds, follow `AI-VIDEO-WORKFLOW.md`.

---

## Deploy to Vercel (the YouTube method)

### A. Push to GitHub

In VS Code + Claude Code terminal, open this folder and run:

```
Push this project to a new private GitHub repo called "blockchain-estate". Use my GitHub email princehaifan007@gmail.com.
```

Claude Code will guide you through signing in and pushing.

### B. Connect Vercel

1. Go to [vercel.com](https://vercel.com) → sign in **with GitHub** (same account).
2. Click **Add New → Project**.
3. Import the `blockchain-estate` repo.
4. Click **Deploy**. No build config needed — it's static HTML.
5. Vercel gives you a live URL in ~30 seconds (e.g. `blockchain-estate.vercel.app`).

### C. Hook up a custom domain (optional)

In Vercel dashboard → your project → **Settings → Domains** → add `ahmedxm.estate` (or whatever you own) and follow the DNS prompts.

---

## What's in the page

1. **Cinematic hero** — animated blockchain grid + orbs (ready to be replaced by a Seedance AI video loop)
2. **Infinite-scroll marquee** — all 10 unit names
3. **Vision section** — 10/1:1/24/7/100% stats, hex animation
4. **Ten residences grid** — each with its own crypto color theme, icon, ticker, area, beds, and starting price in crypto
5. **Ownership process** — Reserve → Verify → Settle → Move In
6. **Investment section** — BTC, ETH, USDT/USDC, and fiat all accepted
7. **Estate features** — on-chain deed, cold-storage vault room, smart-home, concierge, owner's circle, 12-month delivery
8. **Founder quote** (Ahmed XM)
9. **Reservation form** — email capture
10. **Footer** — full nav + concierge contact

---

## Design system (at a glance)

| Token | Value |
|---|---|
| Background | `#0a0a0c` (near-black) |
| Accent | `#c9a96a` → `#e8d5a8` (desert gold) |
| Headline font | **Fraunces** (serif, optical-sized) |
| Body font | **Inter** |
| Mono font | **JetBrains Mono** |
| Per-unit color | Official color of each blockchain (BTC orange, ETH blue, SOL violet, etc.) |

---

## Next moves

- Add Seedance 2 hero loop (see `AI-VIDEO-WORKFLOW.md`)
- Add interior renders for each of the 10 residences (NanoBanana 2 can generate them — matching aspect ratio 3:4)
- Hook the reservation form to Formspree, Resend, or your own CRM
- Add a `/gallery/[slug]` page per residence if you want individual deep-dive pages

You're ready to ship.
