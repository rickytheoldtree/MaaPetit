# Auto Tree Chopping

Walks along a soil road printed with a white line, chops the trees on both sides one by one and picks up the logs, and stops at the end of the line. The line is followed the same way by day and at night, with no color settings.

## Laying Out the Route

Each row reads, from left to right: **tree → task spot → line road → task spot → tree** (one side only is fine too).

```text
tree   task spot   line road   task spot   tree
```

- **Line road**: pave it with Tilled Soil Road and print the white Green Field line (Prints tab) along its middle. The road must be one tile wide and unbroken; right-angle turns are fine (the line turns with it).
- **Task spot**: one Raw Dirt Road tile directly against the line road, between the road and the trunk.
- **Tree**: planted right against the outer side of the task spot, so the trunk is exactly 1 tile from the line road.
- Leave at least 1 tile between two task spots on the same side, and keep task spots on straight stretches rather than next to a corner tile.
- No forks, no loops, and no furniture or decorations on or right beside the road.

> [!TIP]
> **To keep logs on the road side**: place shrubs on the three tiles right behind each tree (the side away from the road): back-left, back and back-right. Logs then cannot roll behind the tree, which makes pickup more reliable.

## Starting

1. In the client, click **Add Task → Fishing, Cooking & Chopping** at the bottom of the left sidebar, then add and check **Auto Tree Chopping**.
2. Keep an axe among your tools (it is equipped through the `Tab` tool wheel automatically) and portable food in the quick bar.
3. In game, stand on the white line at the start of the route, turn the camera roughly so the line runs up the screen with the first stretch not hidden by tree crowns, and click **Start Tasks** (or press `F10`).

While running, it locks the top-down view and walks along the line. At each task spot it steps on, holds the attack button to keep swinging, holds `F` to pick up and steps back onto the line; chopped spots are never chopped twice. Where the line turns, the camera turns 90° with it.

The task stops at the end of the line, when the game reports multiplayer vitality is used up, when the character is out of stamina and cannot eat, or when you click **Stop Tasks** (or press `F11`).

## Options

| Option | Default | Description |
| --- | --- | --- |
| **Route Layout** | `Tilled Soil Road + Green Field Line (Recommended)` | The other choice, **Colored Tiles (Old)**, follows tile colors and will be removed later |
| **In-game Daylight (Sunrise / Sunset)** | `07:00` / `16:00` | The sunrise and sunset set in the game's Weather Clock → Daylight (server time, see below). Keep the default if you never changed it |
| **Swing Hold Time (s)** | `3.5` | Seconds the attack button is held at each tree, about one swing per 0.95 s, so 3.5 s gives 4 swings. Raise it if the pickup starts before the tree falls, lower it if the axe keeps swinging after the tree is down. Accepts 1–15 |
| **Auto-Eat Food at 0 Stamina** | `On` | Presses `Z` to eat quick-bar food when out of stamina, then finishes the rest of the swing time; stops safely when there is no food |

### Setting the daylight hours

The white line and the sand tiles change color with the game's light: more orange in the afternoon, pink and then grey after sunset, bluish at night. Recognition decides between day, dusk and night by **server time (Beijing time, UTC+8)**, whatever time zone your computer uses.

- The color ranges were measured on the game's default daylight setting: **sunrise 07:00, sunset 16:00** (9 hours of day, 15 of night). On that setting the sun is fully down around 17:00, dusk is read from 16:30 to 19:00, and night after that.
- Each player can change sunrise and sunset (Weather Clock → Daylight). If you did, enter your own pair, e.g. sunrise `06:00` and sunset `18:00`. The daytime is scaled onto the default 07:00–16:00, and the hours after sunset shift along with the sunset.
- A change in the game only takes effect **after 06:00 the next day**. On the day you change it, keep the old pair.
- If the pair is invalid (e.g. sunset before sunrise), the log says so and the default 07:00 / 16:00 is used.

## Troubleshooting

- **The log says no white line was found under the character (未在角色脚下找到白线)**: stand on the white line at the start and turn the camera so the line runs up the screen before starting; the line is not recognized when the camera is turned too far.
- **Missed trees in the evening or at night**: first check that **In-game Daylight** matches the Weather Clock setting in the game.
- **Missed trees, wrong turns or an early stop**: turn on **Developer Mode** under **Settings → Debug**, run again (each step's view is saved), then pack the logs with **Settings → Debug → Export Logs** and send them in.
