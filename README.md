# The Timeline 🐸

A pixel-art memory timeline for GitHub Pages, built around the original Froggy, lily-pad, lotus, pond, and pixel-heart reunion artwork.

## Files

- `index.html` — the complete website. The 11 memories are also embedded in the page as a fallback.
- `memories.json` — the same 11 memories, loaded by the page when hosted beside `index.html`.

## Timeline structure

- 11 memories, sorted chronologically from 1 October 2024 through 17 December 2026.
- 22 lily-pad stops: an ordinary travel pad, then a memory pad, repeated for each memory.
- Pad positions are randomized into a winding left-right route each time the layout is rebuilt. Memory order remains chronological.
- The final memory, **The Ask**, has a YES-only interaction. The next part of the journey is locked until YES is clicked.
- Froggy then reaches Jumper and the original full-screen pixel-heart reunion plays.

## Publish with GitHub Pages

1. Upload `index.html` and `memories.json` to the root of your GitHub repository.
2. If you have photos, add a `photos` folder and use paths such as `photos/our-day.jpg` in a memory.
3. In GitHub, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select your `main` branch and `/ (root)`, then save.

## Editing memories

Use **Add a leap** to add a memory, or open an ordinary memory pad and choose **Edit this leap**. Dates are used to sort memories chronologically. A date display override is available for entries with multiple dates, such as **The Birthdays**.

Changes are saved in the browser where they were made. To publish those changes for everyone:

1. Click **Download memories.json** on the website.
2. Replace the repository's existing `memories.json` with the downloaded file.
3. Commit and push the change to GitHub.

The site is static and does not require a server, build step, framework, or package installation. The Pixelify Sans font is loaded from Google Fonts; if it is unavailable, the page falls back to a monospace font.
