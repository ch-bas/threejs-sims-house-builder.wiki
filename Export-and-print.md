# Export and print

Every export is in **Manage → Export / share**, except the screenshot, which is in **Manage → Camera**. Files are named after the house, plus the floor where it matters: `maple-cottage-ground-floor.svg`, `maple-cottage-all-floors.dxf`. Names in any alphabet are kept (`дом-мечты.glb`); characters that aren't safe in a file name are dropped.

![The Export / share buttons with the print options open](images/export-and-library.png)

## Exports and languages

Since 2.0.0 the drawings you print or share follow the language the editor is in (see [[Getting started|Getting-started]]):

- **SVG**, **SVG · all floors**, the **Print** blueprint and **Print / PDF (to scale)** are written in that language: the title block, the labels, the room and item names the editor gave, the schedule's headings, numbers and dates. Names you typed yourself stay as you typed them. In English they're exactly as before.
- **DXF** files stay in English, so layer names, labels and the text in them are the same for every CAD program and every reader.
- The **CSV** inventory and schedule, the **JSON** file and the **GLB** and **USDZ** models are language-neutral too: their headings and part names are English, like the house itself (see [Languages and your saves](Saving-sharing-and-history#languages-and-your-saves)).
- File names come from the house and floor names as stored, so `maple-cottage-ground-floor.svg` is the same whichever language you export in.

## What each button does

| Button | Gives you | Covers |
| --- | --- | --- |
| **JSON** | The complete house as a `.json` file, floor-plan image included, even where the browser keeps the image apart from the house. Re-import it with **Import**. | The whole house |
| **Import** | Loads a `.json` file. Asks first if the house on screen has work in it; Undo brings it back. Files far too large to be a house are refused. | The whole house |
| **CSV** | An inventory: one row per item with floor, size, colour, price, position, rotation, mirrored, locked and zone. | Every floor |
| **Schedule** | A schedule CSV: items grouped per floor with quantities and totals. | Every floor |
| **Download USDZ** / **View in AR** | The whole building at table size (1:50) as a USDZ model; on an iPhone or iPad, the house in AR. See [below](#view-in-ar-and-the-usdz-file). | The whole building |
| **GLB** | A 3D model (glTF binary) of the whole building: every storey, the roof and dormers, every wall and item, the stairwell rails, room floors with their patterns, with parts named after the house, floor and item. Opens in any glTF viewer or Blender. | The whole building, whatever the view shows |
| **Print** | The raster blueprint, in a new window, ready to print or save as PDF. | The active floor |
| **SVG** | A scalable vector plan with dimensions, a chain of dimensions for the openings along each outside wall, a north arrow, a scale bar, zones, room floors, Wi-Fi and camera coverage, and an item schedule under the plan. | The active floor |
| **DXF** | A CAD drawing in metres (AutoCAD 2000 format), with the same opening dimensions and the room zones. | The active floor |
| **SVG · all floors** | Every floor stacked on one sheet, each with its schedule. Only for houses with more than one floor. | Every floor |
| **DXF · all floors** | Every floor side by side, on the same layers. Only for houses with more than one floor. | Every floor |
| **Print / PDF (to scale)** | A print-to-scale sheet with a title block signed "Drawn by: House Builder"; see below. | The active floor, or every floor |
| **Link** | A share link; see [[Saving, sharing and history|Saving-sharing-and-history]]. | The whole house, without the floor-plan image |

Both CSV files start with a byte-order mark, so Excel opens them with the right characters.

The **Print**, **SVG**, **DXF** and **Print / PDF (to scale)** code isn't part of the editor's first load: it downloads the first time you press one of those buttons, so the first export can take a moment longer. If it can't be downloaded, the print window closes and a notice says "Check your connection and try again." In a tab left open while a new version of the app was published, the first such click reloads the editor once to fetch the new version; your house is saved, so press the button again.

### What the GLB holds

The GLB has the building as the editor draws it on a computer: the storeys with their floor slabs, the walls with doors and windows set back in their reveals, the roof with its gable ends, verges and soffits, the dormers, and every item, with garden items at the height of a sloped site's ground. It leaves out the view's finer detail: the relief of the floor and wall patterns, the grain and weave of the furniture, the contact shadows and the night glow. The site, the sky and the scenery aren't in it, but the garden surfaces are, in plain colours. A wall hidden under Wall visibility is left out with its doors and windows, and a traced plan used as a guide isn't on the floor.

**Screenshot PNG** (Manage → Camera) saves what's on screen, 3D or the 2D plan, at the canvas's resolution. It's disabled during the walkthrough.

## View in AR and the USDZ file

The button under the DXF buttons depends on the device:

- **iPhone and iPad (Safari, or an app that uses Safari to show pages)**: **📱 View in AR**. The first tap prepares the model ("Preparing…"); the button then becomes **Open in AR**, and a second tap opens the house in AR Quick Look, Apple's viewer, standing on a table or the floor in front of you. Move round it, pinch to scale it up, or switch to Object view. If you change the house in the meantime, the button goes back to **View in AR**, so the model you see is never an old one.
- **Computers, and tablets other than the iPad**: **📦 Download USDZ** saves the same model as a `.usdz` file named after the house (`maple-cottage.usdz`). Open it in a viewer that reads USDZ, such as Blender or Reality Composer, or send it to an iPhone or iPad, where Files and Messages open it in AR.
- **Android phones** and other phones: neither button. AR Quick Look is only on iPhone and iPad, and a USDZ file is of little use on other phones.

![The Export / share buttons with Download USDZ under the DXF buttons](images/download-usdz.png)

The model is built from the same parts as the GLB (see above), shrunk to 1:50, so a 10 m house is 20 cm across: the size of a model on a table. Pinch it up in AR to see it at full size. Like the GLB, it leaves out the site, the sky and the scenery. The code that makes it loads on the first tap, so the first time takes a moment longer; offline, before that code has been fetched, it says "Couldn't load the AR model maker. Check your connection and try again."

## The DXF

The DXF is a complete AutoCAD 2000 file that opens in AutoCAD, LibreCAD, QCAD and other CAD software. Its layers are WALLS, INTERIOR, OPENINGS, FURNITURE, LABELS, STAIRWELL, COVERAGE, DIMENSIONS, ZONES, STAIR-CUT and GROUNDS, so you can switch parts off. Units are metres, even with feet and inches chosen in View options, because CAD files are drawn in real units; the DXF buttons' tooltips say so. The SVG, the print to scale and the blueprint follow the unit you've chosen: their dimensions, areas, title, scale bar and item schedule are in feet and inches with **ft** on (see [[Views and tools|Views-and-tools]]).

- **ZONES** has each room zone as a closed outline in its true shape, with its name and area.
- **DIMENSIONS** has the opening chains below and the dimensions you've pinned on the plan, each with its extension lines, ticks and length.
- **GROUNDS** has the garden surfaces on the ground floor, each a closed outline with its kind ("Paving", "Timber deck").
- **STAIR-CUT** has the hatch over the treads under a stairwell.
- **STAIRWELL** has the dashed void of each stairwell on the floor above and the guard rail round it.
- **OPENINGS** has the door and window symbols. An archway's head is drawn with a DASHED linetype, which the file then defines; a drawing without an archway is unchanged.

## Opening dimensions

The **SVG**, **DXF**, **SVG · all floors** and **DXF · all floors** downloads show where each door and window sits along the outside walls. Each wall with an opening gets one chain of dimensions, corner to corner: from the corner to the first opening, the opening's width, the gap to the next one, and so on, so the runs add up to the wall. A recessed porch counts as a break in the front wall, and on an L-shaped house the two walls of the cut corner get chains of their own. Where labels would touch, the next one moves out a row.

Interior walls carry no chain, and a door in the back wall of a porch isn't on the chain. The blueprint and **Print / PDF (to scale)** leave the chains out, because their sheets have a fixed margin.

Interior wall lengths on the SVG and DXF keep clear of door swings: a label moves to the other side of its wall, or along it, to the nearest clear spot. A door that opens outward through an outside wall swings out past the house, and the sheet grows to keep its arc on it.

## Pinned dimensions

Measurements you've pinned on the 2D plan with the distance tool (see [[Views and tools|Views-and-tools]]) go into the blueprint, the print to scale, the SVG and the DXF of their storey, in the unit you've chosen (the DXF in metres). A pin that reaches far out into the garden is left off a sheet the way far garden items are, furthest first, so it can't force a tiny scale.

## Print to scale

**Print / PDF (to scale)** folds open a set of options:

- **Paper**: A4, A3 or Letter.
- **Orientation**: Auto, Portrait or Landscape.
- **Scale**: Auto (the largest standard scale that fits) or a fixed 1:20, 1:25, 1:50, 1:75, 1:100, 1:125, 1:200, 1:250, 1:500 or 1:1000.
- **Include items outside the walls** (on by default). Turning it off leaves out the garden, so one far-off tree can't force a tiny scale. Doors, windows and wall cameras always stay.
- **Item schedule under each plan**: a table of the items, with sizes to the centimetre (or the inch, in feet and inches), which may run onto the next page without changing the plan's scale.
- **Every floor, one per page** (houses with more than one floor): each storey on its own page, all at one shared scale so they line up page to page.

Under the options, a line shows the result, for example "1:100 (A4 portrait)". If a fixed scale can't fit the paper, it says "Not to scale" and the sheet is shrunk to fit.

**Print** opens the sheet in a new window and the browser's print dialog; choose "Save as PDF" to get a file. If the browser blocks the window, the editor says so; allow pop-ups for the site and try again.

For the best results, print at 100% (no "fit to page") so the declared scale is true on paper.

## The blueprint

The plain **Print** button is quicker: a raster drawing of the active floor, sized to its content, with zones and coverage. Garden items are on it too; if some are so far out that the house would shrink below half its size, they're listed under "Off the plan" with their distance instead. It also prints an empty floor. The cost is shown with its currency.

The drawing is much sharper than it used to be: about 480 dpi on a computer, and about 320 dpi on a touch screen or a device with 4 GB of memory or less, to save memory. If the browser can't manage a drawing that large, it falls back to a lower resolution. If even that fails, the print window closes rather than staying blank, and a notice says "The blueprint couldn't be drawn. Close some tabs and try again."

## What the plans include

All the 2D outputs (the plan on screen, the minimap, the blueprint, the SVG and the DXF) are drawn from the same floor data: the real outline, L-shaped or not, outside and interior walls, doors (swinging from the right jamb when mirrored, and to the right side when set to open outward) and windows as the same plan symbols, with two leaves for a double door, the two panes of a sliding door and the dashed head of an archway, items, stairs with their treads and the stairwell void on the floor above (drawn exactly as the floor is cut: stopped at the outside walls, and one opening where two stairwells overlap) with its guard rail, the recessed entrance, zones, garden surfaces, and Wi-Fi and camera coverage (a camera without a set range shows its default 7 m, 70° cone). Zones keep their true shape, so a room that follows its walls prints as that room, and zone areas leave out the porch. Rooms with a floor of their own show its colour on the plan, the minimap, the blueprint and the SVG, without a pattern. The DXF has no floor finishes. Things that only exist in 3D, such as the roof, the slope of the site and the neighbours, aren't on the plans.

Names with stray control characters no longer stop an SVG from opening: the characters are left out.
