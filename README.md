# Driftwood Kiosk

A World mod (`"scope": "world"`) that adds a building of its own model: a
thatched beach kiosk a player places in the map editor. Anchovy keeps it from
8 a.m. to 8 p.m. and sells a cup of tea (50 Bells) and a coconut (600 Bells).

- `model/kiosk.acm` is the outside, made from the glTF model
  `source/kiosk.glb` by the playac-mod tool.
- `buildings.json` says where it may stand (six layouts, one spot each), the
  tiles it covers, its doorstep, its room, its keeper and its hours.
- `main.lua` is everything Anchovy says and does, on `keeper_talked`,
  `keeper_answered` and `cmd.sell`.

A building changes the town, so the mod is a World mod, and a friend who
visits needs it too. A player without the mod, or a GameCube, sees plain
ground where it stands.

## In the game

![kiosk](media/kiosk.webp)

The Driftwood Kiosk standing in town: its own model, a thatched roof over plank walls, on an acre of its own.

![room](media/room.webp)

Inside the kiosk's room, Anchovy keeps the counter between 8:00 and 20:00, the building's hours.

![offer](media/offer.webp)

Talking to Anchovy runs the mod's keeper_talked script: a greeting, then a choice of tea for 50 Bells, a coconut for 600 or just looking.

![tea](media/tea.webp)

Tea chosen: cmd.sell takes 50 Bells from the player's funds and Anchovy serves a cup of seaside tea.

[![Play the film](media/film.webp)](media/film.mp4)

The film (click the picture): A walk up to the kiosk and in at its door, then a talk with Anchovy at the counter and a cup of tea bought for 50 Bells.

## The model

The game draws a building's body from an `.acm`, its own model format.
`source/kiosk.glb` is the model as glTF, and `model/kiosk.acm` is the same
model converted by the playac-mod tool, which is the file `buildings.json`
names. The model keeps the rules every building's model keeps: 40 units to a
tile, the door facing south, the origin on the ground at the centre of the
anchor tile, each material's picture a PNG from 8 to 128 pixels a side.

The model and its pictures were written by a program, the example assets
script in the [tools folder](https://github.com/Play-AC-Online/playac-mods/tree/main/tools) of the playac-mods repository, so they can
be made again byte for byte.

## The building

`buildings.json` holds one kind, `kiosk`, so the building's key is
`example.driftwood-kiosk:kiosk`. A town keeps the building by that key.

- `body` names the model and its `collision`: the six tiles it covers and the
  doorstep in front of the door.
- `layouts` are the six places in an acre it may stand. The map editor's
  Buildings tab offers them.
- `hours` open it from 8 to 20. Outside them the door is locked.
- `keeper` puts Anchovy behind the counter, and `interior` is the room: its
  floor and wall pictures in `art/`, two pieces of furniture, the shop music
  and a warm light.
- `map` gives the town map its label and the icon `art/map-icon.png`.
- `handbill` is the notice on the board and the letter the town gets when it
  opens.

## Anchovy's till

`keeper_talked` fires when the player talks to the keeper of any mod's
building, so the script first checks that `e.building` is its own kiosk. It
answers with a line and a question of three choices. `keeper_answered` gives
the choice: 1 is tea, 2 a coconut, 3 or 0 (B pressed) just looking.

`cmd.sell` takes the Bells. Tea is a service, so it has a price and no item.
The coconut is an item, which may not sell below what Nook would pay for it.
When the sale fails, the code says why: `command-cannot-pay` when the player
is short of Bells, `command-no-room` when the pockets are full.

## Install

Download its ZIP from the
[cookbook](https://playaconline.com/modding/cookbook/), or from this
repository's release. In Play AC Online open **Settings**, then **Mods**, and
add the file under **Install from a file**. Then open the map editor's
Buildings tab, place the Driftwood Kiosk in an acre, and play the town.

## Make your own

This repository is one mod, laid out the way the GitHub import wants it:
`mod.json` at the top, and a tag named for the version in `mod.json`.

1. Copy the repository to your own account.
2. Change `"id"` in `mod.json` to your own, like `yourname.driftwood-kiosk`,
   and `KIOSK` in `main.lua` to match. Ids that start with `example.` are kept
   for these examples, so the import refuses them.
3. To change the model, export your `.glb` as `model/kiosk.glb` and delete
   `model/kiosk.acm`: `playac-mod check` and `playac-mod pack` convert it, and
   the ZIP holds the `.acm`. The GitHub import does not convert a `.glb`, so
   before you import, put the `.acm` from that ZIP back in `model/` and move
   the `.glb` to `source/`.
4. Tag the commit with the version, like `v1.0.0`.
5. Push the commit and the tag. Then, in the game, open **Settings**, then
   **Mods**, and scroll to **Share a mod**. Sign in, answer the age question
   and accept the mod rules the first time, and type the code from your
   authenticator app. **Import from GitHub** shows under the upload form once
   the code is accepted. Paste `github.com/<you>/<repository>@v1.0.0` there
   and choose **Import**.

Never rename the kind (`kiosk`) once a town holds it: a town keeps the
building by its key.

The modding guide is at [playaconline.com/modding](https://playaconline.com/modding/),
and every building field is in its
[buildings guide](https://playaconline.com/modding/guides/buildings/).

`media/` holds the pictures and the film the cookbook shows, with their
captions in `media/media.json`. `.playac/screenshots/` holds the listing's
screenshots.

What goes in the mod's ZIP is decided by the pack rule, the same for
`playac-mod pack` and the GitHub import:

- Left out: this repository's own files. Those are this `README.md`,
  `CHANGELOG.md` (it is sent beside the ZIP as the listing's changelog),
  `LICENSE`, the whole `media/` folder with its pictures, film and
  `media.json`, the `source/` folder with the `.glb`, and the screenshots
  (`.playac` starts with a dot). The game ignores the same files in any ZIP.
- Kept: every other `.json`, `.lua`, `.png` and `.acm` file.

## License

MIT, see [LICENSE](LICENSE).
