# Rooms and zones

The house is one rectangle of outside walls. You divide it into rooms in two ways that work together:

- **Interior walls** are the real partitions: they stand in 3D, block the walkthrough, collide with furniture and take doors and windows.
- **Zones** are named, coloured areas on the plan ("Kitchen", "Bedroom") that tell the plan, the prints and the Statistics panel which part of the floor is which room, with its area, item count and cost.

The editor doesn't work out rooms from the walls by itself, so draw a zone for each room you want named and counted.

## Interior walls

In **DESIGN** mode, press **Walls** in Build Tools. A hint asks you to place the first wall point, the **Paint** panel opens and the **Room Stamp** panel appears.

- **Draw**: click a point on the floor, then click again to lay a wall to it; every further click extends the chain. A chip at the top says "Click to extend · Esc to stop".
- **Snapping**: points snap to existing wall ends and the building's corners, onto the body of an existing wall or the outside wall (for a clean T-junction), and square to the previous segment. A preview shows the next segment before you click.
- **Stop**: **Esc** ends the current chain; press **Esc** again, or **Walls** again, to leave the tool. On a touch screen, tap **Walls** to stop.
- Clicks on furniture place wall points rather than selecting the furniture while the tool is on.

Each wall belongs to the active floor. Doors and windows dropped near an interior wall cut through it just as they do through an outside wall. Interior walls don't run through a recessed porch: a drawn wall that crosses it stops at its edge, either side of the recess, and one wholly inside it isn't added.

![The wall tool: the Paint panel and Room Stamp on the left, and the first-point hint at the top](images/wall-tool.png)

### Selecting and deleting walls

- Click any wall in 3D, in any mode, to select it. It's outlined and the Paint panel targets it, so the next colour you pick paints just that wall.
- **Delete** (or Backspace) removes a selected interior wall. On an outside wall it hides it instead, leaving that side open; bring it back from **Wall visibility** in the Paint panel.
- **Manage → Layout actions → 🧹 Clear interior walls** removes every interior wall on the floor after asking. It's disabled when there are none, and it keeps the back wall of a recessed entrance.

### Room Stamp

The **Room Stamp** panel draws a closed room outline of interior walls in one go:

1. Pick a shape: Rectangle, L-Shape, U-Shape, T-Shape, Plus, Hexagon or Octagon.
2. Set **W** and **D** with the sliders, from 1.5 m up to 0.5 m less than the house's width or depth.
3. Press **Stamp Room**. The outline is drawn centred in the house.

The whole stamp is one undo step. A stamp that crosses a recessed porch stops at its edge, like a drawn wall. On a phone the Paint and Room Stamp panels fold to their headers; unfold one at a time.

## Zones

Zones are drawn on the 2D plan.

1. Open **Build → Zones** and press **✏️ Draw zone**. The plan opens if it wasn't showing, and the side panel steps aside.
2. A chip at the top says "Drag a rectangle to add a zone · Esc to stop". Drag a rectangle over the room.
3. A **Zone name** field appears at the top. Type the name and press Enter.
4. Drag more rectangles for more rooms, then press **Done** on the chip (or **Esc**) to stop. Leaving the 2D plan also stops.

![The 2D plan of the ground floor, with zones, stairs and the garden](images/plan-2d.png)

The Zones panel lists the active floor's zones, each with its item count, cost and area:

- the colour box recolours the zone;
- clicking the name renames it; Enter keeps the new name, Esc cancels;
- the delete button at the end of the row deletes it.

A floor holds up to 32 zones; **Draw zone** is disabled once you reach that. Zones are kept inside the house when you resize it. A zone drawn wall to wall ends exactly at the wall, whatever the floor's size, and renaming or recolouring it leaves its size alone.

### What zones do

- They tint the 2D plan, the minimap, the printed blueprint and the SVG export, with the zone's name and area (the name is left off when it's wider than the zone).
- An item belongs to a zone when its centre is inside it. The CSV inventory lists each item's zone.
- **Arrange** (Manage → Layout actions) keeps each room's furniture in its zone, and packs what stands outside every zone into the space left over. See [[Furnishing|Furnishing]].
- **Manage → Statistics** has a "By zone" list: each zone's item count, cost and area, with the floor's name when the house has more than one floor. See [[Achievements and statistics|Achievements-and-statistics]].
