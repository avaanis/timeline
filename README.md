# The Timeline

A single-page pixel-art memory timeline. No build step or JavaScript framework is required.

## Run locally

Open `index.html` in a modern browser. Add memories with **Add a memory**. Edits are saved in that browser's local storage.

## Publish with GitHub Pages

1. Upload `index.html` and `memories.json` to the root of your GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your `main` branch and `/ (root)`, then save.
4. After GitHub Pages finishes deploying, open the published site.

## Publish your memories

Memories added in the browser are local to that browser until exported. Click **Export memories** to download an updated `memories.json`, then replace the repository's copy with that file and commit the change. The site reads `memories.json` when it loads.

For photos, add image files to a repository folder such as `photos/` and enter paths such as `photos/your-photo.jpg` in the memory editor. Public GitHub Pages sites are visible to anyone with the URL, so do not publish private information.

## Controls

- Click a lily pad to hop to it and open its memory.
- Use **W/A/S/D** or the arrow keys to hop between stops without opening memories.
- Use the Hop back / Hop forward buttons on touch devices.
- Add, edit, delete, import, and export memories from the page.
- Froggy has a tiny secret: click him three times.
