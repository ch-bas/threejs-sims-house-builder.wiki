# Furnishing

Furniture, fittings, garden pieces and people are all **items**: they come from the catalogue, belong to one floor, and can be moved, turned, resized, recoloured, grouped and removed. Everything here works the same in 3D and on the [[2D plan|The-2D-plan]].

## The catalogue

There are 158 items in 12 categories (80 of them new in 2.0.0): Seating, Tables, Bedroom, Storage, Kitchen, Bathroom, Electronics (labelled **Tech** in the Furniture panel), Security, Decor, Outdoor, People and Structure (stairs, and doors and windows of several types). Every item has a price. The [[Catalogue|Catalogue]] page lists them all with their sizes and prices.

- **FURNISH** mode shows the furniture categories in the **Furniture** panel and their items in the catalogue strip, a page at a time. **DESIGN** mode shows the structure.
- **Buy → Catalogue** in the side panel lists everything, with a search box and category filters. Typing a search also outlines matching items already placed on the floor in amber.

### Colours before you place

Some items come in a few colours, and you choose before you place: the sofa, armchair, double bed, refrigerator, bar stool, microwave, washing machine and ceiling fan, and since 2.0.0 many of the new pieces, from the loveseat and the single bed to the wall cupboard, the chandelier and the parasol (the [[Catalogue|Catalogue]] lists every item's colours). Their tiles carry a row of small colour dots in the top-right corner, in the catalogue strip and in **Buy → Catalogue**. Click a dot to pick that colour; the ringed dot is the one the tile will place, whichever way you place it (a click, a drag or the keyboard). The pick stays on the tile until you change it, and a tile you haven't touched places its first colour. On a touch screen the dots would be too small for a finger, so the corner holds one round colour button instead: it shows the picked colour with the next one peeking out behind it, and each tap moves on to the next colour.

![The seating tiles in the catalogue strip, with colour dots on the armchair, sofa and bar stool](images/catalogue-colours.png)

After placing, the item editor offers the same colours again among its swatches, and any other colour still works. The dots stay out of the Tab order: from the keyboard, place the item, then pick its colour in the item editor.

### New in the catalogue

Four everyday pieces joined the catalogue in 1.33.0: a **Microwave** (it comes on its own base cupboard, because items stand on the floor), a **Washing Machine** (under Bathroom), a **Bar Stool** to set along a counter or an island, and a **Ceiling Fan**, which hangs from the ceiling like the pendant light. See the [[Catalogue|Catalogue]] for their sizes and prices.

![A kitchen with the four new pieces: a microwave in the run, a washing machine at its end, bar stools at the island and a ceiling fan overhead](images/new-staples.png)

### Catalogue II (2.0.0)

Version 2.0.0 doubled the catalogue with 80 items:

- **Seating and tables**: an office chair, rocking chair, recliner, loveseat, corner sofa, chaise longue, ottoman, bean bag, high chair and dining bench; round dining, bistro, console, farmhouse, glass coffee and bar tables.
- **Bedroom and storage**: single and bunk beds, a cot, a day bed, a vanity table, a chest of drawers and a blanket box; a coat stand, shoe cabinet, sideboard, display cabinet, filing cabinet, cube shelving, ladder shelf, wine rack and toy box.
- **Kitchen, bathroom and utility**: a kitchen island, oven tower, American fridge freezer, corner counter, double vanity, freestanding bath, corner shower, tumble dryer, laundry basket and ironing board, and six pieces that hang on the wall: a cooker hood, wall cupboard, heated towel rail, mirror cabinet, radiator and combi boiler.
- **Decor and lighting**: a chandelier, wall light and arc floor lamp, which all light up at night, an upright piano, aquarium, hi-fi speakers, a cactus and an indoor palm, and a fireplace and wood-burning stove whose fires glow after dark, a folding room divider and (in DESIGN → Openings) a column.
- **Garden**: a sun lounger, parasol, hammock, swing set, trampoline, garden shed, vegetable patch and fire pit.
- **Doors and windows**: French, glazed, barn, pocket, bi-fold and garage doors, a front door with side lights, and round, casement, arched, high strip and shuttered windows. See [[Building the house|Building-the-house]].

![The editor in Japanese with Catalogue II pieces: a kitchen with an oven tower, an American fridge, a wall cupboard, a cooker hood and an island with bar stools, a farmhouse table under a chandelier, a fireplace, loveseat, recliner and upright piano, and outside a parasol over two sun loungers, a fire pit, a trampoline and a vegetable patch](images/editor-japanese.png)

#### Wall-hung kitchen and bathroom units

The cooker hood, wall cupboard, towel rail, mirror cabinet, radiator and boiler snap to a wall like a picture and hang at their usual height, so a wall cupboard goes over a counter and a mirror cabinet over a basin without a collision. On the [[2D plan|The-2D-plan]] the cooker hood, wall cupboard, boiler and mirror cabinet are drawn as a **dashed outline** over whatever stands below them. A click on the plan selects the piece standing on the floor first; **click the selected worktop again** to select the unit above it, and again to go back. A selected wall cupboard drags as usual.

#### The parasol's shade

The parasol stands on a small weighted base, and only the base and pole count for collisions: a sun lounger, a bench, a picnic table or the fire pit can stand under the canopy, as long as it's lower than the canopy's edge. Walkers and you in EXPLORE walk under it too.

### How items look

- Furniture is made of real materials: oiled and lacquered wood with a fine grain, fabric with a weave, leather, brushed metal, ceramic and glass.
- Edges are softly rounded, so they catch a thin highlight, and kitchen units show their doors and handles.
- Every item, the stairs and the walls leave a soft contact shadow on the floor, so furniture rests on it instead of floating. While you drag an item its contact shadow lifts away, and it comes back when you drop it.

## Placing an item

There are three ways to put an item down, in 3D or on the [[2D plan|The-2D-plan]].

### The placement preview

**Click** (or tap) a catalogue tile to pick the item up. A see-through copy of it appears in the middle of the view and follows the mouse, or your finger on a touch screen; on the 2D plan it's a dashed outline of its footprint.

![Picking up an armchair: cyan on free floor, red over the sofa](images/placement-preview.png)

- It's tinted **cyan** where it fits and **red** where it would collide with something (see Collisions below). You can still place it on red; it then shows as colliding, like any other item.
- Doors, windows and wall cameras snap to the nearest wall as you move, and turn to face along it.
- **Click** or **tap** the view to place it. The new item is selected.
- **Shift+click** places it and keeps another copy in hand, so you can lay out a row of chairs without going back to the catalogue.
- **R** turns it by 90° before you place it (**Shift+R** turns it the other way). **Enter** places it where it is.
- **Esc**, or **Cancel** on the hint chip at the top, puts it back without placing anything.

A hint chip under the header stats says what to do: "Sofa: click to place · Shift+click for another · R rotate · Esc cancel", or "Tap to place the Sofa" on a touch screen. Right and middle drags still orbit and pan the camera while you hold an item; on a touch screen a second finger cancels the tap, so a pinch places nothing. Releasing over a panel keeps the item in hand. Switching between 3D and the plan, or to another floor, keeps it in hand; switching mode, or turning on the wall tool, the distance tool or zone drawing, puts it back.

Nothing is added until you place it, so the placement is a single undo step and a cancel leaves no trace.

### Laying a run of fence, hedge or stepping stones

With a **Fence Section**, a **Hedge Section** or a **Stepping Stone** in hand, a click still places one, but a **drag** lays a whole run from where you press to where you let go, in 3D or on the plan. The hint chip says "Fence Section: click to place · drag to lay a run · Shift for another · Esc cancel" ("Tap to place · drag for a run" on a touch screen).

- Fence and hedge sections stand end to end, each 2 m long, with the last one cut to fit; a stub under 0.3 m isn't laid, and the section before it stretches over it instead. Stepping stones go down one every 0.9 m.
- The run turns in 15° steps at lengths on a 0.1 m grid, like the wall tool. Start or end it within 0.3 m of the free end of a section of the same kind and it joins on, turning the corner cleanly, so a fence can go round the garden in a few drags.
- While you drag, the preview shows every section, and on the plan a label at the tip gives the length and the count, for example "9 m · 5 × Fence Section".
- The run stays on your lot: up to 6 m past the house, not past a party wall, and never onto the pavement or the road. Drawn across the house, it goes round it: the sections that would stand in the house or the porch are left out, and the gap shows in the preview.
- If a section would stand in something already there, such as a tree or a bench, the preview turns red, the label adds "Oak Tree in the way", and letting go lays nothing: "The run would stand in the Oak Tree. Draw it clear of it."
- The run is bought as one: the hard budget refuses all of it if you can't afford it, and over the ordinary budget you're asked once ("These 5 pieces cost $600 and put you over the $25,000 budget. Lay them anyway?"). One Undo takes it all back.
- The new run is selected whole, so **Demolish** or **Delete** removes it in one go, or **Group** keeps it together. Hold **Shift** as you let go to keep another section in hand instead.

#### Fence the lot

With a **Fence Section** or a **Hedge Section** in hand on the ground floor, the hint chip also has a **Fence the lot** (or **Hedge the lot**) button. It lays a run round the whole lot in one go: along all four edges, just inside them, the corners meeting cleanly, and with a 1.2 m gap for a gate where the front path meets the street side. With **Pavement** frontage there's no front garden, so there's no gate either. The run stays on the lot as a dragged run does, so it stops at a party wall, and sections that would stand in the house or the porch are left out. Something already standing in the way, such as a tree on the edge of the lot, refuses the whole run and names it. The run is bought and undone as one, like a dragged run, and the section in hand is put down afterwards. Stepping stones don't run round the lot. On a phone the chip shortens its hint to "Drag for a run" to make room for the button.

On the plan, runs along the edge of the lot are drawn whole, as lines of sections, without a size label on each, and the plan and the blueprint fit them in instead of marking them as far-off items.

Each section is an ordinary item afterwards: move, turn, lock or remove it like any other. Runs are garden items, so they're for the ground floor only.

![Drawing a fence run on the 2D plan along the bottom of the garden, joined onto the fence down the side, with its label: 9 m, 5 Fence Sections](images/fence-run.png)

### Drag and drop

**Drag** a tile onto the lot. The item lands where you let go.

### From the keyboard

Tab to a tile and press **Enter**. The item appears in the middle of the room; move it with the arrow keys, turn it with **R**, then **Enter** to confirm or **Esc** to cancel. A hint chip shows the keys while you place.

Doors, windows and wall cameras snap to the nearest wall whichever way you place them. Garden items can only go on the ground floor; on an upper floor their tiles say why they're unavailable, and clicking one or pressing Enter on it shows the reason in a notice.

### The budget

Each house has its own funds, $25,000 unless you set them yourself. The header shows the running cost against them. Normally the budget only advises: a purchase that would take you over it asks before going ahead, and you can say yes. Switch on the **hard budget** to play it as a game instead: you can't buy what you can't afford, and Demolish sells things back at 80 %. See [[Budget|Budget]].

## Selecting

- **Click** an item to select it. **Ctrl/⌘+click** adds or removes items from the selection.
- From the keyboard, focus the 3D view or the plan and press **Tab** or **Shift+Tab** to step through the floor's items; **Enter** moves into the item editor. See [[Keyboard shortcuts|Keyboard-shortcuts]].
- **Esc** clears the selection. **F** frames the selected item.
- With more than one item selected, a chip at the top of the view offers **Copy**, **Group**, **Ungroup** and **Save as set**, and the side panel shows an **Align** card.

## The item editor

Selecting an item opens a small editor beside it (a bottom sheet on a phone):

- **Rotate** (90°; a wall camera on a flush mount turns 180°), **Mirror**, **Lock / Unlock**, **Copy** (duplicates it) and **Centre** (moves it to the middle of the room; not for wall-mounted items).
- **W / D / H** size sliders.
- Item-specific controls: sofa shape (**Std**, **L** or **U**); for stairs a **Straight / Winder** switch and the **Lead-in** (steps before the turn); for doors the **Type** (Single, Double, Sliding or Arch) and which way it **Opens** (Inward or Outward); for windows the **Type** (Panes, Tall or Fixed) and the **Sill** height; and for security cameras the mount (flush or **Stand-off bracket**), **Range** and **FOV**.
- **Colour**: a swatch row plus a custom colour. Colours you use are remembered in a recent strip.
- **Demolish** removes the item. Under the hard budget it refunds 80 % of the price; see [[Budget|Budget]].

![The item editor beside a selected sofa](images/item-popover.png)

**Style → size panel** ("Edit: *item name*", shown while an item is selected) has the same controls and a few more: **Width**, **Depth** and **Height** sliders (0.1–5 m, height up to 3 m, or as far as the item's own size if that's larger, so a 4.5 m Pine Tree isn't cut down by the first nudge), precise **X (m)** / **Z (m)** position fields (the centre of the house is 0, 0), **Rotation (°)** from 0 to 359 (the field keeps what you type: −90 shows as 270 and 400 as 40 when you leave it or press Enter), **Mirror** / **Unmirror**, **Lock** / **Unlock**, **🎯 Centre in room**, the colour swatches, **🎲 Randomise colour**, **Sofa Shape** for sofas, **Sill height** for windows, the **Straight / Winder** switch and **Up-flight lead-in (steps)** for stairs, **Signal Range** for Wi-Fi access points and **Coverage Range** for the older CCTV camera. A red note says "Item overlaps or is out of bounds!" while it collides, and **📋 Duplicate Item** at the bottom copies it. Security cameras' model, field of view and range are in the item editor; see [[Wi-Fi and security planning|Wi-Fi-and-security-planning]].

## Locking

Every item **locks itself** when you place it and again after every drag, so finished furniture can't be nudged by accident. A locked item can't be moved, turned, resized or mirrored, and a locked sofa can't change shape: the controls are greyed out with an "unlock to…" hint. The W, D and H values and the stairs shape stay at full strength; only the sliders dim.

A locked item says so, and says what to do. The item editor shows "Locked in place. Press U or Unlock to move or turn it." ("Tap Unlock" on a touch screen), so you can see why Rotate and Centre are off. An arrow key, **R** or a drag on the 2D plan that meets a locked item leaves it alone and shows a notice such as "Sofa is locked. Press U or Unlock to move or turn it." A selection gets one notice: "These 3 items are locked."

- To move something, select it, press **U** or **Unlock**, then drag it or use the arrow keys.
- **Manage → Layout actions → Lock all / Unlock all** works on the whole floor.
- **U** locks or unlocks the selected item, or the whole selection.
- A lock pins the position, not the item: **Delete**, **Demolish** and **Clear floor** still remove locked items.
- Copies, duplicates and pastes start unlocked.

## Moving and turning

- **Drag** an unlocked item. With several items selected, dragging any one of them moves them all by the same amount; locked members stay put.
- **Arrow keys** nudge by 0.1 m, or 1 m with **Shift**.
- **R** rotates by 90°, **Shift+R** by 15°. With several items selected, each one turns; doors and windows in the selection stay on their walls. A door or window selected on its own turns round on its wall with **R** (half a turn, to open the other way); **Shift+R** leaves it where it is and says why. See [[Building the house|Building-the-house]].
- On a touch screen, **twist two fingers** on an unlocked item in 3D to turn it in 15° steps; one Undo takes the whole twist back. A pinch or a slide still moves the camera. See [[Phones and tablets|Phones-and-tablets]].
- Releasing a drag over a panel, or off the canvas, cancels it and puts the item back. So does switching to another window or app in the middle of a drag, so the item is never left stuck to the pointer.
- Each drag, nudge or turn is one undo step.

### Snapping

- **Snap to grid** (**G**, or the grid button in the mode panel): dragged items land on a 0.5 m grid.
- **Snap to walls** and **Snap to items** are in the View options menu (the eye button). They pull dragged items flush against walls or line them up with their neighbours. Garden items are never pulled into the house.
- **Snap to walls** works on partitions too: an item dragged near an interior wall that runs straight across the house, north–south or east–west, is pulled flush against the face on its side, when that's closer than the outside wall. It doesn't pull an item standing in a partition's doorway against the wall beside it, and angled partitions don't snap. On a touch screen that can vibrate, meeting a partition gives the same small tick as meeting an outside wall.

## Collisions

Items that overlap each other, poke through a wall or interior wall, sit over a stairwell or stand in the porch turn red and see-through. The Placed Items list (Buy tab) marks them with a red row and ⚠, and the stats count them.

The item editor says why in a red box at the top, and the Style tab says it too: "It overlaps the Sofa.", "Part of it is outside the room.", "It stands in the porch, which is outside the house.", "It stands over the stairwell hole." or "It stands inside an interior wall." A garden item in the house gets "Outdoor items go outside the house."

![The item editor on a red armchair, saying it overlaps the sofa](images/item-collision-reason.png)

A door with something standing where it swings open isn't a collision: the plan washes the swing amber and the item editor says what's in the way. See [[Building the house|Building-the-house]].

The check is sensible about what can share space: a rug goes under furniture, a lounger goes under a parasol, a wall cupboard hangs over a counter, a lamp or a vase can sit on a table or a side table, chairs tuck under a table, and pictures, mirrors and shelves can hang over a sofa. Doors, windows and cameras only collide with each other. A chair, armchair or bench counts as colliding when it stands inside a dresser, nightstand, coffee table or counter; seats still tuck under desks and tables when the seat clears the tabletop. Garden items collide as soon as any part of them is inside the house.

Wall decor never ends up over a door or window by itself. Moving or shortening a wall that would leave a picture, mirror, shelf or clock over a door or window is refused, with a notice naming both ("Painting would end up over Door: move one first."), and cutting a corner off the house moves such decor along its wall to the nearest clear spot. Curtains are meant to hang over a window and are left alone.

On a low storey, such as a 1.2 m loft, paintings, mirrors, clocks, wall shelves and curtains hang lower, and get shorter if they must, rather than poking through the ceiling. Collisions test them where they're drawn.

## Copy, paste and duplicate

- **Ctrl+C** copies the selection and **Ctrl+V** pastes it beside the original, keeping the arrangement. Switch floors before pasting to move a furnished corner upstairs.
- **Ctrl+D** (or **Copy** in the editor) duplicates the selected item.
- Pastes arrive unlocked and selected, and each paste is one undo step. Garden items can't be pasted on an upper floor.

## Groups

Select several items and press **Group** on the selection chip. From then on, clicking any member selects the whole group, in 3D and in 2D; **Alt+click** picks a single member. Moving, rotating, aligning, copying and deleting all act on the group. **Ungroup** frees it.

## Align and distribute

With two or more items selected, the **Align** card at the top of the side panel lines them up by their left, centre or right edges, or their top, middle or bottom edges. With three or more, **Distribute X / Z** spaces their centres evenly.

## Furniture sets

**Buy → Furniture Sets** places a ready-made group: Dining Set, Bedroom Set, Office Set, Kitchen Line and Lounge Set. The set goes to the free spot nearest the middle of the room, clear of the furniture already there, the walls, the stairwells and the porch. If there's no room for it anywhere, nothing is placed and a notice says "No free spot for the Dining Set — make some room first." On an upper floor a set leaves its garden pieces out, and a set made only of garden pieces says they go on the ground floor. Sets are squeezed to fit a small room; one that can't fit at all is greyed out with a "Room too small" hint. To make your own, select an arrangement and press **Save as set** on the selection chip; it appears under **Your sets**. Details on [[Templates, themes and sets|Templates-themes-and-sets]].

## Surprise me and arranging

- **Surprise me** (mode panel, or Manage → Layout actions) refurnishes the floor with a room-appropriate set you can afford plus some decor, or decor only if no set fits the money left. If it would still go over the budget it asks first; under the hard budget it refuses. Doors, windows, cameras, stairs and garden items stay where they are, and the new furniture is fitted around them. Under the hard budget, the furniture it replaces is sold back at 80 %. See [[Templates, themes and sets|Templates-themes-and-sets]].
- **Manage → Layout actions → Arrange** sorts the floor three ways: **🎯 Pack** (packs items into rows), **🏷 By cat** (groups items by category) and **📏 By size** (largest footprint first).
  - **What stays put:** doors, windows, cameras, garden items and locked items, along with paintings, mirrors, clocks, shelves and curtains, which keep their wall, and stairs, which stay where their stairwell is. Items that can't be packed keep their place.
  - **What it works around:** the porch, the stairwell hole on the floor above the stairs, and interior walls.
  - **Zones:** on a floor with zones, each room's furniture stays in its zone, and what stands outside every zone is packed into the space left over. See [[Rooms and zones|Rooms-and-zones]].
- **🗑 Clear floor** removes every item on the floor, after asking. Under the hard budget it sells them back at 80 %, and the question says so. See [[Budget|Budget]].

## Removing items

Removing is quick to take back. **Demolish**, the remove button in the Placed Items list, **Delete** and **Clear floor** all show a notice saying what went, with an **Undo** button: "Removed Sofa", or how many items went.

![The notice after a removal: Removed Sofa, with an Undo button](images/removal-undo.png)

**Undo** on the notice takes back just that removal. The notice stays while the pointer or the keyboard focus is on it. If you've changed the house since, its button no longer applies and tells you to use the toolbar's Undo (Ctrl+Z) instead, so it can never undo a later edit.

## The Placed Items list

**Buy → Placed Items** lists everything on the active floor with a filter box. Each row can rotate or remove its item, and colliding items are flagged. Click a row to select its item, or reach it with **Tab** and press **Enter** or **Space**.

## Special items

### People, pets and walkers

**FURNISH → People** has an **Adult** and a **Pet**, both free. They're there to give a sense of scale.

- The Adult is an animated mannequin that stands in a relaxed idle pose, dressed in a top, trousers or shorts and shoes, with a skin tone and a hair style (short, buzzed, long, a bun, or bald). Its colour is the colour of the top; the rest of the outfit follows from the item itself, so a person keeps their look when you reload or move them. Resizing it scales the whole figure evenly.
- The mannequin model (about 730 KB) is only downloaded once the house has a person in it or the walkers are on. Until it arrives, or if it can't be downloaded, a simple jointed figure stands in.

- Since 2.1.0 placed people and pets stand on a small soft shadow at their feet, so they read as standing on the floor rather than hovering.

![Five placed people, each dressed differently, in a furnished living room](images/people-dressed.png)

- **Show walkers** (the person button in the mode panel) adds three people to each storey you can see, each dressed differently, who wander around it. They find their way: each picks a spot, often beside a piece of furniture, and walks there around the furniture, partitions and stairs, going from room to room through the doorways in interior walls. When they arrive they turn to face what they came to see, and idle or chat for a moment; now and then they dance, reach for something or pick something up instead. They walk on afterwards.
- **Walkers sit down.** Now and then a walker heads for a free chair, dining chair, armchair, sofa or bench, or the end of a bed, turns round, sits for a few seconds (idle or chatting), then gets up and walks on. They sit at the same height as you do in the walkthrough, and a resized seat raises you both. Each place takes one walker; a sofa or bench has places for more than one, side by side. A bed takes one walker, or two if it's a double (1.35 m wide or more, like the catalogue's Double Bed). Since 2.0.0 they also use the office and rocking chairs, the recliner, loveseat, chaise longue, ottoman, bean bag and dining bench, the single bed and day bed, and in the garden the sun lounger and the hammock (one walker each). The corner sofa and the high chair aren't used, and the **bunk bed** and the **cot** are furniture only: walkers sit up to sleep, so the bunk bed has no headroom for them, and the cot is a baby's. Moving or removing the seat stands the sitter up.
- **Chairs pushed in at a desk or table** are reached from the side, or else from behind, when their front is blocked, as long as the way in crosses nothing but the chair. A chair tucked right under a table is left alone.
- **Walkers stand on the ground.** Since 2.1.0 each walker has a soft shadow under its feet, and out in the sun a soft streak on the ground away from the sun, longer as the sun gets lower. They no longer cast the sun's shadow themselves, so a houseful of walkers costs the shadow map nothing.
- **Walkers give way to each other.** A walker with someone just ahead stops, waits a moment, then carries on or heads somewhere else. In EXPLORE they treat you the same way; see [[Walkthrough|Walkthrough]].
- **Walkers have needs.** Each walker gets hungry, tired, bored and in need of a wash as time passes. Once a need runs below half, the walker goes to something that meets it:

  | Need | Goes to | What it does there |
  | --- | --- | --- |
  | Hungry | the **refrigerator**, the **American fridge freezer**, the **stove** or the **oven tower** | reaches in, then often takes it to the dining table to eat (see below) |
  | Tired | the **sofa**, **loveseat**, **recliner** or **chaise longue**, the end of a **bed**, **single bed** or **day bed**, or in the garden the **garden bench**, a **sun lounger** or the **hammock** | sits a while longer |
  | Bored | the **TV** or the **computer**, the **bookshelf**, the **upright piano** or the **toy box**; in the garden the **barbecue**, the **pool**, the **picnic table**, the **trampoline** or the **swing set** | sits in a seat facing the screen (for the computer, the desk chair within about 1.3 m), or stands in front of it if no seat faces it; takes a book from the shelf; stands at the barbecue or the pool's edge, or sits on one of the picnic table's benches |
  | A wash | the **toilet**, the **shower** or **corner shower**, the **bathtub** or **freestanding bath**, or the **bathroom sink** or **double vanity** | uses the toilet, or washes at the others |

  The more pressing the need and the nearer the thing, the likelier the walker picks it, and it won't head for a spot another walker, or you, already holds. A use that runs its course meets the need, and a walker whose needs are all met just wanders as before. Needs aren't saved: they're there to make the house look lived in, and a floor without a fridge, sofa or TV simply sees more wandering. **Manage → Statistics** says which floors lack somewhere to eat, rest or wash, or something to do; see [Household](Achievements-and-statistics#household).
- **Walkers eat at the table.** A walker who has fetched something from the fridge or the stove takes it to a free chair or a place on a dining bench at a table it can reach (a dining, farmhouse, round or bistro table, or the plain table), sits down and eats there: always at mealtimes, now and then between them. A chair pushed right in under the table, which walkers otherwise leave alone, is pulled out for a meal. With no free chair at a table, reaching into the fridge or the stove is the meal, as before.
- **Walkers go into the garden.** On the ground floor they step out through any outside door, a sliding door included, and come back in the same way. Out there they rest on the garden bench, a sun lounger or the hammock, play in front of the trampoline or the swing set, stand at the barbecue or at the edge of the pool, sit at the picnic table, and wander along the paths and the garden surfaces (see [[Site and neighbours|Site-and-neighbours]]). They walk round fences, hedges, the pool and the neighbours' houses, and keep to the lot. The garden is open from 06:00 to 19:30 in dry weather: at dusk, and as soon as it rains or snows, nobody heads out and anyone outside comes in at their next stop. A walker shut out by a fence you've just put across the way in is brought indoors.
- **A walker who can't meet a need says so.** When a walker's most pressing need runs low and nothing on its storey (or in its garden) can meet it, a thought bubble appears over its head with a mark for that need: food, a bed, something to do or a wash. It goes once the need is met, or once you add something that meets it. Photo mode hides the bubbles.
- **Tap a walker to see how it's doing.** A click or a tap on a walker opens its card beside it: its first name (each walker in the house has its own), what it's doing ("Eating", "Off for a rest", "Having fun", "Asleep", "Pottering about" and so on), and a bar for each need, **Food**, **Energy**, **Fun** and **Hygiene**, fuller when the need is met. A walker with a thought bubble also gets a line in red saying what it can't find, for example "Hungry, and can't find food". The card follows the walker live; **✕**, **Esc**, the back gesture or a tap on empty floor closes it, and so does the walker leaving the view. It isn't shown on a walk or in photo mode.

![The walker card: Ash, pottering about in the garden, with bars for Food, Energy, Fun and Hygiene](images/walker-card.png)

![A walker at the refrigerator in the kitchen](images/walkers-needs.png)

![A walker sitting at the desk using the computer, while another comes through the bedroom door, which has swung open for him](images/walker-desk.png)

- **Walkers keep the clock.** They follow the time of day you set (see [[Lighting, weather and time of day|Lighting-weather-and-time]]). From 23:00 to 07:00 rest presses even for a rested walker, so they head for a bed or the sofa, and one who gets there sleeps for a minute to a minute and a half of real time, then gets up and wanders a while, so a stopped clock doesn't pin everyone in bed. They are all up at 07:00. Around breakfast, lunch and dinner (08:00, 13:00 and 19:00, from 45 minutes before to 45 minutes after) hunger presses sooner, so the walkers drift to the kitchen. In EXPLORE, walking up to a sleeper's bed or sofa wakes them: it's yours.
- **Doors open for walkers.** A door swings open as a walker comes up to it and shuts behind them, as it does for you in EXPLORE, in the orbit view as well as on a walk. With the system's "reduce motion" setting on, the walkers stand still, so only you open doors. On the 2D plan and in the exports every door is drawn shut.

- **Walkers belong to their storey.** In a house with more than one floor, each storey keeps its own walkers. Switching floors, climbing the stairs in EXPLORE or changing a storey's height doesn't make them vanish and reappear: a storey that isn't shown keeps its walkers where they were, hidden, and they carry on when it shows again. The garden is the one exception: while you work on an upper storey, the ground floor's walkers who are out in the garden stay in view and keep going about their day, since the outside is drawn whatever storey is; those indoors wait, and one who comes in from the garden waits just inside the door. Only deleting the storey, filling it so there's no free floor, or turning the walkers off removes them.
- Walkers aren't items: they aren't saved, can't be selected or moved (a tap opens their card) and cost nothing. They do trip security cameras' cones. Walkers are a 3D feature; the button is disabled on the 2D plan.

![Three walkers finding their way round a furnished ground floor](images/walkers.png)

![Two walkers sitting in the armchairs while a third walks past](images/walkers-sitting.png)

![Walkers in the garden at 11:00: two sitting at the picnic table on the paving, a third on the deck by the back door](images/walkers-garden.png)

### Lamps, Wi-Fi and cameras

- **Lamps** (Lamp, Floor Lamp, Arc Floor Lamp, Pendant Light, Chandelier, Wall Light, Lamppost) light up at night, and so do the fires in the fireplace and the wood-burning stove. See [[Lighting, weather and time of day|Lighting-weather-and-time]].
- **Wi-Fi access points** show their signal range as rings, and **security cameras** (FURNISH → Security) show a vision cone that turns red when furniture or a person is inside it, a walker or you in EXPLORE. See [[Wi-Fi and security planning|Wi-Fi-and-security-planning]].

## Statistics and achievements

**Manage → Statistics** sums up items, areas, coverage, cost against the budget, and cost by category, zone and floor. It also names the room each zone makes and gives it up to five stars. It also says what the walkers on each floor would go without. **Manage → Achievements** has 19 to unlock, four of them for good rooms, and a badge for each challenge brief you complete. Both are described on [[Achievements and statistics|Achievements-and-statistics]].
