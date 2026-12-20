# ASCII_Seasons

A cozy, glowing ASCII night scene. A knight in armor sits on a rope swing
under an old tree, a lantern hanging beside him, while the seasons turn.

Everything is drawn as text characters on a grid, then put on a canvas with a
soft bloom, so it glows like an old terminal.

## Run it

It is a single file with no build step and no dependencies.

- Double-click `index.html`, or open it in any modern browser.
- To serve it instead: `python -m http.server` in this folder, then open
  <http://localhost:8000>.

## Controls

| Key / button        | What it does                                      |
| ------------------- | ------------------------------------------------- |
| `T` / **tree**      | The old tree on the open field                    |
| `W` / **waterfall** | A rocky waterfall with a pool, tree on the bank   |
| `1`-`4`             | Winter, spring, summer, fall                      |
| `←` `→`             | Previous / next season                            |
| `Space` / **auto**  | Cycle the seasons on their own (every 20 s)       |
| Click anywhere      | Give the knight's swing a push                    |

You can also start on a given scene and season from the address:
`index.html#waterfall-winter`, `index.html#tree-spring`, and so on.

## The seasons

Each season changes the sky, the moon, the tree, the ground, the particles,
and the knight's colors and outfit. Switching seasons blends everything
over about three seconds.

- **Winter**: a full moon and falling snow that piles up. The tree is bare
  with snow on its branches. The knight's steel armor gets a red knitted
  scarf, snow on his helm, and breath puffs in the cold. A snowman shows up,
  and in the waterfall scene the falls and the pool partly freeze.
- **Spring**: a pink twilight and a cherry-blossom canopy shedding petals.
  There's grass with flowers, and flowers wound around the swing ropes.
  The knight wears a green tabard, a flower crown, and a pink plume.
- **Summer**: a deep teal night with the Milky Way, a full green canopy,
  tall grass, and fireflies. A bluebird sits on the knight's helm.
- **Fall**: a harvest moon and a golden canopy whose leaves fall and pile up
  on the ground, or drift on the pool. The knight's bronze armor comes with
  a crimson tabard and an orange scarf.

## The waterfall scene

A cliff made of shaded boulders, mossy in the green months and snowy in
winter. The falls pour into a pool that reflects what's above it, with
ripples, foam, spray, and mist. On the far bank a smaller version of the
tree faces the water, so the knight swings out over the pool.

## How it works

- `index.html` holds all the code: plain JavaScript with no libraries.
- Each frame fills a character grid (one char and color per cell), layer by
  layer: sky, hills, cliff, water, ground, tree, props, knight, particles,
  and light.
- The glyphs are drawn once into masks at startup. Each frame stamps those
  masks straight into an image buffer, which is much faster than calling
  `fillText` for every character.
- Two blurred, downscaled copies of the frame are added on top for the glow.
- Every season is a set of numbers (palettes, amounts, rates) in `SEASONS`.
  A season change interpolates between two sets, and the knight's outfit
  is a small overlay on his sprite (`KNIGHT`, `OVL`).

Inspired by the ASCII ginkgo-tree animation by leo.code.art.
