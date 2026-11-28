# Known issues in this alpha

This is the list of things we already know about. You don't need to report these. If you find something that isn't here, please do report it (see [QUICKSTART](QUICKSTART.md), "Reporting a problem").

## Not built yet

These are planned but missing from this alpha:

- **A rebuilt power info view.** The Power tab and the hover card work, but they are a first version. We expect to redo which numbers they show and where.
- **A full Incarnate picker.** Today the grid has an Incarnates row with a simple dropdown for each slot. The planned picker, with all tiers and a summary of what each power gives, is not there.
- **A full accolades checklist.** Today you can switch accolades on and off in a plain list (the **Edit...** button on the Accolades row) or use the preset button. A list that shows each accolade's effect is planned.
- **DPS and proc tools.** No damage-per-second view, no proc chance helper, no endurance balance tool.
- **Graphs.** No charts of defence, resistance or damage.
- **Export to Mids.** You can open Mids builds, but you can't save a build back to a Mids file, and there is no side-by-side comparison with Mids.
- **The optimizer.** No automatic slotting or "best build" search.
- **A data editor.** You can't edit powers, sets or enhancements in the app.

## Built but still changing

- **The look and layout.** Colours, spacing, which panels sit where, and how the panels are named are all being reworked from tester feedback. Tell us what bothers you.
- **The numbers.** Totals, power details and set bonuses work, but we are still checking them against Mids and the game. Some will be wrong. A wrong number is exactly what we want you to report. Say what you expected and where you got it from.
- **Your saved files.** We try to keep builds from older drops opening in newer ones. If a new drop can't open one, that is a bug. Keep a copy of important builds.

## Data

- The game data is converted from the Mids Reborn Homecoming database, version 2026.5.1337, from May 2026.
- Game changes after May 2026 are not in it. New powers, sets and rebalanced numbers are missing, and some numbers may be off where the game has changed since then.
- Some numbers differ from Mids on purpose, because VVS Advantage fixes known Mids calculation problems. [FOR-MIDS-USERS](FOR-MIDS-USERS.md) names the most noticeable ones.

## Platforms

- **Windows** is the main platform. Expect a SmartScreen warning the first time you run each drop (More info, then Run anyway). The app isn't code-signed yet.
- **macOS** builds have not been run on a Mac before the alpha. The first launch may fail in ways we haven't seen. The app isn't signed or notarised, so macOS shows a warning and you do the Terminal steps in [QUICKSTART](QUICKSTART.md). Icons are plain squares on a Mac, because the game art comes from a Mids install and Mids doesn't run there.
- **Linux** (and Windows with WSL) is untested and optional.
- There is no installer and no auto-update. Each drop is a new download.

## Please report anyway

Report these even if they seem small:

- Crashes and freezes. Include the crash file from **Help**, **Open log folder**.
- Numbers that don't match Mids or the game.
- Anything that confuses you: a button you can't find, a word you don't understand, a step where you got stuck.
- Mids builds that import badly.
- Ideas for how it should work.

Use **Help**, **Report a bug...** if you have a GitHub account. If you don't, send the text from **Help**, **About VVS Advantage**, **Copy details** to Tower, with the build file and a screenshot.
