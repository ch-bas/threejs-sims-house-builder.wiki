# Achievements and statistics

The editor keeps score in three places: the header (items, floors, size, cost against the budget), the **Statistics** panel (areas, coverage, cost by category, zone and floor) and the **Achievements** gallery.

## The header and the budget

The chips at the top centre show **Items**, **Floors**, **Room** (width × depth, for example "10 m × 8 m") and **Cost**, which reads as the total against the budget, for example "$20,240 / $25,000". The mode panel (bottom right) shows the same total, labelled **Cost**.

Every house has a **$25,000** budget, shared by all its floors. It's a sandbox, so you can go over it, but a purchase that would take you over asks first. **Surprise me** only spends what's left. People and pets are free. The door of a recessed entrance isn't counted.

With the **hard budget** switched on, the mode panel shows **Funds Left** instead, you can't buy past the budget, and selling back loses 20 % of the price. See [[Budget|Budget]].

## Statistics

**Manage → 📊 Statistics** opens with the words **Whole house**: every figure covers the whole building, except the collision count, which is for the floor you're on and says so ("Collisions on Ground Floor").

| Row | What it counts |
| --- | --- |
| **Items** | Every item on every floor. |
| **Floors** | The number of storeys. |
| **Area per floor** | The floor area of one storey: width × depth, less the corner of an L-shaped house. |
| **Total floor area** | Area per floor × number of floors. |
| **Furniture footprint** | The floor space the indoor items cover, in m² and as a share of the total area, with a **Coverage** bar that turns amber over 70 %. Only what stands on the floor counts: garden items, doors, windows, cameras, hung decor (pictures, mirrors, wall shelves, clocks, curtains and pendant lights) and items standing on a table or another surface are left out. A plant or a lamp on the bare floor still counts. |
| **Collisions on** *floor* | Shown only when items on the active floor overlap something, with the count and the floor's name. |
| **Cost** / **Budget** | The cost of everything against the $25,000 budget, with a bar that turns red when you're over. Under the hard budget it includes what selling back has lost. |
| **By category** | How many items of each category (Seating, Tables and so on). |
| **Rooms** | The rooms your interior walls close on each floor, with their areas, named after the zone over them or "Room 1", "Room 2" and so on. Only when a floor has interior walls, and not on a floor with over 120 of them; see [[Rooms and zones|Rooms-and-zones]]. |
| **By zone** | For each zone on each floor: item count, cost and area. Only when you've made zones; see [[Rooms and zones|Rooms-and-zones]]. |
| **By floor** | Each floor's item count and cost. Only for houses with more than one floor. |

![The Statistics panel in the Manage tab](images/statistics.png)

## Achievements

**Manage → 🏆 Achievements** shows how many you've unlocked out of 15, a progress bar and the full list. Unlocked ones show their icon; locked ones stay readable, marked by a greyed 🔒 and a dashed border. When you earn one, a toast pops up (with a chime if sounds are on). On a desktop it appears just above the mode panel, without covering the mode buttons. Several earned at once show one at a time, each for its own few seconds.

| Achievement | How to earn it |
| --- | --- |
| 👟 First Steps | Place your first piece of furniture. |
| 🪑 Furnished | Have 10 or more items in the building. |
| 📦 Overstuffed | Have 25 or more items in the building. |
| 💸 Big Spender | Own over $10,000 of furniture. |
| 📶 Wi-Fi Everywhere | Place at least one Wi-Fi access point. |
| 🌤 Sky High | Add a second floor. |
| 🏙 Penthouse | Stack four floors. |
| 🪜 Going Up | Place your first staircase. |
| 🏠 Roof It | Give the building a roof of your own: a style or colour different from the starting gable roof. |
| 🌿 Green Thumb | Place three or more plants, trees or flowers (house plants, flowerpots, trees, bushes, hedges, flower beds, tulips, sunflowers, rose bushes). |
| 🚪 Door Installer | Place your first door. |
| 🪟 Window Watcher | Place three or more windows. |
| 🧱 Wall Whisperer | Draw at least one interior wall. |
| 🎨 Decorator | Use at least six different kinds of item in one building. |
| 🏷️ Open Plan | Have at least 5 items in a building that costs under $3,000 in total. |

![The Achievements gallery](images/achievements.png)

Good to know:

- Achievements are **earned by building**. Loading a house unlocks nothing: not the house the editor opens with, a template, a saved layout, a share link, a restore point, a JSON import, a house adopted from another tab, or an undo or redo step. That holds after a reload too.
- Adding to a loaded house still earns what you add. An edit earns an achievement when it newly meets the goal, or when it raises that goal's own count: if a template already has a Wi-Fi access point, loading it doesn't give you Wi-Fi Everywhere, but placing another access point does.
- Achievements belong to your **browser**, not to a house. Once unlocked, one stays unlocked even if you delete the items or load another house. Several tabs share the same list.
- They're checked against the whole building on every change.
- The recessed entrance's door and back wall don't count toward Door Installer or Wall Whisperer.
- Clearing the site's data in the browser resets them.
