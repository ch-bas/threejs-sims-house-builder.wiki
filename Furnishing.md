# Furnishing

Furniture, fittings, garden pieces and people are all **items**: they come from the catalogue, belong to one floor, and can be moved, turned, resized, recoloured, grouped and removed. Everything here works the same in 3D and on the [[2D plan|The-2D-plan]].

## The catalogue

There are 69 items in 12 categories: Seating, Tables, Bedroom, Storage, Kitchen, Bathroom, Electronics, Security, Decor, Outdoor, People and Structure (stairs, doors, windows). Every item has a price.

- **FURNISH** mode shows the furniture categories in Build Tools and their items in the catalogue strip, a page at a time. **DESIGN** mode shows the structure.
- **Buy → Catalog** in the side panel lists everything, with a search box and category filters. Typing a search also outlines matching items already placed on the floor in amber.

## Placing an item

- **Drag** a tile onto the lot, in 3D or on the 2D plan. The item lands where you let go.
- **Click** (or tap) a tile to drop the item in the middle of the room. Garden items drop just outside the back (south) wall instead.
- **Keyboard**: Tab to a tile and press **Enter**. The item appears in the middle of the room; move it with the arrow keys, turn it with **R**, then **Enter** to confirm or **Esc** to cancel. A hint chip shows the keys while you place.

Doors, windows and wall cameras snap to the nearest wall. Garden items can only go on the ground floor; on an upper floor their tiles say why they're unavailable.

### The budget

The house has a $25,000 budget. The header shows the running cost, and a purchase that would take you over it asks before going ahead (it's a sandbox, so you can say yes). **Surprise me** only spends what the building has left.

## Selecting

- **Click** an item to select it. **Ctrl/⌘+click** adds or removes items from the selection.
- **Esc** clears the selection. **F** frames the selected item.
- With more than one item selected, a chip at the top of the view offers **Copy**, **Group**, **Ungroup** and **Save as set**, and the side panel shows an **Align** card.

## The item editor

Selecting an item opens a small editor beside it (a bottom sheet on a phone):

- **Rotate** (90°; a wall camera on a flush mount turns 180°), **Mirror**, **Lock / Unlock**, **Copy** (duplicates it) and **Centre** (moves it to the middle of the room; not for wall-mounted items).
- **W / D / H** size sliders.
- Item-specific controls: sofa shape (**Std**, **L** or **U**), and for security cameras the mount (flush or **Stand-off bracket**), **Range** and **FOV**.
- **Colour**: a swatch row plus a custom colour. Colours you use are remembered in a recent strip.
- **Demolish** removes the item.

![The item editor beside a selected sofa](images/item-popover.png)

**Style → size panel** has the same controls and a few more: precise **X / Z** position fields, rotation in degrees, a random colour button, **Sill height** for windows, the **Straight / Winder** switch and up-flight lead-in for stairs, and **Signal Range** / **Coverage Range** for Wi-Fi access points and cameras.

## Locking

Every item **locks itself** when you place it and again after every drag, so finished furniture can't be nudged by accident. A locked item can't be moved, turned, resized or mirrored: its controls are greyed out with an "unlock to…" hint.

- To move something, select it, press **Unlock**, then drag it or use the arrow keys.
- **Manage → Layout actions → Lock all / Unlock all** works on the whole floor.
- A lock pins the position, not the item: **Delete**, **Demolish** and **Clear floor** still remove locked items.
- Copies, duplicates and pastes start unlocked.

## Moving and turning

- **Drag** an unlocked item. With several items selected, dragging any one of them moves them all by the same amount; locked members stay put.
- **Arrow keys** nudge by 0.1 m, or 1 m with **Shift**.
- **R** rotates by 90°, **Shift+R** by 15°. With several items selected, each one turns.
- Releasing a drag over a panel, or off the canvas, cancels it and puts the item back.
- Each drag, nudge or turn is one undo step.

### Snapping

- **Snap to grid** (**G**, or the grid button in the mode panel): dragged items land on a 0.5 m grid.
- **Snap to walls** and **Snap to items** are in the View options menu (the eye button). They pull dragged items flush against walls or line them up with their neighbours. Garden items are never pulled into the house.

## Collisions

Items that overlap each other, poke through a wall or interior wall, sit over a stairwell or stand in the porch turn red and see-through. The Placed Items list (Buy tab) marks them with a red row and ⚠, and the stats count them.

The check is sensible about what can share space: a rug goes under furniture, a lamp or a vase can sit on a table or a side table, chairs tuck under a table, and pictures, mirrors and shelves can hang over a sofa. Doors, windows and cameras only collide with each other. Garden items collide as soon as any part of them is inside the house.

## Copy, paste and duplicate

- **Ctrl+C** copies the selection and **Ctrl+V** pastes it beside the original, keeping the arrangement. Switch floors before pasting to move a furnished corner upstairs.
- **Ctrl+D** (or **Copy** in the editor) duplicates the selected item.
- Pastes arrive unlocked and selected, and each paste is one undo step. Garden items can't be pasted on an upper floor.

## Groups

Select several items and press **Group** on the selection chip. From then on, clicking any member selects the whole group, in 3D and in 2D; **Alt+click** picks a single member. Moving, rotating, aligning, copying and deleting all act on the group. **Ungroup** frees it.

## Align and distribute

With two or more items selected, the **Align** card at the top of the side panel lines them up by their left, centre or right edges, or their top, middle or bottom edges. With three or more, **Distribute X / Z** spaces their centres evenly.

## Furniture sets

**Buy → Furniture Sets** places a ready-made group in the middle of the room: Dining Set, Bedroom Set, Office Set, Kitchen Line and Lounge Set. Sets are squeezed to fit the room; one that can't fit is greyed out with a "Room too small" hint.

To make your own, select an arrangement and press **Save as set** on the selection chip. It keeps the colours, sizes and groups and appears under **Your sets**, ready to place in any house. Delete a saved set from the same panel.

## Surprise me and arranging

- **Surprise me** (mode panel, or Manage → Layout actions) replaces everything on the floor with a room-appropriate set and some decor, hanging pictures and mirrors on the walls. It asks first if the floor has items, keeps the entrance door, and stays within the budget left.
- **Manage → Layout actions → Arrange** sorts the floor three ways: **Pack**, **By cat** (by category) and **By size**. Locked items stay where they are.
- **Clear floor** removes every item on the floor, after asking.

## The Placed Items list

**Buy → Placed Items** lists everything on the active floor with a filter box. Each row can rotate or remove its item, and colliding items are flagged.

## Special items

- **People**: an Adult (an animated mannequin that stands at ease) and a Pet. The mannequin model (about 420 KB) is only downloaded once the house has a person in it or walkers are on; until then a simple jointed figure stands in. The **walkers** button in the mode panel lets people wander the floor.
- **Lamps** (table lamp, floor lamp, pendant, lamppost) light up at night. See Style → Time of Day.
- **Wi-Fi access points** show their signal range as rings, and **security cameras** show a vision cone that turns red when furniture or a person is inside it. **W** toggles the coverage overlay; the camera-cones button in the mode panel toggles the cones. Cameras offer real-world models from the camera menu in the catalogue.

## Statistics and achievements

**Manage → Statistics** shows items, floors, floor area, total area, how much of the floor the furniture covers, cost against the budget, cost by category, and each zone's items, cost and area (see [[The 2D plan|The-2D-plan]] for zones).

**Manage → Achievements** has 15 to unlock, from "First Steps" to "Open Plan". A toast pops up when you earn one.
