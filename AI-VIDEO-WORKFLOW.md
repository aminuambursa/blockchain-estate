# Ahmed XM Blockchain Estate — AI Video Workflow

Follow the exact method from the YouTube video (Claude Code → Kie.ai NanoBanana → Seedance 2 → Claude Code → Vercel) to add cinematic luxury video loops to every section of your site.

---

## Stack

| Step | Tool | Purpose |
|---|---|---|
| 1 | **VS Code + Claude Code extension** | Your build environment |
| 2 | **Kie.ai — NanoBanana 2** | Generate still reference images (16:9) |
| 3 | **Kie.ai — Seedance 2** | Turn each image into a looping video |
| 4 | **Claude Code + frontend-design plugin** | Drop videos into the site, refine design |
| 5 | **GitHub + Vercel** | Deploy publicly |

---

## Setup (one-time)

1. Install **Visual Studio Code**.
2. Add the **Claude Code** extension → sign in with your $20/mo Claude subscription.
3. In VS Code terminal, run `/plugins` inside Claude Code and install **frontend-design** globally.
4. Inside your project, create a `.claude/` folder. Drop the creator's **seedance-loop-prompt** skill inside it (from his free Skool community — same one shown in the video).
5. Sign up at **kie.ai**, grab your API key, keep it safe.

---

## The Hero Loop — Blockchain Estate edition

### Step 1 — NanoBanana 2 image prompt (16:9)

Paste into Kie.ai → API Market → NanoBanana 2 (image):

```
A cinematic wide aerial shot of a luxury contemporary estate at golden hour, ten architect-designed villas arranged along a curved private ridge, each villa subtly lit with a different accent color (warm gold, electric blue, violet, silver, green). Floor-to-ceiling glass, infinity pools reflecting the sky, palm-lined private road winding through the compound. Desert-meets-ocean horizon in the background. Ultra-realistic, magazine-grade architecture photography, soft golden light, volumetric haze, 16:9, 4K, award-winning composition.
```

Download the image. This becomes the **first AND last frame** of your Seedance loop.

### Step 2 — Claude Code writes the Seedance prompt

In Claude Code, drag the image into the chat and run:

```
@hero-estate.jpg — use the seedance-loop-prompt skill.

I need a 10-second seamless loop video for the hero of a luxury blockchain real-estate website called "Ahmed XM Blockchain Estate". The video should:

- Start on this aerial image of ten luxury villas at golden hour
- Slowly push forward like a drone flythrough, gliding over the pools and rooftops
- Around second 4, large elegant white serif text fades in across the center: "TEN CHAINS. TEN RESIDENCES."
- Text holds for 2 seconds, then dissolves
- Camera rises back up into the aerial wide shot
- Final frame = identical to the first frame (perfect seamless loop)
- Cinematic, magazine-grade, very slow and luxurious, no camera shake
- Warm golden hour atmosphere throughout

Stay under 980 characters. Output only the final prompt.
```

### Step 3 — Seedance 2 on Kie.ai

- Open **Seedance 2** on Kie.ai.
- Upload the NanoBanana image into **Frame 1** AND **Frame 10** (same image).
- Paste the prompt Claude Code wrote.
- Set **10 seconds**, **720p**, **16:9**.
- Turn audio OFF.
- Run. Cost ≈ 410 credits.

### Step 4 — Drop it in

Save the MP4 as `hero-loop.mp4` in the project folder.

In `index.html`, find this comment in the hero section:

```html
<!-- NOTE: drop your Seedance luxury loop video here and it will auto-fill this hero -->
<!-- <video autoplay muted loop playsinline class="hero-video"><source src="hero-loop.mp4" type="video/mp4" /></video> -->
```

Uncomment the `<video>` tag and add this CSS to the existing `<style>` block:

```css
.hero-video{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;z-index:0;opacity:.55}
.hero-inner{mix-blend-mode:normal}
.hero::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg, rgba(10,10,12,.4), rgba(10,10,12,.7));z-index:1}
```

Refresh. Your hero is now a cinematic AI drone loop.

---

## Bonus loops (one per section)

Run the same four-step process for each and drop them into the relevant section. Suggested prompt seeds:

### Vision section — "Chain-forged city"
**NanoBanana:** `Close-up macro shot of a gold hexagonal blockchain token slowly transforming into an architectural blueprint, soft studio light, obsidian black background, luxury editorial style, 16:9, 4K.`
**Seedance:** Rotate the token 360°, blueprint lines trace outward, fade back to the token.

### Residences section — "Ten keys"
**NanoBanana:** `Top-down flat lay of ten golden keys arranged in a circle on black marble, each key subtly engraved with a different crypto logo (Bitcoin, Ethereum, Solana, BNB, XRP, Cardano, Dogecoin, Litecoin, Chainlink, Polygon), dramatic side lighting, ultra-realistic, 16:9.`
**Seedance:** Slow clockwise rotation, light glints moving across each key, seamless loop.

### Investment section — "Coins to key"
**NanoBanana:** `A single elegant gold house key resting on a bed of stacked Bitcoin and Ethereum coins, shallow depth of field, warm luxury lighting, 16:9, 4K.`
**Seedance:** Dolly-in slowly, coins shimmer, key rotates 10°, dolly back out.

### Features section — "Vault opens"
**NanoBanana:** `A modern cold-storage vault room inside a luxury villa, brushed steel door slightly ajar, warm gold interior light spilling out, marble floor, 16:9.`
**Seedance:** Door opens slowly, light washes across the floor, door closes again (loop).

---

## Iterate like the video shows

After Claude Code builds the first pass, grab a screenshot of a design you like from [dribbble.com](https://dribbble.com) or [awwwards.com](https://awwwards.com) (search "luxury real estate" or "web3 landing page"), drag it into Claude Code and say:

```
Make everything below the hero feel more like this reference. Keep the blockchain-gold accent and the Fraunces serif.
```

Claude Code will redesign around the reference.

---

## Deploy (exactly as in the video)

1. In Claude Code terminal:
   ```
   Push this codebase to a new private GitHub repo called "blockchain-estate-ahmedxm". My GitHub email is princehaifan007@gmail.com. Sign me in if needed.
   ```
2. Go to **vercel.com** → sign in with the same GitHub account.
3. **Add New → Project → Import** the `blockchain-estate-ahmedxm` repo → **Deploy**.
4. Vercel gives you a live domain in ~30 seconds.
5. Any future change in Claude Code → push → Vercel auto-redeploys.

---

## Money-saving tips from the video

- Use the **$20/mo Claude subscription** inside Claude Code — not the API. Cheaper.
- Generate Seedance at **10 seconds, 720p** first (≈410 credits). Only upgrade to 1080p once you love the shot.
- Use NanoBanana 2 **16:9** so the aspect ratio matches your Seedance output and your website hero.
- Always upload the **same image to Frame 1 and Frame 10** for seamless loops.
- Keep all crypto-payment API keys, wallet private keys, and secrets in a `.env` file and make sure `.env` is in `.gitignore` **before** you push to GitHub.

---

You now have the exact same workflow the YouTuber used — applied end-to-end to Blockchain Estate.
