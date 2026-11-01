# Building the house

The house is a rectangle of outside walls, split into rooms by interior walls you draw, with doors and windows cut into either kind. Each floor has its own walls, finishes and furniture; the roof sits on the top floor. Most of this lives in **DESIGN** mode and the side panel's **Build** tab.

## Room size and storey height

**Build → Room Settings**:

- **Layout Name**: the house name, shown in the lot badge and used for file names when you export.
- **Width** and **Depth**: 2–20 m each. The value applies when you press Enter or leave the field. Doors, windows and wall cameras move with their walls, and zones are kept inside the house.
- **Storey height**: the active floor's floor-to-floor height, 1–6 m (3 m by default). Try 2.5 m for a basement or 1.1 m for a loft knee wall; everything above stacks on it. Once you've changed it, a **Reset** button beside the field puts it back to the standard 3 m.
- **Floor colour** for the active floor.
- **Floor Plan Image**: upload a drawing of the house to trace over, with opacity, fit and a 3D relief effect. See [[Tracing a floor plan|Tracing-a-floor-plan]].

## Walls: Up, Cut and Down

The walls pill (top right) only changes the view, never the house. Its first button, **2D**, switches to the [[2D plan|The-2D-plan]]; the other three choose how the walls stand:

- **Up**: every wall standing. With **All** floors on, this shows the whole building with its roof.
- **Cut**: the walls between you and the room are hidden as you orbit. This is the usual working view.
- **Down**: all walls lowered, for a clear look at the floor.

![The house with every floor shown and all walls up](images/exterior-all-floors.png)

## Interior walls and rooms

In DESIGN mode, **Walls** in Build Tools draws interior walls point by point, with snapping to corners, wall ends and T-junctions, and the **Room Stamp** panel draws a whole room outline (rectangle, L, U, T, plus, hexagon or octagon) in one go. Click any wall to select it; **Delete** removes an interior wall or hides an outside one. Interior walls can also be drawn, selected and demolished on the [[2D plan|The-2D-plan]]. All of this, and the named room zones, is on [[Rooms and zones|Rooms-and-zones]].

![The wall tool: the Paint panel and Room Stamp on the left, and the first-point hint at the top](images/wall-tool.png)

## Doors and windows

In DESIGN mode, press **Openings** and drag a **Door** or **Window** onto the lot. It snaps to the nearest wall, outside or interior, faces the right way and cuts its opening through the wall. Dragging it later slides it along walls in the same way.

- Doors and windows are wall-mounted: **Centre** is disabled for them, and typed positions, Align or a group rotate always put them back on a wall.
- A window's **Sill height** is in the size panel (Style tab, with the window selected). The hole in the wall always matches the window.
- **Mirror** swings a door from the other jamb, in 3D and on the exported plans.

## Paint and patterns

The **Paint** panel opens with the wall tool, or whenever you click a wall:

- **Walls / Floor** switches what you're painting.
- **Wall pattern**: Solid, Siding, Brick, Panel, Paper or Plaster. **Floor pattern**: Solid, Wood, Tile, Carpet or Concrete. All patterns are drawn by the app, so there's nothing to download.
- **Apply to**: All, or one side (N, E, S, W). A selected interior wall takes the colour itself.
- **Wall colour**: palettes (Pastels, Warm, Cool, Neutral for walls; Wood, Stone, Bold for floors) plus a custom colour.
- **Wall visibility**: N, E, S, W buttons. An outside wall you've hidden (select it and press Delete) is shown crossed out; click it to bring the wall back.

**Build → 🎨 Walls & Floor** in the side panel has the same **Floor Pattern** and **Wall Pattern** lists for the active floor, plus a colour picker for each outside wall (**North wall**, **South wall**, **East wall**, **West wall**). **Style → Themes** (Modern, Rustic, Minimalist, Cozy, Tropical) recolours walls, floors and furniture across every floor in one step; Undo reverts it. See [[Templates, themes and sets|Templates-themes-and-sets]].

## Roof and dormers

**Build → Roof** chooses **No roof**, **Flat**, **Gable** or **Hipped** and its colour, and adds dormers (ribbon window, casement pair, French doors with side lights, or French doors with a Juliet balcony) to a sloping roof. The roof sits on the highest floor and is drawn in 3D only. See [[Roof and dormers|Roof-and-dormers]].

## Site, street and entrance

**Build → Site** tilts the ground from the street to the garden, adds neighbours either side, along the street and across the road, chooses a front garden or a pavement, and sets the front door back into a recessed porch. See [[Site and neighbours|Site-and-neighbours]].

## Outdoor scenery

The lawn, path ring, bushes and the trees around the lot are scenery, not items. Turn them off with **Outdoor scenery** in the View options menu (the eye button in the mode panel; see [[Views and tools|Views-and-tools]]). Garden items you place yourself (trees, fences, pools and so on) are covered in [[Furnishing|Furnishing]].
