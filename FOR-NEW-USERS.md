# VVS Advantage for new users

You don't need to know Mids or any other build planner. This guide walks you through making a character, then explains each part of the window. To install the app, see [QUICKSTART](QUICKSTART.md). If something seems to be missing, see [KNOWN-ISSUES](KNOWN-ISSUES.md).

## Build a character from scratch

1. Open the app and choose **File**, then **New**. You get a new build. It may start with the archetype and powersets you used last. Change them in the next steps.
2. In the header row at the top, choose your **Archetype** (for example Blaster) and **Origin** (for example Science). Origin mostly matters for which basic enhancements you can use.
3. In the left panel, choose a **Primary** powerset (your main attacks or abilities) and a **Secondary** powerset. Changing the archetype changes which ones you can choose.
4. Optionally pick **Pool** powersets (travel powers, Fighting, Leadership and so on) and an **Epic** powerset. Choosing "—" removes one.
5. Pick powers. In the left panel, click a power in the list to pick it. It lands at the lowest level where it is allowed. Powers you can't take yet are shown as not yet available. Click a picked power again to remove it. The grid in the middle shows your picks in level order.
6. Choose the **slot mode** in the header row:
   - **Respec**: all your slots are one pool, and the slot levels are only labels.
   - **Leveling**: slots follow the normal level-up schedule.
7. Add slots. Every power starts with one slot. Click **( + )** next to a power to give it another. A power can hold six slots. A build only has a limited number of slots to hand out.
8. Slot enhancements. Click a slot square. A picker opens. Choose a type with the filter buttons (Set IO, Common IO, SO / DO / TO and others), click a piece, and it goes into the slot. The picker then moves to the next empty slot, so you can keep clicking. Press Esc to close it.
9. Slot a set. Pick **Set IO**, choose the set, then click its pieces one after another. The picker shows an "If slotted" preview so you can see what a piece adds before you click.
10. Watch the **Totals** (top right) and the **Set bonuses** tab as you go. The red error badge in the header row means something is wrong. Open the **Problems** tab to read it.
11. Save: choose **File**, then **Save** (Ctrl+S). The first time, you choose a name and a place. Build files end in `.vbf` (older builds end in `.vvsbuild.json` and still open). Open it later with **File**, then **Open...** or **Open recent**.

Made a mistake? **Edit**, then **Undo** (Ctrl+Z). **Edit**, then **History...** shows all your changes.

## A tour of the window

**Header row.** The name of the build, then Archetype, Origin and Alignment, and the slot mode. Click the name to rename the build.

**Build tabs.** One tab for each build in your file. See "Alternate builds" below.

**Powerset panel (left).** Where you choose powersets and pick powers. A power's mark shows whether it is picked, available or not yet available. Hover a power to see why.

**Build grid (middle).** Your build as a list. Each row is a power with its slots. Right-click a power or a slot for a menu with more actions: remove, add a slot, switch a power on or off, copy and paste slotting, and others. Under the powers are your inherent powers, an **Incarnates** row and an **Accolades** row.

**Totals (right, top).** Your build's numbers in groups: defence, resistance, recharge, damage and so on. Click a group's name to fold it up.

**Power tab.** Details for the power you point at. The columns show the power's base value, the value with your enhancements, the value after ED, and the final value. **Pin** keeps a power on screen; **Snapshot** lets you compare before and after a change.

**Set bonuses tab.** Each set you have slotted and the bonuses you get from it. A warning at the top of the tab means a bonus is not fully counted (see "rule of five" below).

**Breakdown tab.** Click a number to see where it comes from, piece by piece. This is how you find out why a number is what it is.

**Problems tab (bottom).** Things that are wrong in the build, such as an enhancement that doesn't fit a power. F8 jumps to the next one. The bottom panel is hidden until you open it: use the red badge, **View**, **Bottom dock**, or F8.

**Report, Notes and Data changes (bottom).** Report shows what happened when you imported a build from Mids. Notes is a place to type about your build. Data changes tells you if the game data changed since you saved the build.

## Alternate builds

A file can hold more than one build, for example one for solo play and one for a team. Use the **+** button in the build strip, or the **Build** menu: **New build**, **Copy build**, **Rename build** and **Delete build...**. Click a tab to switch. Copy build is the quick way to try a change without losing your first version.

## Glossary

- **ED (enhancement diminishing returns).** Slotting more enhancements of the same kind gives less and less extra. The game cuts the bonus past certain points, so the third or fourth slot of one type adds little.
- **Rule of five.** At most five copies of the same set bonus count. A sixth copy of the same bonus does nothing. The Set bonuses tab warns you when you pass it.
- **Set bonus.** An extra bonus you get for slotting several pieces of the same enhancement set in one power or across your build.
- **IO (Invention Origin).** An enhancement whose strength depends on its own level, not yours. Basic IOs and set IOs are both IOs.
- **SO (Single Origin).** A basic enhancement whose strength depends on your level and its level. DO (Dual Origin) and TO (Training Origin) are weaker versions.
- **Proc.** An enhancement with a chance to do something extra, such as extra damage, when you use the power.
- **PPM (procs per minute).** The way the game works out proc chances today. The chance depends on the power's recharge and cast time, so slow powers are more likely to fire a proc.
- **Incarnate.** Endgame powers in slots such as Alpha, Judgement, Interface, Lore, Destiny and Hybrid. They add to your build once you have unlocked them.
- **Accolade.** A reward for badges that gives a permanent bonus or a power. The Accolades row in the grid lets you say which ones your character has.
- **Alternate build.** A second (or third) build saved in the same file. See above.
- **Archetype.** Your character's class, such as Tanker or Defender.
- **Exemplar.** Playing at a lower level than yours. Set bonuses from pieces above that level can be lost.
