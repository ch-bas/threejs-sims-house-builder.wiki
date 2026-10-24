# Building the house

The house is a rectangle of outside walls, split into rooms by interior walls you draw, with doors and windows cut into either kind. Each floor has its own walls, finishes and furniture; the roof sits on the top floor. Most of this lives in **DESIGN** mode and the side panel's **Build** tab.

## Room size and storey height

**Build → Room Settings**:

- **Layout Name**: the house name, shown in the lot badge and used for file names when you export.
- **Width** and **Depth**: 2–20 m each. The value applies when you press Enter or leave the field. Doors, windows and wall cameras move with their walls, and zones are kept inside the house.
- **Storey height**: the active floor's floor-to-floor height, 1–6 m (3 m by default). Try 2.5 m for a basement or 1.1 m for a loft knee wall; everything above stacks on it.
- **Floor Color** for the active floor.
- **Floor Plan Image**: upload a drawing or photo of a plan to trace over. It sits on the ground floor, with an opacity slider, a fit mode (Stretch, Cover or Contain) and an optional 3D displacement effect. The image is kept with the house but left out of share links and restore points, because it can be large.

## Walls: Up, Cut and Down

The walls pill (top right) only changes the view, never the house:

- **Up**: every wall standing. With **All** floors on, this shows the whole building with its roof.
- **Cut**: the walls between you and the room are hidden as you orbit. This is the usual working view.
- **Down**: all walls lowered, for a clear look at the floor.

![The house with every floor shown and all walls up](images/exterior-all-floors.png)

## Interior walls

In DESIGN mode, press **Walls** in Build Tools. Three things happen: a hint asks you to place the first wall point, the **Paint** panel opens and the **Room Stamp** panel appears.

- **Draw**: click a point on the floor, then click again to lay a wall to it; each click extends the chain. Points snap to existing wall ends and building corners, onto the body of an existing wall (for a clean T-junction), and square to the previous segment.
- **Stop**: press **Esc** to end the current chain; press it again (or press **Walls** again) to leave the tool. On a touch screen, tap **Walls**.
- **Select a wall**: click any wall in 3D, in any mode. It's outlined and the Paint panel targets it.
- **Delete**: with a wall selected, **Delete** removes an interior wall, or hides an exterior one (an open side). Hidden exterior walls are listed crossed out under **Wall visibility** in the Paint panel; click one to bring it back.
- **Clear interior walls** (Manage → Layout actions) removes every interior wall on the floor, after asking.

![The wall tool: the Paint panel and Room Stamp on the left, and the first-point hint at the top](images/wall-tool.png)

### Room stamps

The **Room Stamp** panel draws a closed outline of interior walls in one go: pick Rectangle, L-Shape, U-Shape, T-Shape, Plus, Hexagon or Octagon, set the width and depth with the sliders, and press **Stamp Room**. The whole stamp is one undo step.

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

**Build → Walls & Floor** has the same pattern pickers. **Style → Themes** (Modern, Rustic, Minimalist, Cozy, Tropical) recolours walls, floors and furniture across every floor in one step; Undo reverts it.

## Roof and dormers

**Build → Roof**:

- **Style**: None, Flat, Gable or Hipped, on top of the highest floor, with a **Colour**.
- **Dormers** (gable and hipped roofs): **Add dormer**, then choose its slope (north is the street side, south the garden), its face (Ribbon window, Casement pair, French doors + side lights, or French doors + Juliet balcony), its width and offset along the slope, and a finish colour. Width and offset are limited to what fits on the slope.

The roof shows in 3D only. With the walls **Up** you see it on the top floor, or over the whole building with **All** floors.

## Site, street and entrance

**Build → Site** shapes the lot around the house. The street always runs along the north (front) side.

- **Sloped site**: a **Street level** and a **Garden level** in metres, relative to the ground floor (−3 to 6 m). The road, paths and planting follow the slope, and the lot is dug out around the house with earth banks over any buried wall.
- **Neighbours**: **West** and **East** add party-wall houses either side, built to your eaves and roofed like yours. **Street** continues a row of houses along the road and **Across the road** adds a facing row. Every house differs (width, storeys, roof, brick or render, windows, door, chimney, bay or dormer) but the street is seeded, so the same design always shows the same street, through reloads and share links. **Shuffle street** rolls a new one, and Undo rolls it back.
- **Frontage**: **Front garden**, or **Pavement** running right up to the front wall, town-terrace style.
- **Recessed entrance**: a porch set into the front wall on the storey at street level, with side reveals, a soffit, steps up from the street and an ordinary door on the wall across the back. Set its width, depth and offset; the fields stop at what fits. If no storey is at street level, the panel says why it can't be built. The porch's back wall and its door can't be deleted or dragged away while the entrance is on.

The site is drawn in 3D only; the Site and Roof panels say so while the 2D plan is up. The recessed entrance does appear on the 2D plan and the exports.

## Outdoor scenery

The lawn, path ring, bushes and the trees around the lot are scenery, not items. Turn them off with **Outdoor scenery** in the View options menu (the eye button in the mode panel). Garden items you place yourself (trees, fences, pools and so on) are covered in [[Furnishing|Furnishing]].
