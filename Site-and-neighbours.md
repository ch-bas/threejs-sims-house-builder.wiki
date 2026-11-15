# Site and neighbours

Everything around the house lives in **Build → Site** in the side panel (press **P**, or the panels button beside the lot badge, then the **Build** tab and scroll to **⛰️ Site**). From there you can tilt the ground, put houses either side and across the road, choose what's in front of the house, and set the front door back into a porch.

The street always runs along the **north** side of the lot, which is the front of the house. "North" in the Roof and Site panels, and on the exports' north arrow, is the street side.

![The Site panel, with neighbours, pavement frontage and the recessed entrance switched on](images/site-panel.png)

All of this is part of the house: it's saved, it's in share links and JSON exports, and Undo reverses every change. It is drawn **in 3D only**. While the 2D plan is up, the panel says "Shown in the 3D view only." and the controls keep working, so you see the result when you go back to 3D. The one exception is the recessed entrance, which the 2D plan and the exports do draw.

## Sloped site

1. Press the **Off** button beside **Sloped site**. It turns **On** and starts you off with the street one storey up and the garden level with the ground floor, so the ground floor becomes a basement at the front and opens onto the garden at the back.
2. Change **Street level (m)** and **Garden level (m)**. Both are heights relative to the ground floor, from −3 m to 6 m in 0.1 m steps. Type a value and press Enter (or leave the field), or use the arrows.
3. Press **On** again to go back to flat ground.

What you'll see: the ground slopes evenly from the street to the bottom of the garden. The road, the pavement, the paths and the planting follow it. Where the ground is above a floor, the lot is dug out around the house and an earth bank covers the buried part of the wall. Where the ground falls away, the plinth under the house reaches down to meet it.

![A sloped site: the garden falls away behind the house and the plinth reaches down to it](images/sloped-site.png)

Garden items (FURNISH → Outdoor) placed on the ground floor outside the house stand on the sloped ground under them, as you drag them too. A lamppost's light, item labels and the [[walkthrough|Walkthrough]]'s collisions follow them, and the GLB export places them the same way. Rain and snow fall all the way to the sloped ground.

Limits: the slope runs front to back only, in a straight line. Other furniture placed outside the house still stands at the ground floor's level, not on the slope.

## Neighbours

The **Neighbours** row has four buttons. Each one switches on or off independently:

| Button | What it adds |
| --- | --- |
| **West** | A terrace house against your west wall, sharing the party wall. |
| **East** | The same against your east wall. |
| **Street** | A row of houses continuing along the street in both directions, beyond the West and East houses. |
| **Across the road** | A facing row on the other side of the road. |

West and East are built to your eaves height and roofed in your roof's style, colour and pitch, so a terrace reads as one building. A terrace keeps its ridge running along the street: with West or East on, a gable roof can't have its ridge turned north–south, and switching either on turns a north–south ridge back, its dormers with it. See [[Roof and dormers|Roof-and-dormers]]. The houses further along and across the road are each their own: different widths, number of storeys, roof style and colour, brick or render, windows, front doors, chimneys, and sometimes a bay window or a dormer. On a sloped site they stand on the ground under them.

![Party-wall neighbours and the rest of the street along the road](images/neighbours-street.png)

### Shuffle street

The street is generated from a seed stored with the house, so the same design always shows the same street, after a reload and for anyone who opens your share link. When **Street** or **Across the road** is on, a **🎲 Shuffle street** button appears under the neighbour buttons. Press it to roll a different street; press Undo to get the previous one back.

### Good to know

- Neighbours stay up in every wall mode, including **Cut** and **Down**: the walls pill only affects your own house.
- They're not part of the **Outdoor scenery** switch in the View options menu, so turning the scenery off keeps them.
- The row runs at most 24 m either side of your house.
- Neighbours are scenery: you can't select, furnish or walk into them, and they're not in the 2D plan, the plan exports or the GLB export, which leaves out the site and scenery. The GLB does include the recessed entrance.

## Frontage

**Frontage** decides what's between the road and your front wall:

- **Front garden** (the default): a strip of garden between the pavement and the front wall.
- **Pavement**: the pavement runs right up to the front wall, like a town terrace.

## Recessed entrance

A recessed entrance sets the front door back into a porch in the front wall, with side walls (reveals), a ceiling (soffit), steps up from the street when the porch is above it, and an ordinary door on the wall across the back of the porch.

1. Press **Off** beside **Recessed entrance** to switch it on. It starts 1.4 m wide and 1.2 m deep, centred on the front wall.
2. Adjust **Width (m)** (0.9–4), **Depth (m)** (0.3–3) and **Offset (m)** (how far along the front wall from its centre). The fields stop at what fits: the porch always leaves at least 0.3 m of front wall either side and 1 m of house behind it.
3. Press **On** to remove it.

![A recessed porch in a terrace with pavement frontage](images/recessed-entrance.png)

The porch opens onto the storey that's at street level, which on flat ground is the ground floor. If it can't be built, the panel says why instead of showing nothing:

- "The recess doesn't fit on this front wall — widen the house."
- "The recess doesn't fit in this house — deepen the house."
- "The recess runs into the corner cut out of the house — move it along the wall." (an [[L-shaped house|Building-the-house]])
- "No storey at street level — lower the street or add a floor above it."
- "The storey at street level is too low for a porch."

While the entrance is on:

- Its back wall and its door are part of the building. They can't be deleted or dragged off the porch (select the back wall and press **Delete**, and a notice says to remove the entrance instead); **Clear floor**, **Clear interior walls** and **Surprise me** leave them in place.
- The porch door isn't counted as furniture in the item count, the cost or the achievements.
- Furniture dragged into the porch is flagged like furniture through a wall. Garden items are allowed in it.
- It isn't part of any room: zone areas leave it out, and a zone can't be drawn or dragged onto it. See [[Rooms and zones|Rooms-and-zones]].
- Doors and windows settle on the wall either side of the porch opening.
- It stops at the ceiling of its storey, even in an imported house whose porch is set taller, so the floor above never stands open to the street. On a storey too low for a porch, no door or wall is left behind.
- The 2D plan, minimap, blueprint, SVG and DXF draw the opening in the front wall and the porch as outside space.

## Outdoor scenery

The lawn, the paths, the bushes, the trees around the lot, the pavement and the road with its kerb are scenery that comes with every house. Past the lot the ground and the road fade into the haze of the horizon; see [[Lighting, weather and time of day|Lighting-weather-and-time]]. **View options → Outdoor scenery** (the eye button in the mode panel) hides them, which also makes the editor lighter on slow machines. Garden items you place yourself (trees, fences, the pool and so on) are items, not scenery, and stay. See [[Views and tools|Views-and-tools]].
