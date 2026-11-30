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

Since 2.1.0 an L-shaped house takes any roof: flat, gable or hipped, or none (see [[Roof and dormers|Roof-and-dormers]]). Room Settings says so under the shape: "A flat, gable or hipped roof; dormers need a rectangular house."

- **Dormers**: none. A roof with dormers can't have its corner cut until they're removed, and the Roof panel's **Add dormer** is greyed out on an L, with "Dormers stand only on a rectangular house's roof: fill in the corner cut-out to add one." Switching an L's flat roof to gable or hipped drops any dormers the roof still kept, with a notice ("The dormers are gone: an L-shaped house's roof takes none.") and **Undo**.

### When a cut is refused

The house stays as it was and a notice gives the reason:

| Notice | What to do |
| --- | --- |
| "Dormers stand only on a rectangular house's roof. Remove the dormers before cutting the corner." | Remove the dormers in **Build → Roof** first. |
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

In DESIGN mode, **Walls** in Build Tools draws interior walls point by point, with snapping to corners, wall ends, T-junctions, 15° steps and a 0.1 m grid, and you can type an exact length, in metres or in feet and inches. The **Room Stamp** panel drops a whole room outline (rectangle, L, U, T, plus, hexagon or octagon) where you click, or at the size you drag. Click any wall to select it; **Delete** removes an interior wall, with the doors, windows and hung decor on it (sold back in the same undoable step), or hides an outside one. Drag a selected interior wall or either of its ends to move it, and connected walls, doors, windows and hung decor come along. A move that would leave a picture, mirror, shelf or clock over a door or window is refused. All of this works in 3D and on the [[2D plan|The-2D-plan]], and the full steps, with closed rooms and zones, are on [[Rooms and zones|Rooms-and-zones]].

![The wall tool: the Paint panel and Room Stamp on the left, and the first-point hint at the top](images/wall-tool.png)

## Doors and windows

In DESIGN mode, press **Openings** and drag a door or window onto the lot. It snaps to the nearest wall, outside or interior, faces the right way and cuts its opening through the wall. Dragging it later slides it along walls in the same way.

A placed door or window stays lined up with its wall. **R** turns it round on that wall, so it opens to the other side, and the **Rotation (°)** field in the item editor takes only those two ways. **Shift+R**, or another angle typed in the field, is refused with a reason, for example "Door stays lined up with its wall: it can only be turned round." A barn or pocket door that would run its track off the wall when turned round is refused too.

### Door and window types

Openings has more than the plain **Door** and **Window**. The strip holds them all over three pages, with the stairs and the **Column**; version 2.0.0 added seven doors and five windows:

| Type | Size | What it is |
| --- | --- | --- |
| **Door** | 0.9 × 2.05 m | One leaf that swings open. |
| **Double Door** | 1.6 × 2.1 m | Two leaves hung on both jambs, meeting in the middle. |
| **Sliding Door** | 2.0 × 2.1 m | Two glazed panes; one stays put and the other slides across it. |
| **Archway** | 1.2 × 2.2 m | An open arch with no door in it. |
| **Window** | 1.2 × 1.2 m | The usual four-pane window. |
| **Tall Window** | 0.8 × 2.0 m | Tall and narrow, with a low 0.3 m sill. |
| **Picture Window** | 1.8 × 1.4 m | One large fixed pane. |
| **French Doors** | 1.5 × 2.1 m | Two glazed leaves that swing open, meeting in the middle. |
| **Glazed Door** | 0.9 × 2.05 m | One swinging leaf with glass panes. |
| **Barn Door** | 1.0 × 2.1 m | A plank leaf hung from a rail over the opening; it slides along the wall. |
| **Pocket Door** | 0.9 × 2.05 m | Slides into a pocket inside the wall. Interior walls only. |
| **Bi-fold Door** | 0.9 × 2.05 m | Two panels that fold to one side of the opening. |
| **Garage Door** | 2.4 × 2.2 m | A panelled door that lifts up under the ceiling. |
| **Front Door with Side Lights** | 1.6 × 2.1 m | One swinging leaf between two glazed side panels. |
| **Round Window** | 0.7 × 0.7 m | A porthole, with a 1.3 m sill. |
| **Casement Window** | 1.0 × 1.2 m | Side-hung casements. |
| **Arched Window** | 0.9 × 1.6 m | A round-headed window, with a 0.6 m sill. |
| **High Strip Window** | 2.0 × 0.4 m | A long, low strip high up the wall, with a 1.7 m sill. |
| **Shuttered Window** | 1.0 × 1.2 m | A four-pane window with a pair of shutters folded back outside. |

