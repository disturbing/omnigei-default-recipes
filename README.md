# Omnigei default recipes

38 materials and 6 worlds for the game engine Omnigei, written as recipes: small text files with numbers and colours. The engine computes the pictures and the land from them. No photograph and no scan is in here.

**The engine isn't public yet. So you can read these recipes now, but you can't run them yet.** The commands below are those of the engine.

![Six islands: a high valley, fjords and red rocks in a realistic look, and peaks, a lagoon and mesas in a painted one](pictures/readme/worlds.jpg)

## What is in it

| | Realistic | Painted |
| --- | --- | --- |
| Materials | [27](materials/realistic/): soils, gravel, sand, mud, grass, rock, walls, roofs, wood and metal | [11](materials/painted/): a storybook version of ground, rock, brick, roof and wood |
| Worlds of 2 by 2 km | [High valley](worlds/realistic/high_valley.json), [fjords](worlds/realistic/fjords.json), [red rocks](worlds/realistic/red_rocks.json) | [Peaks](worlds/painted/peaks.json), [lagoon](worlds/painted/lagoon.json), [mesas](worlds/painted/mesas.json) |

In the painted worlds some grounds, such as moss and mud, are still the engine's own. Props and sprites will come. The engine can't make them from recipes yet.

![All realistic materials, each from above, on a ball and as a wide ground](pictures/readme/realistic.jpg)

![All painted materials](pictures/readme/painted.jpg)

The folder `realistic` or `painted` is the group of a recipe and a part of its name: `realistic/soil`.

## Use it

Make a pack of your own and add this one:

```sh
omnigei order new my_recipes
cd my_recipes
omnigei order add github:disturbing/omnigei-default-recipes@v1
```

Your `pack.json` now names this pack `default`, with the exact commit. It stays the same until you add another version.

## Change a material

Don't edit the ones here. Say in your pack what yours is like, and only what differs. This is `materials/wet_soil.json`:

```json
{"like": "default:realistic/soil", "set": {"damp": 200, "gravel": 60}, "colours": ["2b1e14"]}
```

| Key | What it says |
| --- | --- |
| `like` | The material that this one begins with |
| `family` | Or one of the [families](families/) that compute a kind of material. The first lines of each name its sliders and colours |
| `pictures` | Or your own pictures, as in [`painted/flower_meadow`](materials/painted/flower_meadow.json) |
| `set` | The family's sliders, 0 to 255 |
| `colours` | In the order of the family's line `colours`. A shorter list changes only the first ones |
| `seed`, `tile` | Another patch of the same kind, and how many metres it covers |

Then let the engine check it, and draw all your materials into `sheet.png`:

```sh
omnigei order test
omnigei order show
```

A mistake names the file, the line and what is allowed.

## Change a world

Copy one from [`worlds/`](worlds/) into the `worlds` folder of your pack and write `default:` before the names of its materials.

| Key | What it says |
| --- | --- |
| `look` | Whose plants, stones and light it begins with: `island`, `alps`, `canyon`, `isles` or `storybook` |
| `seed` | Another number gives another land of the same kind |
| `materials` | What lies on each ground, such as `"cliff": "default:realistic/mossy_cliff"` |
| `ground` | A colour or size for one ground: `{"sand": {"tint": [1.1, 1, 0.9], "metres": 4}}` |
| `world` | The land: `snow`, `island`, `hills`, `ranges`, `rocks`, `regions` and `climate`, in metres, degrees and percent |
| `title`, `start`, `sun`, `haze` | Its name, the hour it begins at, the sun's way and the haze |

`omnigei order test` reads a world with the same code that makes the land. Then build it:

```sh
omnigei order my_world ../my_world --art FOLDER
```

`omnigei order` also takes a world of this pack as it is, such as `default:painted/lagoon`. It needs a checkout of the engine. Worlds with the look `storybook` need no `--art`. The others take their trees and stones from that folder, since no recipe makes those yet, and the engine says how to get it.

## Mix worlds in a menu

A menu takes a world and swaps what lies on its grounds, without a copy of it. This is `menus/real_rock.json`:

```json
{"world": "default:painted/peaks",
 "swap": {"materials": {"cliff": "default:realistic/grey_cliff", "snow": "default:realistic/snow"}}}
```

`cook` takes its name too. Another pack can be used in the same menu, so you can mix the work of several people.

The trees, plants and stones in the pictures aren't in this pack. [SOURCES.md](SOURCES.md) says where they are from.

## Publish your own

A pack is a public GitHub repository of its own, with a `LICENSE` and a tag such as `v1`. It is data only: no program, script or link may be in it, and the engine refuses a pack that has one. Say in `SOURCES.md` where pictures are from that you didn't make.

## License

[MIT](LICENSE). Use the recipes for anything, also in games that you sell.
