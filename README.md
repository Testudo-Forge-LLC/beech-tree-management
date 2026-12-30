# Beech Tree Management

Run a 200-floor megablock at night in the rain. Build rooms on the four faces of
the tower, keep the power and water running, treat the sick, and lock the blast
doors when raiders come.

**Play it:** <https://testudo-forge-llc.github.io/beech-tree-management/>

It runs in any browser with WebGL. An internet connection is needed to load
three.js.

## How to play

- **Build:** tap an empty bay and pick a room. Tap a built room to demolish it for
  a partial refund.
- **Look around:** drag to turn the tower and climb floors, scroll to climb, or use
  the Turn, Up and Down buttons.
- **Open new floors:** each floor unlocks once the one below it has 5 rooms.
- **Survive raids:** raiders start coming once you have 20 residents. Press
  **LOCK DOWN** before the countdown ends. While the doors are shut nobody new
  moves in, shops earn half, and unrest builds, so open up again afterwards.
- **Start over:** press **New game** twice.

| Room | Base cost | What it does |
| --- | --- | --- |
| Hab unit | 100 | Houses 8 residents. Uses 2 power and 2 water. |
| Generator | 150 | Makes 12 power. |
| Water recycler | 150 | Makes 12 water. Uses 2 power. |
| Shop | 120 | Earns credits from residents. Uses 1 power. |
| Security post | 200 | Calms unrest and blunts raids. Uses 1 power. |
| Infirmary | 500 | Treats the sick, slowly. Uses 3 power. Each one costs 4 times the last. |

Costs rise by 5% of the base for each floor you climb.

## Saves

The game saves every second to the browser's `localStorage`, under the key
`beechtree.v1`. Saves stay in that browser, at that web address: they do not move
between devices, and clearing site data erases them.

## Development

The whole game is [`index.html`](index.html), in plain JavaScript with no build
step. To run it locally:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

To ship a new version, replace `index.html` and push to `main`. Keep the
`beechtree.v1` key and its data format compatible, or players lose their saves.

## Deployment

GitHub Pages publishes this repository straight from the `main` branch, so every
push to `main` updates the live game. There is no deploy workflow to maintain. The
empty `.nojekyll` file tells Pages to serve the files as they are.

## Third-party components

These load from public CDNs at run time and are not stored here.

| Component | Loaded from | License |
| --- | --- | --- |
| three.js r128 | cdnjs | MIT |
| three.js r128 bloom and post-processing scripts | jsDelivr | MIT |
| Chakra Petch and IBM Plex Mono | Google Fonts | SIL Open Font License 1.1 |

## License

Beech Tree Management is a product of **Testudo Forge LLC**
(<https://testudoforge.com/>). Proprietary, all rights reserved. See
[`LICENSE`](LICENSE).
