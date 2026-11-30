# Rooms and zones

The house is one rectangle of outside walls, or an L (see [[Building the house|Building-the-house]]). You divide it into rooms in two ways that work together:

- **Interior walls** are the real partitions: they stand in 3D, block the walkthrough, collide with furniture and take doors and windows.
- **Zones** are named, coloured areas on the plan ("Kitchen", "Bedroom") that tell the plan, the prints and the Statistics panel which part of the floor is which room, with its area, item count and cost.

The editor finds the rooms your walls close by itself and lists them, so naming one takes a click. See [Closed rooms](#closed-rooms). You can still draw a zone anywhere by hand, walls or no walls.

## Interior walls

In **DESIGN** mode, press **Walls** in Build Tools. A hint asks you to place the first wall point, the **Paint** panel opens and the **Room Stamp** panel appears. The tool works the same in 3D and on the [[2D plan|The-2D-plan]], with the mouse or by touch, and a wall you start in one view can be finished in the other.

- **Draw**: click a point on the floor, then click again to lay a wall to it; every further click extends the chain. A chip at the top says "Click to extend · Esc to stop" ("Tap to extend · tap Walls to stop" on a touch screen), with the wall's length and angle, for example "3.50 m · 90°". 0° points right on the plan and 90° up it.
- **Snapping**: points snap to existing wall ends and the building's corners, and onto the body of an existing wall or the outside wall (for a clean T-junction). After that each wall turns in 15° steps from its start, at a length on a 0.1 m grid. The chip says which: "Snapping to vertex", "Snapping onto wall", "Right-angle snap" or "15° step". Hold **Shift** to draw free of the steps and the grid; ends and walls still catch the point. A preview shows the next segment before you click. On the plan it's a dashed line with its length and angle, and the dot at its tip fills in when it has snapped.
- **Exact length**: with a wall started, type the length, or press **Type length** on the chip. Digits go to the field rather than to their usual shortcuts, so **2** types a 2 here. Point the preview the way the wall should go and press Enter or **Place**, or press an arrow button on the chip (← ↑ ↓ →) to send it that way. A comma works as well as a point, and the shortest wall is 0.1 m. **Esc** closes the field and keeps the wall you're drawing. A length that would pass the outside wall is refused: "A 30 m wall from here runs past the outside wall."
- **Stop**: **Esc** ends the current chain; press **Esc** again, or **Walls** again, to leave the tool. On a touch screen, tap **Walls** to stop.
- Clicks on furniture place wall points rather than selecting the furniture while the tool is on.
- **Undo**: each wall segment is its own undo step, however quickly you draw the next, in 3D and on the plan.

Each wall belongs to the active floor. Doors and windows dropped near an interior wall cut through it just as they do through an outside wall. Interior walls don't run through a recessed porch: a drawn wall that crosses it stops at its edge, either side of the recess, and one wholly inside it isn't added. The corner of an L-shaped house works the same way.

![The wall tool: the Paint panel and Room Stamp on the left, and the first-point hint at the top](images/wall-tool.png)

A right-click in 3D places no wall point: the right button pans the camera.

### Selecting and deleting walls

- Click any wall in 3D, in any mode, to select it, or click or tap an interior wall on the 2D plan where no item is in the way. It's outlined, with a round handle on each end, and the Paint panel targets it, so the next colour you pick paints just that wall, on the side you clicked (see [[Building the house|Building-the-house]]). EXPLORE selects no walls on the plan.
- **Demolish wall** in the Paint panel removes a selected interior wall. **Delete** (or Backspace) does the same. Since 2.1.0 the wall takes what stands on it: its doors and windows, a camera on it, and the pictures, mirrors, shelves and clocks hung on it, so nothing is left floating in the room. They're sold back like any removed item (see [[Budget|Budget]]), and the wall and its items go in one step: the notice says what went, for example "Removed the wall and its Door", with **Undo**. Anything another wall still holds where it stands stays.
- **Delete** on an outside wall hides it instead, leaving that side open; bring it back from **Wall visibility** in the Paint panel.
- **Esc** clears the selected wall.
- The back wall of a recessed porch goes with the entrance: selecting it offers no **Demolish wall**, and **Delete** says to remove the entrance instead.
- **Manage → Layout actions → 🧹 Clear interior walls** removes every interior wall on the floor after asking. It's disabled when there are none, and it keeps the back wall of a recessed entrance. The walls' doors, windows and decor go with them, sold back in the same step ("Removed the walls and the 4 items on them", with **Undo**).

### Moving walls

A wall stays editable after you draw it. With the wall tool off, in DESIGN or FURNISH mode:

![An interior wall being dragged on the plan: it shows green with a handle on each end, and the door and the wall joined to it have followed](images/plan-wall-move.png)

1. Select the wall. On the plan in DESIGN mode, with a mouse, you can skip this and drag it straight away. In 3D, a first press on a wall only selects it, so that dragging across a wall still orbits the camera.
2. Drag the wall itself to slide it, or drag a round end handle to move that end. While you hold it, the wall shows where it will land: on the plan it moves under the pointer, and in 3D a blue ghost stands at the new place, with the joined walls and whatever hangs on them following. It turns red where it can't land.
3. Let go. The whole move is one undo step.

The wall lands on the same 0.1 m grid and 15° steps as a drawn wall, and it catches other walls and corners. **Shift** turns the steps off. **Esc** during the drag puts it back, and so does letting go over a panel.

What comes along:

- Walls joined to the one you move stay joined: their shared ends move with it.
- Doors, windows and wall cameras stay on the wall, even locked ones. If you move one end, they keep their distance from the end that stayed.
- Hung decor (pictures, mirrors, shelves) stays on the wall. Ceiling lights and free-standing furniture stay where they are, so a wall can land on a sofa, and the sofa then shows as colliding.
- Zones that follow their walls take the new shape of the room. See [Closed rooms](#closed-rooms).

A move that can't work changes nothing, and a notice says why:

| Notice | Why |
| --- | --- |
| "Door wouldn't fit on that wall any more: move it first." | The wall would be shorter than the door. |
| "Door and Window wouldn't both fit on that wall any more: move one first." | Two openings would overlap on the shorter wall. |
| "That would leave a wall too short to stand." | A wall would end up under 0.1 m. |
| "That would put one wall on top of another." | It would lie along another wall or an outside wall. |
| "A wall can't run through the porch: it's outside the house." | It would cross a recessed porch. |
| "A wall can't run through the corner: it's outside the house." | It would cross the cut corner of an L. |
| "The porch's back wall moves with the entrance." | That wall belongs to the recessed entrance: change it in **Build → Site**. |

EXPLORE moves no walls. On a phone, tap the wall first, then drag it or its handles; the handles reach further under a finger than they look.

### Room Stamp

The **Room Stamp** panel adds a closed room outline of interior walls in one go, where you want it:

1. Pick a shape: Rectangle, L-Shape, U-Shape, T-Shape, Plus, Hexagon or Octagon.
2. Set **W** and **D** with the sliders, from 1.5 m up to 0.5 m less than the house's width or depth.
3. Press **Stamp Room**. The button turns to **Cancel Stamp**, and the room follows the pointer as dashed walls, with its size on the chip at the top.
4. Click or tap to drop it there, or drag from one corner to the other to set its size as you go. **Esc** or **Cancel Stamp** puts it back.

The stamp snaps its edges to the walls and to the shell, and it leaves out any side where a wall already stands, so it never doubles a wall. Dropped once, it's gone from your hand and the wall tool stays on; press **Stamp Room** again for another. The whole stamp is one undo step.

The dashed walls turn red where a drop is refused, and the chip says why: "A room can't cross the porch: it's outside the house.", "A room can't cross the corner: it's outside the house.", "Those walls are already there." or "This floor has as many walls as it can hold."

On a phone the Paint and Room Stamp panels fold to their headers; unfold one at a time.

## Closed rooms

When interior walls close off a part of the floor, with the outside walls or among themselves, the editor sees a room. It leaves out a porch and stairwells. A floor with no interior walls counts as one room and isn't listed.

![Draw zone on the 2D plan: an L-shaped room named Dining, with the rooms left to name marked "Name this room"](images/rooms-name-this-room.png)

- **Build → Zones** lists every room without a name, as "Closed room · 22.0 m²", with a **Name this room** button.
- **Manage → Statistics** lists all the rooms with their areas, under a zone's name if a zone covers them, otherwise as "Room 1", "Room 2" and so on, with the floor's name when the house has more than one floor.
- With **✏️ Draw zone** on, the plan outlines each unnamed room in dashes with "Name this room" across it. Click one to name it.

### Name this room

Press **Name this room**, or click the room on the plan. It becomes a zone in one step: the **Zone name** field appears at the top, so type the name and press Enter. The zone has the room's true shape, so an L-shaped room gets its true area, not the area of the rectangle around it. Items count by that shape too.

A zone made this way says "follows its walls" in the Zones panel. Move a wall and it takes the room's new shape and area, keeping its name and colour, and one Undo puts both back. Take a wall away so that its room no longer closes, and the zone keeps the shape it had.

Such a zone has **no handles**: its walls are what shape it. With **Draw zone** on, a click still selects it, and a drag inside it draws a new rectangle zone. To change its shape, move its walls. To let the plan offer the room again, delete the zone.

### Very busy floors

Rooms aren't worked out on a floor with over 120 interior walls, because the sums would slow the editor down. The Zones panel says "Rooms aren't found on a floor with over 120 walls." and Statistics says "Rooms aren't listed on a floor with over 120 walls." Zones you've already made keep their shape, and you can still draw zones by hand. A floor can hold up to 1,000 walls.

## Zones

A zone is a closed room you've named (above) or a rectangle you draw on the 2D plan. Rectangles need no walls.

1. Open **Build → Zones** and press **✏️ Draw zone**. The plan opens if it wasn't showing, and the side panel steps aside.
2. A chip at the top says "Drag to add a zone · click one to adjust · Esc to stop" ("Drag to add, tap to adjust" on a touch screen). Drag a rectangle over the room.
3. A **Zone name** field appears at the top. Type the name and press Enter.
4. Drag more rectangles for more rooms, then press **Done** on the chip (or **Esc**) to stop. Leaving the 2D plan also stops.

![The 2D plan of the ground floor, with zones, stairs and the garden](images/plan-2d.png)

### How a room is doing

With **Draw zone** on, click or tap a zone that the furniture makes a room of, and the chip at the top gains a second line: the room's type and stars, then what it lacks, for example "Living room · ★★★★☆ · For more stars: a lamp for the night". A room with all five stars shows just its type and stars. On the plan itself each scored zone carries the same "Living room · ★★★★☆" tag under its name; see [[The 2D plan|The-2D-plan]].

![Draw zone on the 2D plan with the living room selected: the chip at the top says it has four stars and needs a lamp for the night, and each room's type and stars are written under its name](images/room-stars-plan.png)

The Zones panel lists the active floor's zones, each with its item count, cost and area:

- the colour box recolours the zone;
- clicking the name renames it; Enter keeps the new name, Esc cancels;
- the delete button at the end of the row deletes it;
- the row underneath sets the room's own floor. See [Room floors](#room-floors).

### Moving and resizing a zone

This is for rectangle zones; a zone that follows its walls has no handles. There's no need to delete a rectangle zone and draw it again. With **Draw zone** on:

![A selected zone on the 2D plan, outlined with a handle on each corner and each edge](images/plan-zone-handles.png)

1. Click or tap a zone. It's outlined, with a handle on each corner and in the middle of each edge.
2. Drag a corner or edge to resize it, or drag inside it to move it. With a mouse, the pointer shows what a press there would do. Handles reach further under a finger than they look, so they're easy to take hold of.
3. Let go. The change is one undo step.

A moved zone stops at the walls, and a resized one stops 0.3 m short of its opposite side. A drag released over a panel changes nothing. A drag that starts anywhere outside the selected zone draws a new zone, even inside another one, so you can draw a room inside a bigger one. Where zones overlap, clicking the selected zone's middle steps down to the zone under it, then off. The handles go away when you stop drawing, with **Done** or **Esc**.

A floor holds up to 32 zones; **Draw zone** is disabled once you reach that. Zones are kept inside the house when you resize it. A zone drawn wall to wall ends exactly at the wall, whatever the floor's size, and renaming or recolouring it leaves its size alone.

### Moving, mirroring and copying a room

A whole room can move, flip or be copied with its walls, doors, windows, furniture and zone, in one step. It works on a closed room that a zone names.

1. With **Draw zone** on, click or tap the zone. Under the chip's line about the room, press **Select room** ("Select the room this zone names, with its furniture and walls").
2. The row now says what the room takes along, for example "4 items · 3 walls": the furniture standing in it, its zone, and the partitions that belong to it alone. A wall it shares with the next room stays put.
3. Then:
   - **← → ↑ ↓** move the room 0.5 m west, east, north or south (with **Shift**, 0.1 m), walls and all.
   - **Mirror ⇆** flips it west to east in place, and **Mirror ⇅** north to south: the furniture, the doors' swings and the walls turn over with it.
   - **Copy** keeps the room for pasting. **Paste room** then appears on the zone tool's chip, on this storey and on any other: it lays the copy where the room stood, or the nearest free spot beside it, and selects the copy. A paste buys the copied furniture, so the hard budget is asked as for any purchase.
   - **Done** lets go of the room.

![The room row on the chip: the first floor's bathroom selected with Select room, 4 items and 3 walls, with the move arrows, the two mirrors, Copy and Done; the line above says the room needs furniture clear of door swings for its last star](images/room-transfer-row.png)

Each move, mirror or paste is one undo step and plays one sound. When it can't be done, nothing changes and a notice says why, for example:

- "There is no closed room there." (the zone isn't inside walls that close it), or "Kitchen reaches past its room: select a zone that fits one room."
- "A room with a stairwell or another room inside it can't move yet." and "A room against the porch or a stairwell stays where it is."
- "Stairs can't move with a room: move the stairs on their own." and "Sofa is locked: unlock it to move the room."
- "The room wouldn't fit inside the house there.", "Another wall would run through the room there." or "The room would land on Bed."
- "There's no free spot for the copy here or beside it."

The row isn't offered in EXPLORE. On a phone it keeps to one line of glyphs, without the count.

### Room floors

Each zone can have its own floor, so a kitchen can be tile in a wood-floored storey. On the zone's row in **Build → Zones**:

- The list starts on **Storey floor**, the storey's own finish. Choose **Solid**, **Wood**, **Tile**, **Carpet** or **Concrete** for this room.
- The colour box sets the floor colour. It's separate from the zone's tint at the start of the row.
- **Reset** appears once the room has a finish of its own, and goes back to the storey's.

It works on rectangle zones and on those that follow their walls, and it stops at a stairwell and at the porch. The pattern shows in 3D and in the GLB. The 2D plan, the minimap, the blueprint and the SVG show the room's colour, because plans show no floor pattern for a room or a storey. The DXF has no floor finishes.

### Zones and the porch

A recessed porch is outside the house, so it isn't part of any room. A zone drawn across the front of the house stays a rectangle, but its tint stops at the porch and its area leaves the porch out, in the Zones panel, the Statistics panel, the plans and the exports.

A stairwell isn't floor either. Since 2.1.0 a rectangle zone drawn over a stairwell leaves the stairwell's hole out of its area, as a zone that follows its walls always did, so the two agree for the same room: in the Zones panel, the Statistics panel, the room scores, the plans and the SVG and DXF exports.

A zone that would be all porch isn't allowed. Drawn there, nothing is added; dragged there, it goes back when you let go. Either way a notice says "The porch is outside the house, so it can't be a zone." See [[Site and neighbours|Site-and-neighbours]].

### Zones and the cut corner

The corner of an L-shaped house is outside too. A rectangle drawn across it keeps its larger part, and one drawn wholly inside it isn't added: "That corner is outside the house, so it can't be a zone."

### What zones do

- They tint the 2D plan, the minimap, the printed blueprint and the SVG export, with the zone's name and area (the name is left off when it's wider than the zone), in the room's true shape. The DXF has them as outlines with their names and areas, on a ZONES layer.
- An item belongs to a zone when its centre is inside it. The CSV inventory lists each item's zone.
- **Arrange** (Manage → Layout actions) keeps each room's furniture in its zone, and packs what stands outside every zone into the space left over. See [[Furnishing|Furnishing]].
- **Manage → Statistics** has a "By zone" list, under the list of rooms: each zone's item count, cost and area, with the floor's name when the house has more than one floor. See [[Achievements and statistics|Achievements-and-statistics]].
- **Room scores**, at the end of Statistics, name the room each zone's furniture makes (a bed makes a bedroom, a sofa a living room, a toilet with a bathroom sink a bathroom, and so on) and give it up to five stars: decor, a window on its edge, a lamp, no collisions, and room to move. The plan writes them under each zone's name. A zone you draw over a room is what gets scored, so name your rooms with zones to see how they do. See [Room scores](Achievements-and-statistics#room-scores).
- The scores count towards four achievements (A Real Kitchen, Five Stars, Home Sweet Home and Night Owl) and towards the goals of a challenge brief, so a room without a zone counts for none of them. See [[Achievements and statistics|Achievements-and-statistics]] and [[Templates, themes and sets|Templates-themes-and-sets]].
