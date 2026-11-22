# Achievements and statistics

The editor keeps score in three places: the header (items, floors, size, cost against the budget), the **Statistics** panel (areas, coverage, cost by category, zone and floor, a score for each room, and what the walkers go without) and the **Achievements** gallery. A house started from a challenge brief also has a checklist; see [[Templates, themes and sets|Templates-themes-and-sets]].

## The header and the budget

The chips at the top centre show **Items**, **Floors**, **Room** (width × depth, for example "10 m × 8 m") and **Cost**, which reads as the total against the budget, for example "$20,240 / $25,000". The mode panel (bottom right) shows the same total, labelled **Cost**.

The header stays on one row. In feet and inches the Room chip is written without the inner spaces (19'8" × 16'5"), and if the row would still wrap, the save status first shows only its icon, then the chips drop their captions and keep their icons. A failed save always keeps its words. Screen readers still hear the full labels.

Every house has its own funds, **$25,000** unless you change them (see [[Budget|Budget]]), shared by all its floors. It's a sandbox, so you can go over it, but a purchase that would take you over asks first. **Surprise me** only spends what's left. People and pets are free. The door of a recessed entrance isn't counted.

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
| **Cost** / **Budget** | The cost of everything against the house's funds, with a bar that turns red when you're over. Under the hard budget it includes what selling back has lost. |
| **By category** | How many items of each category (Seating, Tables and so on). |
| **Rooms** | The rooms your interior walls close on each floor, with their areas, named after the zone over them or "Room 1", "Room 2" and so on. Only when a floor has interior walls, and not on a floor with over 120 of them; see [[Rooms and zones|Rooms-and-zones]]. |
| **By zone** | For each zone on each floor: item count, cost and area. Only when you've made zones; see [[Rooms and zones|Rooms-and-zones]]. |
| **By floor** | Each floor's item count and cost. Only for houses with more than one floor. |
| **Room scores** | For each zone, the kind of room its furniture makes and a score out of five stars; see below. Only when you've made zones. |
| **Household** | What the [[walkers|Furnishing]] on each floor would go without; see below. |

### Room scores

Each [[zone|Rooms-and-zones]] becomes a room from the furniture standing in it (an item belongs to a zone when its centre is inside). The first rule that fits names it:

| Room | Needs |
| --- | --- |
| **Bathroom** | a toilet and a bathroom sink |
| **Kitchen** | a refrigerator, a stove, and a counter or a kitchen sink |
| **Bedroom** | a double bed |
| **Living room** | a sofa |
| **Dining room** | a dining table |
| **Study** | a desk |

So a bedroom with a desk in it is a bedroom, and a kitchen with a dining table is a kitchen. The row reads "zone name · room", for example "Master · Bedroom", with the floor's name too in a house with more than one floor.

A room then earns one star for each of five checks:

| Star | The room has |
| --- | --- |
| Decor | at least one piece of decor for every 10 m² of floor (a 12 m² room needs two): plants, pictures, rugs, vases and the rest of the Decor category |
| Window | a window on one of its own edges |
| Lamp | a lamp, floor lamp or pendant light for the night |
| No collisions | nothing in it that shows red |
| Room to move | furniture covering under 70 % of its floor (rugs don't count), and none of it standing where a door swings open |

Under a room that misses a star, "For more stars:" lists what it lacks, such as "more decor (a piece per 10 m²), a window on its walls". For the room-to-move star it names the part that's missing: "furniture under 70% of the floor", "furniture clear of door swings", or both. A door's swing is the area its leaf sweeps, the same one the 2D plan washes amber when something stands in it (see [[Building the house|Building-the-house]]); people and pets step aside for a door, so they never cost the star. Since 1.38.0 this check is stricter, so a house with a chair in a door's way may show one star fewer than before. A zone whose furniture doesn't make a room yet gets no stars, and a line underneath says what makes one. The scores are worked out as you edit and nothing is saved, but four [achievements](#achievements) and the [[challenge briefs|Templates-themes-and-sets]] read them.

The same type and stars are written on the [[2D plan|The-2D-plan]] under each zone's name, for example "Kitchen · ★★★★☆", and with **Draw zone** on, selecting a zone shows what it lacks in the chip at the top.

![Room scores in the Statistics panel: four rooms named from their furniture, three with five stars and a study with three, and a hall that isn't a room yet](images/room-scores.png)

![The Statistics panel in the Manage tab](images/statistics.png)

### Household

The **Household** block, after the room scores, says what the walkers would go without, floor by floor. Walkers keep to their own floor, so a fridge upstairs feeds nobody downstairs. On the ground floor the garden counts too, as long as an outside door leads out to it: a garden bench is somewhere to rest, and the barbecue, the pool and the picnic table are something to do. A floor can lack:

| Line | Add one of these |
| --- | --- |
| nowhere to eat | a refrigerator or a stove |
| nowhere to rest | a bed or a sofa (on the ground floor, also a garden bench) |
| nothing to do | a TV, a computer or a bookshelf (on the ground floor, also a barbecue, a pool or a picnic table in the garden) |
| nowhere to wash | a bathroom sink, a shower or a bathtub (a toilet alone doesn't count) |

It reads "Walkers would go without:", then one line per floor that lacks something, such as "First Floor: nowhere to eat, nothing to do, nowhere to wash", or "nothing yet" for a floor with none of these things. In a house with one floor the floor's name is left out. When every floor has all four, it says "Walkers find somewhere to eat, rest and wash, and something to do" (with "on every floor" in a house with more than one).

![The Household block in Statistics: the ground floor has everything, and the first floor has nowhere to eat, nothing to do and nowhere to wash](images/household-block.png)

## Achievements

**Manage → 🏆 Achievements** shows how many you've unlocked out of 19, a progress bar and the full list, then a **Challenges** section for the challenge briefs' badges. Unlocked ones show their icon; locked ones stay readable, marked by a greyed 🔒 and a dashed border. When you earn one, a toast pops up (with a chime if sounds are on). On a desktop it appears just above the mode panel, without covering the mode buttons. Several earned at once show one at a time, each for its own few seconds.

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
| 🍳 A Real Kitchen | Furnish a zone as a kitchen: a fridge, a stove, and a counter or a kitchen sink. |
| ⭐ Five Stars | Make a room that meets every check: all five stars. |
| 🏡 Home Sweet Home | Have a bedroom, a kitchen, a bathroom and a living room, each with three stars or more. |
| 🦉 Night Owl | Give every furnished room a lamp for the night. |

![The Achievements gallery](images/achievements.png)

### Challenges

Under the 19 achievements, the **Challenges** section has a badge for each of the six [[challenge briefs|Templates-themes-and-sets]], with its own count ("2/6") and progress bar. Finishing a brief earns its badge, with a toast that says **Challenge Complete** instead of Achievement Unlocked:

| Badge | Challenge |
| --- | --- |
| 🔑 | Starter home |
| 🪙 | Shoestring studio |
| 🧸 | Family of four |
| 🥇 | Show home |
| 🌃 | Night shift |
| 🍲 | Lived-in |

A brief counts only while you play it on its own terms: the hard budget on, the funds no higher than the brief gave you, no more spent than those funds, and the lot at the brief's size. Switch the budget off, raise the funds, overspend or resize the lot, and the checklist says so ("Outside the brief's terms: the lot was resized. No badge until it keeps to them.") until you put it right. Like the achievements, a badge is earned by building, never by loading a finished house, and once earned it stays; in **Manage → Templates** the brief's button then shows its badge and "Done".

![The Challenges section under the achievements: Starter home and Lived-in earned, the other four still locked](images/challenge-badges.png)

Good to know:

- Achievements are **earned by building**. Loading a house unlocks nothing: not the house the editor opens with, a template, a saved layout, a share link, a restore point, a JSON import, a house adopted from another tab, or an undo or redo step. That holds after a reload too.
- Adding to a loaded house still earns what you add. An edit earns an achievement when it newly meets the goal, or when it raises that goal's own count: if a template already has a Wi-Fi access point, loading it doesn't give you Wi-Fi Everywhere, but placing another access point does.
- Achievements belong to your **browser**, not to a house. Once unlocked, one stays unlocked even if you delete the items or load another house. Several tabs share the same list.
- They're checked against the whole building on every change.
- The last four are **room goals**: they read the [room scores](#room-scores), so they count only rooms you've drawn a zone round, on any floor. As with the others, a loaded house that already meets one earns nothing, but another good room then does: a second five-star room, a second bedroom at three stars, one more room with a lamp. Night Owl counts the rooms that have a lamp, and is met when every furnished room has one.
- The recessed entrance's door and back wall don't count toward Door Installer or Wall Whisperer.
- Clearing the site's data in the browser resets them.