To change a door or window you've already placed, select it and pick another **Type** in the item editor: **Single**, **Double**, **Sliding**, **Arch**, **French**, **Glazed**, **Barn**, **Pocket**, **Bi-fold**, **Garage** or **Front** for a door, **Panes**, **Tall**, **Fixed**, **Round**, **Casement**, **Arched**, **Strip** or **Shutters** for a window. It takes that type's size and price, and its name if you hadn't renamed it, and stays on its wall. Under the [[hard budget|Budget]], a dearer type you can't afford is refused with the reason. A locked door or window has to be unlocked first.

![From the garden: a double door, a tall window, a sliding door, another tall window and an archway on the ground floor, and picture windows either side of a four-pane window upstairs](images/door-types.png)

![The new doors and windows from outside: a garage door, a round window, a front door with side lights, an arched window, French doors, a glazed door and a shuttered window](images/doors-windows-outside.png)

All the new doors open in the [[walkthrough|Walkthrough]] and for the walkers: the hinged ones swing, a barn door slides along its rail, a pocket door into its wall, a bi-fold folds and a garage door lifts.

### Barn and pocket doors need room for their track

A barn door slides along the wall on a rail, and a pocket door slides into a cavity inside the wall, so each needs a door's width of clear wall beside its opening. A barn door's rail runs out past one jamb (**Mirror** sends it the other way); a pocket door's pocket is on the other side. Placing, dragging, turning, copying, mirroring or switching to one of these types is refused, with the reason, when the track would:

