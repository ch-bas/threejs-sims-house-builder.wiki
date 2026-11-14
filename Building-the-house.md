# Building the house

The house is a rectangle of outside walls, or an L if you cut a corner out, split into rooms by interior walls you draw, with doors and windows cut into either kind. Each floor has its own walls, finishes and furniture; the roof sits on the top floor. Most of this lives in **DESIGN** mode and the side panel's **Build** tab.

## Room size and storey height

**Build → Room Settings**:

- **Layout Name**: the house name, shown in the lot badge and used for file names when you export.
- **Width** and **Depth**: 2–20 m (6' 7" to 65' 7") each. The value applies when you press Enter or leave the field. Doors, windows and wall cameras move with their walls, and zones are kept inside the house.
- **House shape**: Rectangle, or an L with one corner cut out. See [L-shaped house](#l-shaped-house).
- **Storey height**: the active floor's floor-to-floor height, 1–6 m (3 m by default). Try 2.5 m for a basement or 1.1 m for a loft knee wall; everything above stacks on it. Once you've changed it, a **Reset** button beside the field puts it back to the standard 3 m.
- **Floor colour** for the active floor.

The labels say which unit the fields take: "Width (metres)", or "Width (feet)" when **View options → m | ft** is set to **ft**. In feet, a field shows its value as `19' 8"` and reads `12'6"`, `12'-6"`, `6 1/2"`, `12.5 ft` or `3.5 m`; the up and down arrow keys step the width and depth by 6 inches. See [[Views and tools|Views-and-tools]] for every form it takes. The house is stored in metres either way, so a value you don't touch never moves by the rounding to the inch.
- **Floor Plan Image**: upload a drawing of the house to trace over, with opacity, fit and a 3D relief effect. See [[Tracing a floor plan|Tracing-a-floor-plan]].

## L-shaped house

**Build → Room Settings → House shape** cuts a corner out of the building, on every floor. Choose **L: front left corner out**, **L: front right corner out**, **L: back left corner out** or **L: back right corner out**. The front is the street side, the top edge of the 2D plan. **Rectangle** fills the corner in again.

![An L-shaped house with a flat roof, seen from the garden, with a table and a bench in the cut corner](images/l-shaped-house.png)

**Cut width** and **Cut depth** appear under the list. A new cut takes about half the house each way. Each size is at least 1 m, and the cut has to leave 2 m of house on each wing. The two new walls take the colour of the side they face, and hiding a side in **Wall visibility** hides its new wall too.

When you cut a corner, on every floor:

- Indoor items in the corner move to the nearest clear spot, and doors and windows settle on a wall that's left. Pictures, mirrors, shelves and clocks move along their wall to a spot clear of doors and windows.
- Interior walls stop at the corner's edge.
- Zones are trimmed to the new shape. A zone with nothing left is removed.
- Garden items stay where they are. The corner is outside, so a table or a tree can stand there.

A notice says what moved, for example "Moved 3 items out of the cut corner. Removed 1 zone in the cut corner.", with **Undo**. Filling a corner in leaves any garden item there standing indoors, and the notice says that too.

The whole editor follows the real outline: furniture, doors, walls, zones, Statistics areas, the walkthrough, the 2D plan and every export. The header's **Room** chip still shows the overall width and depth.

Selecting an outside wall of an L-shaped house outlines every face that side's paint covers, including the short wall of the notch that faces the same way, so you can see what a colour will change before you pick it. Focusing the camera on a garden item standing in the notch keeps the camera out of the other wing.

### What an L-shaped house can't do

- **Roof**: flat or none. **Gable** and **Hipped** are greyed out in the Roof panel, and the panel says "A gable or hipped roof can't cover an L-shaped house yet. Remove the corner cut-out first." See [[Roof and dormers|Roof-and-dormers]].
- **Dormers**: none, because they need a sloping roof.

### When a cut is refused

The house stays as it was and a notice gives the reason:

| Notice | What to do |
| --- | --- |
| "A gable or hipped roof can't cover an L-shaped house yet. Choose a flat roof or no roof first." | Change **Build → Roof** first. |
| "A cut-out has to leave 2 m of house on each wing." | Make the cut smaller. |
| "The Stairs stands in that corner. Move it first." | Move the stairs, on whichever floor they're on. |
| "The Double Bed is locked and would have to move. Unlock it first." | Unlock the item, or move it yourself. |
| "There is no clear spot left for the Sofa. Make room or remove it first." | Clear some floor. |
| "The Door would land on the Window. Move one of them first." | Move one of the two openings. |
| "That corner would cut through the recessed entrance. Move the entrance first." | Move the entrance along the wall in **Build → Site**. |

Making the house smaller is refused the same way when the cut would no longer fit: "The house has to keep 2 m on each wing beside its cut corner."

## Walls: Up, Cut and Down

The walls pill (top right) only changes the view, never the house. Its first button, **2D**, switches to the [[2D plan|The-2D-plan]]; the other three choose how the walls stand:

- **Up**: every wall standing. With **All** floors on, this shows the whole building with its roof.
- **Cut**: the walls between you and the room are hidden as you orbit. This is the usual working view.
- **Down**: all walls lowered, for a clear look at the floor.

Doors and windows hide with their wall, on an L-shaped house too, so none is left standing in mid-air.

![The house with every floor shown and all walls up](images/exterior-all-floors.png)

## Interior walls and rooms

In DESIGN mode, **Walls** in Build Tools draws interior walls point by point, with snapping to corners, wall ends, T-junctions, 15° steps and a 0.1 m grid, and you can type an exact length, in metres or in feet and inches. The **Room Stamp** panel drops a whole room outline (rectangle, L, U, T, plus, hexagon or octagon) where you click, or at the size you drag. Click any wall to select it; **Delete** removes an interior wall or hides an outside one. Drag a selected interior wall or either of its ends to move it, and connected walls, doors, windows and hung decor come along. A move that would leave a picture, mirror, shelf or clock over a door or window is refused. All of this works in 3D and on the [[2D plan|The-2D-plan]], and the full steps, with closed rooms and zones, are on [[Rooms and zones|Rooms-and-zones]].

![The wall tool: the Paint panel and Room Stamp on the left, and the first-point hint at the top](images/wall-tool.png)

## Doors and windows

In DESIGN mode, press **Openings** and drag a **Door** or **Window** onto the lot. It snaps to the nearest wall, outside or interior, faces the right way and cuts its opening through the wall. Dragging it later slides it along walls in the same way.

- Doors and windows are wall-mounted: **Centre** is disabled for them, and typed positions, Align or a group rotate always put them back on a wall. One dragged quickly past the end of its wall stops at that end.
- A window's **Sill height** is in the size panel (Style tab, with the window selected). The hole in the wall always matches the window.
- **Mirror** swings a door from the other jamb, in 3D and on the exported plans.

In an outside wall, a door or window sits back in a lined reveal (head, jambs and, under a window, a sill board), so the sun shades a real recess and the window sill still sticks out. Curtains hung in front of one stand clear of it. Only the look changes: the item's position, the plan and collisions are as before. Phones leave the reveals out, and the doors and windows sit flush in the wall.

## Paint and patterns

The **Paint** panel opens with the wall tool, or whenever you click a wall:

- **Walls / Floor** switches what you're painting.
- **Wall pattern**: Solid, Siding, Brick, Panel, Paper or Plaster. **Floor pattern**: Solid, Wood, Tile, Carpet or Concrete. All patterns are drawn by the app, so there's nothing to download.
- **Apply to**: All, or one side (N, E, S, W). A selected interior wall takes the colour itself, on one face or both: see [Painting each side of a wall](#painting-each-side-of-a-wall).
- **Wall colour**: palettes (Pastels, Warm, Cool, Neutral for walls; Wood, Stone, Bold for floors) plus a custom colour.
- **Wall visibility**: N, E, S, W buttons. An outside wall you've hidden (select it and press Delete) is shown crossed out; click it to bring the wall back.

Patterns are drawn at true scale: wood floors have 14 cm boards with staggered joints, and brick and siding have real proportions, running on from one floor to the next without a seam. Floors and walls catch the light, and on a computer or tablet the joints, grout and mortar are in relief. Phones draw the patterns at a smaller size, without the relief.

**Build → 🎨 Walls & Floor** in the side panel has the same **Floor Pattern** and **Wall Pattern** lists for the active floor, plus a colour picker for each outside wall (**North wall**, **South wall**, **East wall**, **West wall**). **Style → Themes** (Modern, Rustic, Minimalist, Cozy, Tropical) recolours walls, floors and furniture across every floor in one step; Undo reverts it. See [[Templates, themes and sets|Templates-themes-and-sets]].

### Painting each side of a wall

Select an interior wall and three buttons appear under **Apply To**: **Side A**, **Side B** and **Both**. Each side's dot shows its colour now. The side you clicked is already chosen, so the next colour goes on the face you were looking at: in 3D that's the face towards the camera, and on the plan the side of the line you clicked. Choose **Both** to paint the two faces at once. A wall painted back to one colour is a plain wall again.

### Room floors

A room can have its own floor, separate from the storey's. Name it as a zone, then choose a pattern and colour on its row in **Build → Zones**. See [[Rooms and zones|Rooms-and-zones]].

## Roof and dormers

**Build → Roof** chooses **No roof**, **Flat**, **Gable** or **Hipped** and its colour, and adds dormers (ribbon window, casement pair, French doors with side lights, or French doors with a Juliet balcony) to a sloping roof. The roof sits on the highest floor and is drawn in 3D only. An L-shaped house takes a flat roof or none. See [[Roof and dormers|Roof-and-dormers]].

## Site, street and entrance

**Build → Site** tilts the ground from the street to the garden, adds neighbours either side, along the street and across the road, chooses a front garden or a pavement, and sets the front door back into a recessed porch. See [[Site and neighbours|Site-and-neighbours]].

## Outdoor scenery

The lawn, path ring, bushes and the trees around the lot are scenery, not items. Turn them off with **Outdoor scenery** in the View options menu (the eye button in the mode panel; see [[Views and tools|Views-and-tools]]). Garden items you place yourself (trees, fences, pools and so on) are covered in [[Furnishing|Furnishing]].
