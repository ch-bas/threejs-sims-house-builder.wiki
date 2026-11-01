# Rooms and zones

The house is one rectangle of outside walls. You divide it into rooms in two ways that work together:

- **Interior walls** are the real partitions: they stand in 3D, block the walkthrough, collide with furniture and take doors and windows.
- **Zones** are named, coloured areas on the plan ("Kitchen", "Bedroom") that tell the plan, the prints and the Statistics panel which part of the floor is which room, with its area, item count and cost.

The editor doesn't work out rooms from the walls by itself, so draw a zone for each room you want named and counted.

## Interior walls

In **DESIGN** mode, press **Walls** in Build Tools. A hint asks you to place the first wall point, the **Paint** panel opens and the **Room Stamp** panel appears. The tool works the same in 3D and on the [[2D plan|The-2D-plan]], with the mouse or by touch, and a wall you start in one view can be finished in the other.

- **Draw**: click a point on the floor, then click again to lay a wall to it; every further click extends the chain. A chip at the top says "Click to extend · Esc to stop" ("Tap to extend · tap Walls to stop" on a touch screen), with the length so far.
- **Snapping**: points snap to existing wall ends and the building's corners, onto the body of an existing wall or the outside wall (for a clean T-junction), and square to the previous segment. A preview shows the next segment before you click. On the plan it's a dashed line with its length, and the dot at its tip fills in when it has snapped.
- **Stop**: **Esc** ends the current chain; press **Esc** again, or **Walls** again, to leave the tool. On a touch screen, tap **Walls** to stop.
- Clicks on furniture place wall points rather than selecting the furniture while the tool is on.
- **Undo**: each wall segment is its own undo step, however quickly you draw the next, in 3D and on the plan.

Each wall belongs to the active floor. Doors and windows dropped near an interior wall cut through it just as they do through an outside wall. Interior walls don't run through a recessed porch: a drawn wall that crosses it stops at its edge, either side of the recess, and one wholly inside it isn't added.

![The wall tool: the Paint panel and Room Stamp on the left, and the first-point hint at the top](images/wall-tool.png)

### Selecting and deleting walls

- Click any wall in 3D, in any mode, to select it, or click or tap an interior wall on the 2D plan where no item is in the way. It's outlined and the Paint panel targets it, so the next colour you pick paints just that wall. EXPLORE selects no walls on the plan.
- **Demolish wall** in the Paint panel removes a selected interior wall. **Delete** (or Backspace) does the same.
- **Delete** on an outside wall hides it instead, leaving that side open; bring it back from **Wall visibility** in the Paint panel.
- **Esc** clears the selected wall.
- The back wall of a recessed porch goes with the entrance: selecting it offers no **Demolish wall**, and **Delete** says to remove the entrance instead.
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
2. A chip at the top says "Drag to add a zone · click one to adjust · Esc to stop" ("Drag to add, tap to adjust" on a touch screen). Drag a rectangle over the room.
3. A **Zone name** field appears at the top. Type the name and press Enter.
4. Drag more rectangles for more rooms, then press **Done** on the chip (or **Esc**) to stop. Leaving the 2D plan also stops.

![The 2D plan of the ground floor, with zones, stairs and the garden](images/plan-2d.png)

The Zones panel lists the active floor's zones, each with its item count, cost and area:

- the colour box recolours the zone;
- clicking the name renames it; Enter keeps the new name, Esc cancels;
- the delete button at the end of the row deletes it.

### Moving and resizing a zone

There's no need to delete a zone and draw it again. With **Draw zone** on:

![A selected zone on the 2D plan, outlined with a handle on each corner and each edge](images/plan-zone-handles.png)

1. Click or tap a zone. It's outlined, with a handle on each corner and in the middle of each edge.
2. Drag a corner or edge to resize it, or drag inside it to move it. With a mouse, the pointer shows what a press there would do. Handles reach further under a finger than they look, so they're easy to take hold of.
3. Let go. The change is one undo step.

A moved zone stops at the walls, and a resized one stops 0.3 m short of its opposite side. A drag released over a panel changes nothing. A drag that starts anywhere outside the selected zone draws a new zone, even inside another one, so you can draw a room inside a bigger one. Where zones overlap, clicking the selected zone's middle steps down to the zone under it, then off. The handles go away when you stop drawing, with **Done** or **Esc**.

A floor holds up to 32 zones; **Draw zone** is disabled once you reach that. Zones are kept inside the house when you resize it. A zone drawn wall to wall ends exactly at the wall, whatever the floor's size, and renaming or recolouring it leaves its size alone.

### Zones and the porch

A recessed porch is outside the house, so it isn't part of any room. A zone drawn across the front of the house stays a rectangle, but its tint stops at the porch and its area leaves the porch out, in the Zones panel, the Statistics panel, the plans and the exports.

A zone that would be all porch isn't allowed. Drawn there, nothing is added; dragged there, it goes back when you let go. Either way a notice says "The porch is outside the house, so it can't be a zone." See [[Site and neighbours|Site-and-neighbours]].

### What zones do

- They tint the 2D plan, the minimap, the printed blueprint and the SVG export, with the zone's name and area (the name is left off when it's wider than the zone). The DXF has them as outlines with their names and areas, on a ZONES layer.
- An item belongs to a zone when its centre is inside it. The CSV inventory lists each item's zone.
- **Arrange** (Manage → Layout actions) keeps each room's furniture in its zone, and packs what stands outside every zone into the space left over. See [[Furnishing|Furnishing]].
- **Manage → Statistics** has a "By zone" list: each zone's item count, cost and area, with the floor's name when the house has more than one floor. See [[Achievements and statistics|Achievements-and-statistics]].