- run past the end of the wall, or into another wall that meets it;
- run across the recessed porch's opening in the front wall;
- run across another door or window in the same wall (and a door or window can't be put down in an existing track).

A **pocket door** goes only in an interior wall: an outer wall has no cavity for it ("A pocket door slides into a partition: put it in an inside wall."). A **barn door** can go in either; in an outer wall its leaf hangs on the inside. A pocket door hides inside the wall, so nothing stands in its way, but anything standing along a barn door's path, including a picture or mirror hung low enough, is flagged like furniture in a door's swing (see below), and a room's room-to-move star counts the barn door's slide on the inside of the wall.

A **shuttered window** folds its shutters back on the outside of the house; one that would lie across the porch's opening is left off, and a shuttered window in an interior wall has none.

![Inside the same house: a fireplace, a barn door on its rail, a column, a pocket door, a room divider, a bi-fold door and a wood-burning stove](images/barn-pocket-bifold.png)

### Which way a door opens

A door with hinged leaves (a single, double, French, glazed or front door) has an **Opens** row in the item editor: **Inward**, into the room it faces, or **Outward**; a bi-fold has one too, for the side it folds out to. On the plan and in the exports its swing is drawn on that side, and in the [[walkthrough|Walkthrough]] an outward door always opens that way. **Mirror** still swings it from the other jamb. Sliding, barn, pocket and garage doors and archways have no swing, so they have no Opens row. The plan, the SVG and the DXF draw each new type in its own way: a barn door's leaf on the wall's face with its rail running on past the opening, a pocket door's leaf with the pocket it slides into, a bi-fold's two panels as a zig-zag, a garage door shut across the opening with where it lies open under the ceiling, a front door's side lights, a casement's sashes swung out and a window's shutters folded back. Parts that are overhead or out of the way (the rail, the pocket, the open garage door, the swung sashes) are dashed where the format can.

The plan warns you when something stands where a door swings open: the quarter circle the leaf sweeps is washed amber, and the door's editor says so, for example "The Armchair stands where it swings open." Select the armchair instead and it says "It stands where the Door swings open." It's a warning, not a collision: nothing turns red and Arrange isn't held up, but since 1.38.0 a room with furniture in a door's swing loses its room-to-move star (see [Room scores](Achievements-and-statistics#room-scores)). Rugs, mats, people, pets and anything on or in the wall don't count. See [[The 2D plan|The-2D-plan]].

![The 2D plan with an armchair in a door's swing: the swing is washed amber, and the item editor says "The Armchair stands where it swings open."](images/door-swing-warning.png)

### Placing and fitting

- Doors and windows are wall-mounted: **Centre** is disabled for them, and typed positions, Align or a group rotate always put them back on a wall. One dragged quickly past the end of its wall stops at that end.
- A window's **Sill height** is in the size panel (Style tab, with the window selected). The hole in the wall always matches the window.
- **Mirror** swings a door from the other jamb, in 3D and on the exported plans. On a sliding door it swaps which pane slides, on a bi-fold the side it folds to, and on a barn or pocket door the side its track runs to.

In an outside wall, a door or window sits back in a lined reveal (head, jambs and, under a window, a sill board), so the sun shades a real recess and the window sill still sticks out. Curtains hung in front of one stand clear of it. Only the look changes: the item's position, the plan and collisions are as before. Phones leave the reveals out, and the doors and windows sit flush in the wall.

## Paint and patterns

The **Paint** panel opens with the wall tool, or whenever you click a wall:

- **Walls / Floor** switches what you're painting.
- **In / Out** (top of the panel, for the outside walls): whether the pattern and colours you pick go on the rooms' side of the outside walls or on the outside. See [Outside finish](#outside-finish).
- **Wall pattern**: Solid, Siding, Brick, Panel, Paper, Plaster or Tile. Tile is a small white wall tile for kitchens and bathrooms. **Floor pattern**: Solid, Wood, Tile, Carpet or Concrete. All patterns are drawn by the app, so there's nothing to download.
- **Apply to**: All, or one side (N, E, S, W). A selected interior wall takes the pattern and colour itself, on one face or both: see [Painting each side of a wall](#painting-each-side-of-a-wall).
- **Wall colour**: palettes (Pastels, Warm, Cool, Neutral for walls; Wood, Stone, Bold for floors) plus a custom colour.
- **Wall visibility**: N, E, S, W buttons. An outside wall you've hidden (select it and press Delete) is shown crossed out; click it to bring the wall back. A hidden wall takes its doors and windows with it, in 3D and in the GLB, so no frame is left hanging in the air; they come back with the wall.

Patterns are drawn at true scale: wood floors have 14 cm boards with staggered joints, and brick and siding have real proportions, running on from one floor to the next without a seam. Floors and walls catch the light, and on a computer or tablet the joints, grout and mortar are in relief. Phones draw the patterns at a smaller size, without the relief.

**Build → 🎨 Walls & Floor** in the side panel has the same **Floor Pattern** and **Wall Pattern** lists (the inside finish) for the active floor, plus a colour picker for each outside wall (**North wall**, **South wall**, **East wall**, **West wall**). **Style → Themes** (Modern, Rustic, Minimalist, Cozy, Tropical) recolours walls, floors and furniture across every floor in one step; Undo reverts it. See [[Templates, themes and sets|Templates-themes-and-sets]].

### Outside finish

The outside walls have two faces, and each can have its own finish. The **In / Out** switch at the top of the Paint panel says which one you're painting:

- **In** (the default) paints the rooms' side of the outside walls, as before.
- **Out** paints the facade. The pattern you pick goes on all four sides of the active storey's outside; the colour goes on the sides chosen under **Apply to**.

Until you paint the outside, it wears the inside finish, as every house did before. Once it differs, a small undo-arrow button appears beside the switch while **Out** is on: **Match inside** gives the facade the inside finish again. Each storey has its own facade, so a brick ground floor can carry a rendered upper storey.

The facade goes everywhere the outside of the house shows: the gable ends of a pitched roof carry the top storey's outside finish, the recessed porch's back wall faces the street in the facade colour, and the reveals round doors and windows take it too. The GLB export has it. The walls pill's **Cut** and **Down** show you the inside, so look at the outside with the walls **Up**, or hide one side under **Wall visibility** to see both at once.

![A house with brick outside and cream plaster inside, its south wall hidden: the brick on the east wall's outside and the plaster on the walls inside, with the Paint panel set to Out and Brick](images/outside-finish.png)

### Painting each side of a wall

Select an interior wall and three buttons appear under **Apply To**: **Side A**, **Side B** and **Both**. Each side's dot shows its colour now. The side you clicked is already chosen, so the next pattern or colour goes on the face you were looking at: in 3D that's the face towards the camera, and on the plan the side of the line you clicked. Choose **Both** to do the two faces at once. A partition takes the same patterns as the outside walls, so a bathroom wall can be tiled on its bathroom side and papered on the bedroom side. A wall painted back to one colour and one pattern is a plain wall again. The In / Out switch only applies to the outside walls, so it isn't shown while a partition is selected.

### Room floors

A room can have its own floor, separate from the storey's. Name it as a zone, then choose a pattern and colour on its row in **Build → Zones**. See [[Rooms and zones|Rooms-and-zones]].

## Roof and dormers

**Build → Roof** chooses **No roof**, **Flat**, **Gable** or **Hipped**, its colour and, for a pitched roof, its pitch and the gable's ridge direction, and adds dormers (ribbon window, casement pair, French doors with side lights, or French doors with a Juliet balcony) to a sloping roof. The roof sits on the highest floor and is drawn in 3D only. An L-shaped house takes any of them, but no dormers. See [[Roof and dormers|Roof-and-dormers]].

## Site, street and entrance

**Build → Site** tilts the ground from the street to the garden, adds neighbours either side, along the street and across the road, chooses a front garden or a pavement, and sets the front door back into a recessed porch. See [[Site and neighbours|Site-and-neighbours]].

## Outdoor scenery

The lawn, path ring, bushes and the trees around the lot are scenery, not items. Turn them off with **Outdoor scenery** in the View options menu (the eye button in the mode panel; see [[Views and tools|Views-and-tools]]). Garden items you place yourself (trees, fences, pools and so on) are covered in [[Furnishing|Furnishing]].
