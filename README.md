# ASCII_Seasons

A cozy, glowing ASCII night scene. A knight in dark steel sits in profile
against the trunk of an old tree, one arm over his raised knee and the other
hand on his upright greatsword, eyes glowing behind his visor. His shield
leans on the bark and a lantern burns by his feet while the seasons turn.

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
| `G`                 | Swap the character sizes (see below)              |
| Click anywhere      | A gust of wind that shakes loose leaves and snow  |

You can also start on a given scene and season from the address:
`index.html#waterfall-winter`, `index.html#tree-spring`, and so on.

It's made for a PC screen. On a phone (or any window narrower than 720 px)
the buttons are hidden and it shows just the tree, with the seasons
changing on their own. Tapping still sends a gust of wind.

## The seasons

Each season changes the sky, the moon, the tree, the ground, the particles,
and the knight's colors and outfit. Switching seasons blends everything
over about three seconds.

- **Winter**: a full moon and falling snow that piles up. The tree is bare
  with snow on its branches. Snow settles on the knight's armor,
  his eyes burn ice blue, he wears a red scarf, and his breath rises in little
  clouds. A snowman shows up, and in the waterfall scene the falls and the pool partly freeze.
- **Spring**: a pink twilight and a cherry-blossom canopy shedding petals.
  There's grass full of flowers.
  The knight has a green cape, a pink plume, a crown of blossoms, and a
  flowering vine winding up his sword.
- **Summer**: a deep teal night with the Milky Way, a full green canopy,
  tall grass, and fireflies. The knight has a blue cape and a gold
  plume, and a bluebird rests on the guard of his sword.
- **Fall**: a harvest moon and a golden canopy whose leaves fall and pile up
  on the ground, or drift on the pool. The knight
  has a crimson cape, an orange scarf, ember eyes, and leaves caught in his
  armor.

## The waterfall scene

A cliff made of shaded boulders, mossy in the green months and snowy in
winter. The falls pour into a pool that reflects what's above it, with
ripples, foam, spray, and mist. On the far bank a smaller version of the
tree stands on the bank, with the knight resting on the side facing the
water and his lantern near the edge.

## How it works

- `index.html` holds all the code: plain JavaScript with no libraries.
- Each frame fills a character grid (one char and color per cell), layer by
  layer: sky, hills, cliff, water, ground, tree, grass.
- The knight, his sword and his shield use a different size of character
  from the scene, so they stand out from everything around them. There are
  two looks, swapped with `G`:
  - **big scene** (the default): the scene is folded into characters twice
    the size (each 2x2 block keeps its brightest character), and the knight
    is drawn on top in small characters, in finer detail.
  - **big knight**: the scene in small characters, the knight, sword and
    shield in big ones on top.
  His breath in the cold is drawn in the knight's size of character.
- The glyphs are drawn once into masks at startup. Each frame stamps those
  masks straight into an image buffer, which is much faster than calling
  `fillText` for every character.
- Two blurred, downscaled copies of the frame are added on top for the glow.
- Every season is a set of numbers (palettes, amounts, rates) in `SEASONS`.
  A season change interpolates between two sets, and the knight's outfit
  changes with it.
- The knight is built from shapes (plates, limbs, cloth, blade) that are lit
  and shaded, then turned into characters (`drawKnight`).

Inspired by the ASCII ginkgo-tree animation by leo.code.art.
