# Beech Tree Management

Run a 200-floor megablock at night in the rain. Build rooms on the four faces of
the tower, keep the power and water running, look after the people who move in, and
hold the blast doors when raiders come.

**Play it:** <https://testudo-forge-llc.github.io/beech-tree-management/>

It runs in any browser with WebGL. An internet connection is needed to load
three.js.

## How to play

A short tutorial starts with your first tower. To see it again, press **?** and
choose **Play the tutorial**.

- **Build:** tap an empty bay and pick a room. Tap a built room to look inside or
  demolish it for a partial refund.
- **Look around:** drag to turn the tower and climb floors, or use the Turn, Up and
  Down buttons.
- **Open new floors:** fill 5 bays on a floor to open the next.
- **Deal with trouble:** tap an alert or the red banner to see your choices.
- **Pause:** press the pause button or **P**. You can look around while paused, but
  not build, pay or give orders. Leaving the page during a raid or a fire pauses the
  game too.
- **See how the block is doing:** press **?** or the numbers at the top.
- **Start over:** press **New game** twice.

### Rooms

| Room | Base cost | What it does | Uses |
| --- | --- | --- | --- |
| Hab unit | 100 | Houses 8 residents, who pay rent. | 2 power, 2 water |
| Generator | 150 | Makes 12 power. | 0.15 credits a second |
| Water recycler | 150 | Makes 12 water. | 2 power, 0.15 credits a second |
| Shop | 120 | Serves 10 residents and earns more than rent. | 1 power |
| Security post | 200 | Watches over 40 residents, calms unrest and blunts raids. | 1 power, 0.35 credits a second |
| Infirmary | 500 | Treats the sick, slowly. Each new one costs half as much again as the last. | 3 power, 0.8 credits a second |

Every floor up adds 18% of the base cost.

### Unrest, health and power

Keep **Sick** and **Unrest** green at the top of the screen.

| | Green | Yellow | Red |
| --- | --- | --- | --- |
| Unrest | under 40% | from 40% | from 75%, when nobody new moves in |
| Sick | up to 5% of the block | more than 5% | over 12%, when people die |

- **Unrest:** crowding, shortages, shut doors, damage and trading crews push it up,
  and a quarantine adds a little. Security posts and time bring it down. At 90% there
  is a riot: one in ten residents leaves and 15% of your credits are looted.
- **Health:** too little water makes three times as many people sick. One infirmary
  can look after about 117 people.
- **Power:** use more than you make for about a minute and the grid trips, blacking
  out the whole block.
- **Fires and fevers:** a fire guts its room and can spread, so send a crew. A fever
  climbs from floor to floor until you quarantine it, and infirmaries or medicine
  cure it.

### Raids

Raids start once 20 people live in the block, and grow with it.

Press **LOCK DOWN** in time and nobody gets in while the doors hold.

- **Rammers** wear the doors down and can break them at 0%, so repair them after a
  raid.
- **Climbers** go for the windows. Shut doors keep them out too: they wear the doors
  but can't break them.
- **A toll gang** blocks the street until it is paid, bored or driven off.

Turrets fire on raiders in the street, with visible bullets and blood when they hit.
Guards drive raiders off. Any who get in wreck rooms, generators first, and may take
people from the habs. You can pay for them or send a rescue.

Don't leave the doors shut for long. Nobody moves in, unrest builds, and after 20
seconds deliveries stop and the shops start to run dry.

### People and crews

- **People:** once 12 people live in the block, some introduce themselves and ask for
  things. Help the same person three times and the whole block gains something for
  good.
- **Crews:** once 50 people live there, crews ask to trade goods out of a hab. They
  pay well, but some deals go bad and leave you with a debt to settle.
- **Milestones:** optional goals that unlock new colors for the tower's edge lights.

### How a block is lost

- Three riots within four minutes.
- Running out of credits after two bailouts from the city.
- Everyone leaving, once 20 people have lived there.

You always get a warning first.

## Saves

The game saves every five seconds, on every action, and when you leave the page. The
tower is stored in the browser's `localStorage` under the key `beechtree.v1`. Edge
light colors, tutorial progress and the sound setting have their own keys, which
also start with `beechtree.`.

Saves stay in that browser, at that web address: they do not move between devices,
and clearing site data erases them.

## Development

The whole game is [`index.html`](index.html), in plain JavaScript with no build
step. To run it locally:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Add `#speed` to the address to show frames a
second.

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
