# Rubik’s Cube Solver

A single-page 3D Rubik’s Cube solver that runs entirely in the browser.

- Drag the 3D cube to rotate it
- Pick a color and tap stickers to paint your cube (centers are fixed)
- The app checks that the cube is valid, then finds a solution
- Step through the moves with animation, or use auto-play

Hold your real cube with the **white** center on top and the **green** center facing you (red on the right).

## Run it

Open `index.html` in any modern browser. No build step or server needed.

## Host it free with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be at `https://<your-username>.github.io/<repo-name>/`.

## Credits

The solving engine is [cubejs](https://github.com/ldez/cubejs) (MIT license), an implementation of Kociemba’s two-phase algorithm, bundled inline in `index.html`.
