# Auto Tree Chopping

Lay a "chopping route" of tiles on your island, and the **Auto Tree Chopping** task walks along it by itself, chops the trees on both sides one by one, picks up the wood, and stops at the end of the road. The task finds its way purely by recognizing tile colors, so **placing tiles and trees the way this page shows** is what makes a run go smoothly.

## How one row is laid out

![One row: tree, chop tile, road, chop tile, tree](../../../images/tree-chopping-row-en.svg)

From left to right: **tree → chop tile → road → chop tile → tree**.

- **Road**: the path the character walks, exactly 1 tile wide.
- **Chop tile**: one tan square tile right next to the road. It tells the task "there is a tree to chop here".
- **Tree**: touching the far side of the chop tile, so the tree is exactly 1 tile away from the road.

You can use both sides or just one. Rows without a chop tile are plain road that the task simply walks through.

## Recommended layout

![Recommended layout from above: start, road, chop tiles, trees, corner, end](../../../images/tree-chopping-layout-en.svg)

1. **Start**: stand on the end tile of the route and start the task. No camera setup is needed: the task switches to a top-down view and turns the road to face forward.
2. **Road**: 1 tile wide and unbroken; right-angle turns are fine. It looks for **Gray Square Stone** by default, and you can switch to **Light-Blue Fan Stone** in the options.
3. **Chop tile**: a **Tan Square** tile right next to the road, on either side.
4. **Tree**: on the far side of its chop tile and touching it. When the character steps onto a chop tile, the trunk is what stops it; if the tree is farther away, the character walks past.
5. **Corner**: right angles only. Keep chop tiles away from the corner tile and place them along straight stretches.
6. **End**: just stop laying road; the task ends here by itself.
7. **Spacing**: leave at least 1 empty tile between two chop tiles on the same side. Two touching tiles merge into one patch on screen.

> [!TIP]
> Both tiles are in the build menu. The small icon next to each tile in the task options shows how it looks in the build menu, so you can match it there.

## Common mistakes

![Eight common placement mistakes](../../../images/tree-chopping-mistakes-en.svg)

| No. | Mistake | What happens |
| --- | --- | --- |
| 1 | A strip of grass between the chop tile and the road | The task only uses chop tiles that touch the road, so this tree is never chopped |
| 2 | Road laid 2 tiles wide | Not supported; the road must be 1 tile wide |
| 3 | Road with a fork (T or crossroads) | Not supported; the task may take the wrong way at the fork |
| 4 | Road closed into a loop | There is no end, so the task keeps circling until it hits the 600-step safety limit |
| 5 | Two chop tiles touching on the same side | They merge into one patch on screen, so only one of the trees gets chopped |
| 6 | Tree not touching its chop tile | The character does not stop on the chop tile, walks past, and the axe cannot reach the tree |
| 7 | Same-color tiles or decor beside the road | They are taken for road or chop tiles, so the task may turn into them or swing at empty ground |
| 8 | Starting in the middle of the road | The task walks one way only and skips the other half |

## Other things to watch

- **Use two clearly different tiles**: the road and the chop tiles must differ clearly in color. Do not lay more tiles of the same colors near the route, especially right next to the road.
- **Keep other roads away from corners and the end**: within about 6 tiles to the left or right of a corner or the end, avoid another stretch of road made of the same tile. When tree crowns hide the way ahead, the task looks to both sides for the road and may take that stretch for a hidden corner.
- **Crowns over the road are fine**: the task probes a few steps ahead and turns the camera for a look when needed. A corner hidden under a crown just takes a little longer.
- **Keep furniture and decor off the road**: it blocks the character.
- **Lighting**: Gray Square Stone has only been measured in daylight so far. If the log says no tiles were found at dusk or night, run it in the daytime or use a custom HSV range.

## Before you start

1. Click **Add Task -> Fishing, Cooking & Chopping** at the bottom of the left panel, add **Auto Tree Chopping** to your current tab, and tick it.
2. Expand the `>` options panel and check that **Navigation Path Tile** and **Task-Spot Tile (Chop Marker)** match the tiles you laid.
3. You need an axe among your tools; the task equips it through the `Tab` tool wheel.
4. Put portable food in the quick slot. With **Auto-Eat Food at 0 Stamina** on, the task presses `Z` to eat when the character runs out of strength.
5. In the game, stand on the end tile of the route and click **Start** (or press `F10`).

## What the task does

- Equips the axe, locks the top-down view, and turns the camera so the road faces straight ahead.
- Walks along the road with `W`, nudging left and right to stay in the middle.
- At a chop tile's row it steps onto the tile with `A` / `D`, swings at the tree 3 times, holds `F` to pick up, and steps back onto the road. Chopped spots are remembered and never chopped twice.
- At a right-angle turn it rotates the camera 90° so the road keeps facing forward.
- When the game camera drifts on its own, the task straightens it again.

The task stops when:

- it reaches the end of the route;
- the game shows "联机生机值已耗尽" (multiplayer vitality used up, when chopping on a friend's island);
- the character is out of strength and auto-eat is off, there is no food in the quick slot, or eating repeatedly does not help;
- it reaches the 600-step safety limit;
- you click **Stop** (or press `F11`).

## Options

Expand the `>` panel on the right of **Auto Tree Chopping** to set these options:

| Option | Values | Notes |
| --- | --- | --- |
| **Navigation Path Tile** | `Gray Square Stone (Default)`, `Light-Blue Fan Stone`, `Custom Tile Color Range (HSV)` | The tile the road is made of. For other tiles pick custom and enter an OpenCV HSV range as `H_min-H_max, S_min-S_max, V_min-V_max` (H: 0–179, S/V: 0–255; separate multiple ranges with `;`) |
| **Task-Spot Tile (Chop Marker)** | `Tan Square (Default)`, `Custom Tile Color Range (HSV)` | The tile used for chop spots; custom ranges use the same format |
| **Auto-Eat Food at 0 Stamina** | `Enabled (Recommended)` (default), `Disabled` | Presses `Z` to eat quick-slot food when stamina hits 0 or the character is out of strength; stops safely when no food is set or it runs out |

## Troubleshooting

- **The log says no tiles were found under or around the character**: stand on a tile at one end of the route and start again, and check that **Navigation Path Tile** matches the tile you laid.
- **Wrong turns, repeated chops, or an early stop**: turn on **Developer Mode** in **Settings -> Debug** and run it again so the task saves what it sees at each step, then pack everything with **Settings -> Debug -> Export Logs** and send it along with a screenshot of your route.
