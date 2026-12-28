# <Game name>: how we build it

Copy this file into your game's root folder and fill in the parts in `<...>`. Every agent reads it first.

<One sentence: what the game is, the engine, and the platforms that matter.>

## The team

The main session is the **producer**: it plans, hands out work, opens every result itself and makes the final call.

| Agent | Owns (only this agent edits it) |
|---|---|
| `level-designer` | `<level layout folder>` |
| `environment-artist` | `<world art and textures folders>` |
| `technical-artist` | `<rendering and lighting folders>` |
| `gameplay-programmer` | `<physics, controls, camera, HUD folders>` |
| `character-animator` | `<character and crowd folders>` |
| `qa-playtester` | nothing, reports only |
| `art-director` | nothing, reports only |

## Order of work

1. **Reference**: real photos of the place or thing, with 5 written facts taken from them.
2. **Greybox**: level-designer. Gate: plays end to end.
3. **Blockout art**: environment-artist, big shapes only. Gate: right from the player's camera.
4. **Art pass**: one zone at a time, then lighting by the technical-artist.
5. **QA**: qa-playtester. Gate: no A bugs, all tests green, frame time within budget.
6. **Critique**: a fresh art-director who has not seen the work. Then another full pass, then critique again.
7. **Producer** opens the final frames, builds, and says what is still weak.

## Rules that stop quality slipping

- One owner per folder. If you need a change in another folder, ask for it in your report.
- Every hand-off names: files changed, tests run, pictures opened, what is still wrong. A claim without a picture or a number is not evidence.
- Compare the same moment before and after. If the new one does not win, throw it out.
- After two failed tweaks, rebuild instead of tweaking a third time.
- Change one thing at a time. Never swap the main character or the whole look without showing the user.
- No commit, push, deploy or paid generation unless the user asks.

## Look

- Place, season, time of day: `<...>`
- Three colours that carry the picture: `<...>`
- What never appears: `<...>`
- Detail sits close to the player. Far things are simple and hazy.
- The player's character is the sharpest and most contrasted thing in the frame.

## Limits

- Frame time: `<for example 16 ms on a named machine>`
- Longest stretch with nothing to do: `<for example 4 seconds>`
- Smallest supported device: `<...>`

## Facts and traps

- Units and axes: `<for example 1 unit = 1 metre, z = forward>`
- Run the game: `<command>`
- Run the tests: `<command>`
- Take pictures of the game: `<command or tool>`
- Reference photos: `<folder>`
- Traps found so far: `<add one line each time something bites you>`

## Words we use

**Greybox** plain playable shapes. **Blockout** big art shapes. **Set dressing** placing props. **Hero asset** seen close, gets the detail. **Modular kit** pieces that snap together. **Tiling** a texture visibly repeating. **LOD** a simpler model far away. **Draw call** one order to the graphics card. **Light bake** bounce light worked out beforehand. **Shimmer** flicker from thin or overlapping surfaces. **Clipping** one thing passing through another. **Regression** something that worked and broke. **Repro** exact steps to see a bug. **Vertical slice** one short stretch at final quality.
