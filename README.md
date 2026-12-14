# TileSmith

TileSmith is a browser-based, Mario Maker-style 2D platformer level editor and play-test prototype. It is built with plain HTML, CSS, and JavaScript; no build step or package installation is required.

## Play online

After GitHub Pages is enabled and the deployment workflow succeeds, the game is available at:

https://cherrislime.github.io/TileSmith/

## Run locally

Open `index.html` in a modern browser.

## Publish with GitHub Pages

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`. It deploys the repository root whenever a commit is pushed to `main`, and can also be run manually from the Actions tab.

If Pages has not been enabled for the repository yet, open **Settings → Pages** and set the build/deployment source to **GitHub Actions**. The workflow then publishes the static site.

## Controls

- Editor: select a tile and click/drag to paint.
- Right-click: erase a tile.
- Play test: move with A/D or arrow keys; jump with W, Up, or Space.
- Escape: return to the editor; R: restart the play test.

Levels can be saved in the current browser or exported/imported as JSON.
