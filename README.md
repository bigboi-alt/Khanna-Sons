# Khanna & Sons — Premium Suit Website

Kingsman-grade Next.js suit company site with scroll-driven video frame scrubbing.

## Getting Started

```bash
npm install
npm run dev
```

---

## 🎬 Adding Your Wardrobe Video (THE MAIN THING)

The whole magic is in the video frame scrubbing. Here's exactly how to set it up:

### Step 1 — Record or find your wardrobe video
You need a video clip of a **wardrobe/armoire opening** — ideally:
- 3–8 seconds long
- Filmed in good lighting (dark/moody preferred)
- Shows: fully closed → slowly opening → fully open
- Resolution: 1920×1080 or higher

Free sources:
- [Pexels](https://pexels.com) — search "wardrobe opening"
- [Pixabay](https://pixabay.com) — "cabinet open"
- Or film your own!

### Step 2 — Optimise with ezgif or ffmpeg

**Option A — ezgif.com:**
1. Go to [ezgif.com/video-to-gif](https://ezgif.com/video-to-gif)
2. Upload your clip → convert → download GIF
3. Then use [ezgif.com/gif-to-mp4](https://ezgif.com/gif-to-mp4) to get MP4

**Option B — ffmpeg (recommended, best quality):**
```bash
# Trim to key moment (e.g. first 6 seconds)
ffmpeg -i input.mp4 -t 6 -vcodec libx264 -crf 20 -preset slow -vf "scale=1920:-2" wardrobe.mp4

# Also create WebM for Firefox
ffmpeg -i wardrobe.mp4 -vcodec libvpx-vp9 -crf 30 -b:v 0 wardrobe.webm
```

### Step 3 — Place the file
```
/public/
  videos/
    wardrobe.mp4    ← required
    wardrobe.webm   ← optional but recommended
```

### Step 4 — That's it!
The `VideoScrubber` component automatically:
- Loads the video (hidden `<video>` element)
- On scroll, calculates progress through the sticky section
- Sets `video.currentTime` = `progress × duration`
- Lerp-smooths between frames at 60fps via `requestAnimationFrame`
- Draws each frame to a `<canvas>` element

**If no video is found**, it automatically falls back to the CSS 3D wardrobe door animation.

---

## Project Structure

```
/
├── app/
│   ├── layout.js          # Root layout, fonts
│   ├── page.js            # Main page, orchestrates sections
│   └── globals.css        # Design tokens, animations, global styles
│
├── components/
│   ├── Navbar/
│   │   └── index.jsx      # Fixed nav, fades in after wardrobe opens
│   ├── VideoScrubber/
│   │   └── index.jsx      # Frame scrubbing + CSS fallback + overlay text
│   ├── SuitCollection/
│   │   ├── index.jsx      # Maps over suits data
│   │   └── SuitCard.jsx   # Individual suit section (full viewport)
│   ├── Footer/
│   │   └── index.jsx      # Consultation CTA + locations
│   └── CustomCursor.jsx   # Gold custom cursor with ring
│
├── hooks/
│   ├── useScrollProgress.js   # Scroll utilities (progress, scrollY, inView)
│   └── useVideoScrub.js       # Core video frame scrubbing logic
│
├── data/
│   └── suits.js           # All suit data (name, colors, fabric, price etc.)
│
└── public/
    └── videos/
        └── wardrobe.mp4   ← PUT YOUR VIDEO HERE
```

---

## Customisation

### Suits
Edit `/data/suits.js` — each suit has:
- `bg` — background hex colour
- `accent` — highlight/gold colour per suit
- `fabric`, `origin`, `weight`, `lining` — specs
- `price`, `tag` — pricing display

### Scroll speed
In `VideoScrubber/index.jsx`, the scroll section height is `600vh` — increase this to make the video scrub slower (more scroll = each frame lasts longer).

### Lerp smoothness
In `hooks/useVideoScrub.js`, change the lerp factor `0.12`:
- Lower (e.g. `0.05`) = smoother but laggy
- Higher (e.g. `0.25`) = snappier but less smooth

---

## Tech Stack

- **Next.js 14** (App Router)
- **React 18**
- **Canvas API** — frame rendering
- **requestAnimationFrame** — smooth lerp loop
- **Tailwind CSS** — utility classes
- **No video player library needed** — all native APIs
