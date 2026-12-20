# Birthday site — for Meera

| File | What it is |
|---|---|
| `index.html` | the site as she should get it — locked until midnight |
| `preview.html` | same code with a "preview it now" button on the lock screen |
| `tum-se-hi.mp3` | the song; must sit next to the HTML with this exact name |
| `preview.jpg` | WhatsApp link preview image (1200x630) |

## Before you send

1. Open `preview.html` to review; `index.html` is the one you share.
2. Delete the `<footer>` line near the end of `index.html` — it shows a build stamp.
3. `og:image` must be a full `https://` address once hosted, not `preview.jpg`.
4. Add photos: each `CONFIG.timeline` entry has `src: ""` — set `src: "photos/one.jpg"`.
5. Swap the placeholders in `CONFIG` (names, reasons, memories, songs, confessions,
   promises, letter, coupons).

## Lock

`CONFIG.unlockAt` is `2026-12-24T00:00:00+05:30`. Add `?preview` to bypass it.

## Hosting

The microphone needs `https://`. Netlify Drop or Vercel take this folder as-is.
GitHub Pages needs a public repo on a free plan.
