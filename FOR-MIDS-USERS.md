# VVS Advantage for Mids users

You know Mids Reborn. This page tells you what you will recognise, what is different, and what to try first. For installing, see [QUICKSTART](QUICKSTART.md). For what is missing, see [KNOWN-ISSUES](KNOWN-ISSUES.md).

## What's the same

The data comes from Mids Reborn's Homecoming database (version 2026.5.1337, May 2026), so archetypes, powersets, powers, enhancements and sets are the ones you know. The calculations follow the same game rules.

## What's different: the window

- **Top bar and menus.** File, Edit, Build, View, Data and Help. The data version and your data packs show at the right of the menu bar.
- **Header row.** The build name, then Archetype, Origin and Alignment, then the slot mode (Respec or Leveling). A red error badge and a data flag also live here.
- **Build tabs.** Under the header you get one tab per build in the file: your main build plus any alternate builds. The **+** button adds one. The **Build** menu has New build, Copy build, Rename build and Delete build.
- **Left: the powerset panel.** Pick your primary, secondary, pools and epic powerset in dropdowns. Below each is the list of its powers. A click picks a power at the lowest empty place that is allowed.
- **Middle: the build grid.** Your picked powers in level order, each with its slots as small squares. A **( + )** button adds a slot. Under the powers you get the Inherent powers, an Incarnates row and an Accolades row.
- **Right, top: Totals.** Your build's numbers in groups you can fold up.
- **Right, below Totals: tabs.**
  - **Power**: the details of the power you point at, with columns Base, Enhanced, After ED and Final.
  - **Set bonuses**: the set bonuses you get. Warnings at the top of the tab tell you when a bonus is not counted (more than five copies of the same bonus).
  - **Breakdown**: where a number comes from, line by line.
- **Bottom: tabs.** Problems, Report, Notes and Data changes. This panel is hidden at first. The red error badge, **View**, **Bottom dock**, or F8 (next problem) show it.
- **Picker.** Slot an enhancement and a picker opens. It has filters (Set IO, Common IO, SO / DO / TO, ATO, Winter, Special, Procs, Uniques), a find box, level and boost controls, and an "If slotted" preview. Click a piece to slot it and move on to the next empty slot.
- **Hover card.** Hold the mouse over a power to see a card with its details.
- **Pin and compare.** In the Power tab, **Pin** keeps one power on screen while you look at others. **Snapshot** remembers a power's current slotting and numbers, so you can compare them with your next edits. **Clear snapshot** drops it.

## The Mids-style mouse scheme

VVS Advantage has its own mouse scheme, and a second one that follows Mids.

To switch: open **Settings** (File menu, or the app menu on a Mac), go to **Interaction**, and set **Mouse scheme** to **Mids-style**. It applies at once.

| What you do | VVS (default) | Mids-style |
| --- | --- | --- |
| Left-click a power's name | Pick or change the power | Add a slot |
| Shift + left-click a power | Add a slot | Pick or change the power |
| Left-click a slot | Slot an enhancement | Slot an enhancement |
| Right-click a slot | Context menu | Slot an enhancement |
| Ctrl + right-click a slot | Context menu | Context menu |
| Middle-click a slot | Nothing | Repeat the last enhancement |
| Right-click a power | Context menu | Context menu |
| Shift + right-click a power | Nothing | Swap slotting with another build |
| Ctrl + left-click a slot | Select it | Select it |

## Opening Mids builds

VVS Advantage reads Mids build files: `.mbd` and `.mxd`.

- **One file:** choose **File**, then **Import Mids build...** (Ctrl+I), or drag the file onto the window.
- **A whole folder:** choose **File**, then **Import Mids folder...**.

The import never changes your original file. The result opens as a new build that isn't saved yet, so use **Save as...** to keep it as a VVS build (`.vvsbuild.json`).

If something in the Mids build can't be matched to the current data, VVS Advantage doesn't hide it. The **Report** tab opens at the bottom. It lists every change, sorted by kind: repaired, renamed, replacement, unmatched and dropped. Each line says where in the build it is. The **Problems** tab lists anything that is wrong in the build (the **Show problems** button jumps there). You can save the report or copy it as Markdown. Please look over an imported build once. Games change names over time, and the report is how you can tell what moved.

Going back is not possible yet: you can't export a build to a Mids file.

## Icons

VVS Advantage doesn't ship any game art. It reads the icons from a Mids Reborn install on the same computer.

- **Windows with Mids installed:** it usually finds Mids on its own. Nothing to do.
- **Somewhere else:** open **Settings**, go to **Icons**, and set **Mids folder** to your Mids folder (or its `Assets` folder). The setting's note then tells you how many icons were found.
- **Show icons** in the same place turns icons off if you prefer.

Without a Mids install, every icon is a plain coloured square with letters in it. This is how it looks on a Mac. The app works the same, just less pretty. If you have a copy of Mids' `Assets` folder from a PC, you can copy it to the Mac and point **Mids folder** at it.

## Numbers that differ from Mids on purpose

Mids has a few known calculation problems. Where we know of one, VVS Advantage does it the way the game does and not the way Mids does. If a number differs from Mids, that may be why, so check the Breakdown tab first. The three most noticeable:

- **Chance effects.** Mids counts any effect with a chance (a proc, or a power that triggers sometimes) at full value in the totals. VVS Advantage counts only effects that always happen. Chance effects are shown as separate "chance" lines.
- **Enhancement diminishing returns on debuffs.** Mids picks the diminishing-returns curve from the stat alone, so some debuff aspects get the wrong curve. VVS Advantage uses the curve the data gives for the aspect, as the game does.
- **Damage buff.** Mids shows one "damage buff" number chosen by a min, max and average rule. VVS Advantage shows a value for each damage type.

If a number looks wrong and it isn't one of these, please report it: use **Help**, **Report a bug...** and include the build file and what you expected (a Mids number or an in-game number).

## Not built yet

Several things you use in Mids are not in this alpha. [KNOWN-ISSUES](KNOWN-ISSUES.md) has the list.
