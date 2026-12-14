# TileSmith

TileSmith is a browser-based, Mario Maker-style 2D platformer course editor and play-test game. It uses plain HTML, CSS, and JavaScript; no build step or package installation is required.

## Run locally

Open `index.html` in a modern browser. Courses and the course library are stored in that browser's local storage.

## Play online

The intended GitHub Pages URL is:

https://cherrislime.github.io/TileSmith/

The page is available only after GitHub Pages is enabled and the Actions deployment succeeds. Check the repository's Actions tab for the latest deployment status.

## Editor features

- Paint, erase, flood-fill, pick existing tiles, and stamp rectangular areas.
- Course lengths: 60, 100, or 160 columns.
- Day, dusk, and night backgrounds.
- Check course for a Start marker and Goal flag.
- Save up to eight named courses in the local course library.
- Export and import share codes to move courses between browsers.

## Tiles and objects

- Terrain: Ground, Brick, Surprise Block, Steel, Plank, and Crumble.
- Hazards and pickups: Spikes, Water, Coin, Spring, and Mushroom power-up.
- Course objects: Start, Goal, and Checkpoint.
- Enemies: Slime, Bat, and Turtle.

## Controls

- Move: A/D or Left/Right arrows.
- Jump: W, Up, or Space.
- Run: Shift or X.
- Restart play-test: R.
- Return to editor: Escape.
- Scroll the editor: A/D, arrow keys, the slider, or Shift + mouse wheel.
- Right-click or choose Erase to remove tiles.

## Publish with GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the repository root when a commit is pushed to `main`. In repository Settings → Pages, choose GitHub Actions as the deployment source if it is not already configured.
