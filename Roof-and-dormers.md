# Roof and dormers

The roof sits on top of the highest floor and covers the whole footprint, L-shaped or not. Choose its style, colour and pitch, turn a gable's ridge, and add dormers to a sloping roof, in **Build → Roof** in the side panel.

![The Roof panel with two dormers](images/roof-panel.png)

## Roof style and colour

- **Style**: **No roof**, **Flat**, **Gable** or **Hipped**. A new house starts with a gable roof.
- **Colour**: a colour picker for the roof covering. It only appears when there is a roof. Gable and hipped roofs are shingled; the shingles take the colour.

A gable roof has two slopes. Unless you turn it, its ridge runs along the longer side of the house, so the slopes face the two longer walls and the triangular gable ends sit on the short walls. Each gable end is the wall carried up to the roof, in the outside finish of the top storey's wall below it, and the slopes run on past it as a thin verge with a painted soffit underneath. A hipped roof slopes on all four sides, with soffits and fascias along its eaves. A flat roof has no slopes, so it takes no dormers.

### On an L-shaped house

Since 2.1.0 an L-shaped house takes every style (see [[Building the house|Building-the-house]]). Its pitched roof is built as two wings, one along each arm of the L:

- **Gable**: one wing's ridge runs the whole length of the house, gable end to gable end, and the other wing's ridge runs from its own gable end into that ridge, with a valley on each side where the slopes meet. The other wing's ridge never stands above the main one, so a wider side wing is pitched a little lower.
- **Hipped**: each arm is a hipped roof at the same slope, joined into one, with a valley at the inner corner.

![An L-shaped house under a gable roof: the main ridge runs the length of the house, and the side wing's ridge runs into it with a valley on each side](images/l-shaped-gable-roof.png)

On an L, **Ridge** chooses which wing's ridge runs through. **Along the longer side** gives it to the wider wing (its ridge stands higher); **East–west** or **North–south** picks it yourself. The **Pitch** label gives the main wing's angle. A terrace keeps the through ridge east–west, as on a rectangle. The L's roof is in the GLB and USDZ exports like any other; the plan exports leave roofs out.

An L-shaped house takes no dormers: see [Dormers](#dormers).

![The same house with a flat, a gable and a hipped roof](images/roof-styles.png)

## Pitch and ridge

A **Gable** or **Hipped** roof shows two more controls under the colour:

- **Pitch**: a slider that makes the roof steeper or shallower, from half the usual rise to 1.6 times it. Its label gives the angle of the steepest slope in degrees, for example "Pitch: 44°": across the ridge on a gable, over the shorter side on a hipped roof. The roof starts at the pitch it always had.
- **Ridge** (gable only): **Along the longer side**, which is the default and follows the house when you resize it, **East–west** or **North–south**. Choosing the direction the longer side already gives is marked "(pinned)": the ridge then stays that way if a resize makes the other side longer.

Turning the ridge moves the dormers with it, to the slope across: north and east swap, as do south and west. Turning it back puts every dormer back on its side, exactly as it was. A dormer that the new pitch can't take isn't deleted: it stays in the list, isn't built, and the panel says "A dormer doesn't fit at this pitch. Raise the pitch, or make the dormer lower."

A house in a terrace can't take a north–south ridge, because its eaves and any dormers would run into the attached houses. With a **West** or **East** neighbour switched on in **Build → Site**, **North–south** is greyed out and the panel says "The attached houses keep the ridge from running north–south." Switching a neighbour on while the ridge runs north–south turns it back, and its dormers with it, in the same step. The attached houses copy your pitch. See [[Site and neighbours|Site-and-neighbours]].

![A steep gable with its ridge turned north–south, the Pitch slider at 44° and a dormer on the east slope](images/roof-pitch.png)

The roof follows the house: it grows with the width and depth, and rises when you add a floor or make the top storey taller. A low top storey (say 1.1 m in Room Settings) gives a loft with knee walls under the roof.

## Dormers

Dormers are only for **Gable** and **Hipped** roofs on a rectangular house; the Dormers section appears under the colour when one of those is chosen. On an L-shaped house **Add dormer** is greyed out and the section says "Dormers stand only on a rectangular house's roof: fill in the corner cut-out to add one." A corner can't be cut while the roof has dormers ("Remove the dormers before cutting the corner."), and switching an L's flat roof to gable or hipped drops any dormers it kept, with **Undo** in the notice.

1. Press **Add dormer**. A new dormer goes on the garden (south) slope if the roof has one (otherwise the first slope it has), 2 m wide, with French doors and a Juliet balcony.
2. In the dormer's box, set:
   - **Slope**: which side of the roof it sits on. Only the sides that slope are offered, from **North (street)**, **South (garden)**, **East** and **West**: all four on a hipped roof, the two sides along the ridge on a gable roof.
   - **Face**: **Ribbon window**, **Casement pair**, **French doors + side lights** or **French doors + Juliet balcony**.
   - **Width (m)**: from 0.6 m up to what fits on the slope.
   - **Offset (m)**: how far along the slope from its centre. It stops where the dormer would run off the roof.
   - The colour box at the bottom: the finish of the dormer's cheeks and front.
3. **Remove** deletes that dormer.

A roof takes up to six dormers. Each one has a real opening with frames, mullions and transoms, glass and head trim; the Juliet face adds a small railing in front of the doors.

![Two dormers on the garden slope of a gable roof](images/roof-dormers.png)

If a dormer no longer fits (for example after you shrink the house, make the top storey very low or flatten the pitch), its box says "Doesn't fit on this roof — the slope is too low or too short for a dormer." and it isn't drawn until it fits again. If you change the roof style so its slope disappears, the Slope list marks it "(no slope)".

## Where the roof shows

- The roof and dormers are drawn in 3D only. A party-wall neighbour's roof no longer pokes into your top storey, and a dormer that faces the sun no longer shadows itself. On the 2D plan the Roof panel says "Shown in the 3D view only." and stays usable.
- With the walls pill on **Up** you see the roof on the top floor. With **All** floors on as well, you see the whole building roofed. On **Cut** or **Down**, or while you're working on a lower floor, the roof is out of the way.
- In the [[Walkthrough|Walkthrough]] the roof is always on. From the top storey you see a plain ceiling under it, opening into each dormer so its window shows from inside; the house from outside and the GLB export are unchanged.
- The **GLB** export includes the roof and the dormers. The plan exports (SVG, DXF, print) don't, as they're floor plans.

Changing the roof to a style or colour of your own earns the "Roof It" achievement (see [[Achievements and statistics|Achievements-and-statistics]]).
