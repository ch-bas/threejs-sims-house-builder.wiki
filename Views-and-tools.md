# Views and tools

This page collects the controls that change how you look at the house rather than the house itself: the camera, the walls pill, the View options menu (metres or feet and inches, photo mode and the photo album, distance tool, item labels, cost heatmap, outdoor scenery, snapping, render quality), the minimap, hover tooltips, sounds and the debug overlay.

None of these are saved with the house. They're reset every time you open the editor (coverage, camera cones and the scenery on; everything else off), and they never create an undo step. The exceptions are **Quality**, the length unit (**m | ft**) and the language, which this browser remembers.

## The mode panel buttons

The row of buttons under the three modes (bottom right) holds, from left to right:

| Button (tooltip) | What it does |
| --- | --- |
| **Undo** / **Redo** | Undo or redo the last change. Same as Ctrl+Z and Ctrl+Shift+Z / Ctrl+Y. The tooltips name the step, such as "Undo: move Sofa on Ground" or "Undo: remove floor “Attic”". |
| **Speed up time** | Runs the clock at an hour per second. See [[Lighting, weather and time of day|Lighting-weather-and-time]]. 3D only. |
| **Surprise me** | Refurnishes the floor. See [[Templates, themes and sets|Templates-themes-and-sets]]. |
| **Show minimap** / **Hide minimap** | The minimap, below. 3D only. |
| **Snap to grid** / **Snap off** | Dragged items land on a 0.5 m (1' 8") grid. Also **G**. |
| **Enable sounds** / **Add ambience: rain and footsteps in EXPLORE** / **Mute sounds and ambience** | Steps through Off, Sounds and Sounds + ambience. See [Sounds](#sounds) below. |
| **Show camera cones** / **Hide camera cones** | Security cameras' 3D vision cones. See [[Wi-Fi and security planning|Wi-Fi-and-security-planning]]. 3D only. |
| **Show walkers** / **Hide walkers** | People who go about their day on each storey you can see. See [[Furnishing|Furnishing]]. 3D only. |
| **View options** (the eye) | Opens the View options menu, below. |

A lit button means the feature is on. Buttons marked 3D only are disabled on the 2D plan, and their tooltip ends with "switch back to 3D view". On a phone, everything except Undo and Redo is in the **⋯** tray, together with a 2D / 3D switch (see [[Phones and tablets|Phones-and-tablets]]).

## The View options menu

Press the eye button to open it. It has two groups of switches, each showing whether it's on, and the **Quality** choice at the bottom. The **m | ft** switch and the **Photo mode** button sit at the right of the View heading, the **Language** row under the Snapping switches, with a button per language in two rows (**EN**, **DE**, **TR**, **FR**, **中文**, **JA**, **ID**, **ES**, **PT**; see [[Getting started|Getting-started]]), and the Help buttons, **Tips**, **New** and **Keys**, at the right of the Quality heading. Press **Esc** or click anywhere else to close the menu. On a short window the menu scrolls inside rather than running under the pills at the top.

**View**

- **Distance tool** — "Click two points, in 3D or on the plan"
- **Item labels** — "Names above items in 3D"
- **Cost heatmap** — "Tints the 2D plan by price"
- **Floor below** — "Faint guide upstairs in 2D": the storey underneath as faint lines. See [[The 2D plan|The-2D-plan]].
- **Outdoor scenery** — "Garden, trees and street"

**Snapping**

- **Snap to walls** — "Pull dragged items flush"
- **Snap to items** — "Line up with neighbours"

**Quality**

- **Auto**, **Low**, **Medium** or **High**: see [Render quality](#render-quality) below.

**Help**

- **Tips** brings the Getting started card back, with its tips and the steps you've already done, even after you've dismissed or finished it. See [[Getting started|Getting-started]].
- **New** opens the What's new card: what the latest version added. Its tooltip names the version of the app you're running.
- **Keys** opens the overlay of every keyboard shortcut, as **?** does. It isn't on a phone. See [[Keyboard shortcuts|Keyboard-shortcuts]].

The two cards share a place under the pills at the top right, so opening one puts the other away.

![View options open, with Tips, New and Keys at the right of the Quality row](images/view-options-help.png)

### Metres or feet and inches

The **m | ft** switch at the top of the menu picks how lengths are shown: **m** for metres ("2.5 m", "12.5 m²") or **ft** for feet and inches (`8' 2"`, "135 sq ft").

![The View options menu with ft chosen in the m | ft switch beside Photo mode](images/units-switch.png)

With **ft** on, everything that shows a length or an area follows it: the room size in the header, the dimension labels, item sizes and zone areas on the [[2D plan|The-2D-plan]], the wall tool's length, the size panel, the hover tooltips, the distance tool, Room Settings, the storey heights, the roof, site and zone panels, Statistics, the tips, and the hints such as `Arrows (⇧ = 3' 3")` in the Shortcuts card.

![The header and the 2D plan in feet and inches](images/units-imperial.png)

Length fields then take feet and inches. Any of these work:

| You type | It means |
| --- | --- |
| `12'6"`, `12' 6"` or `12'-6"` | 12 feet 6 inches |
| `12' 6 1/2"` | 12 feet 6½ inches |
| `6 1/2"` or `150"` | inches only |
| `12.5 ft` or `12 ft 6 in` | feet, as a decimal or with inches |
| `12.5` | a bare number is in feet |
| `3.5 m` or `350 cm` | metric still works |

Typed values apply when you press Enter or leave the field. In Room Settings and the size panel, something the field can't read is refused with a notice that gives examples, rather than snapping back without a word; twelve inches or more after the feet (`12'13"`) is refused rather than carried over. In a room size field, the up and down arrow keys step by 6 inches.

The house itself is always measured in metres, so switching back and forth changes nothing in it, and the grids and steps stay metric: walls snap to a 0.1 m grid (about 4"), Snap to grid uses 0.5 m (1' 8"), and **Shift** with the arrow keys nudges by 1 m (3' 3"). The choice belongs to this browser, not to the house: it isn't saved with the house, put in share links or undone.

The SVG, the print to scale and the blueprint follow the unit, with sizes, areas, the title, the scale bar and the schedule in feet and inches. The DXF always stays in metres, because CAD files are drawn in real units; its tooltip says so. See [[Export and print|Export-and-print]].

### Photo mode

Photo mode saves a clean picture of the 3D view, without any of the editor's panels.

1. Open **View options** and press **Photo mode** (beside the View heading). The menu closes and every panel, pill and chip disappears, leaving the house and a small shutter bar at the bottom: "Frame the shot", **Presets**, **Take photo**, **Save to album**, **Album** with the number of photos, and **Done**.
2. Frame the shot with the mouse or your fingers: drag to orbit, right-drag or two fingers to pan, the wheel or a pinch to zoom. The view is centred on the whole window while the panels are hidden, and dragging only moves the camera: nothing in the house can be picked or moved. The snap grid and the walkers' thought bubbles stay hidden however you move the camera, so the picture shows the house, not the editor.
3. Press **Take photo**. The browser downloads a PNG named after the house, such as `garden-cottage-photo.png`, at twice the screen's resolution (a 1440 × 900 window gives a 2880 × 1800 picture; the longer side is capped at 4096 pixels, 3072 on a phone). Take as many as you like.
4. Or press **Save to album** to keep the shot in the house's album instead; see below.
5. Press **Done** or **Esc** to bring the editor back, with the keyboard focus on View options.

![Photo mode: the HUD hidden, the house framed, and the shutter bar at the bottom](images/photo-mode.png)

#### Presets

**Presets** on the shutter bar opens six ready-made shots above it. Each sets the camera, the hour and the weather in one tap, and its button says which hour and weather it brings:

| Preset | Camera | Hour and weather |
| --- | --- | --- |
| **Morning** | Corner | 08:00, clear |
| **Midday** | Isometric | 12:30, clear |
| **Golden hour** | Front | 17:00, clear: low, warm light an hour before sunset |
| **Night** | Front | 21:30, clear, with the lamps lit |
| **Rainy day** | Corner | 14:00, rain |
| **Snowy day** | Isometric | 11:00, snow |

The camera glides to the preset's view, and you can frame from there as usual; once you move it, no preset shows as chosen. A preset stops the day–night cycle so its hour holds. The hour and the weather are only for the photo: they aren't edits, and **Done** puts back the hour, the weather and the cycle the scene had before ("A preset sets the camera, the hour and the weather. Done puts the hour and weather back."). During a walkthrough a preset sets only the hour and the weather, and the view stays yours. **Presets** again, or **Esc**, closes the list.

![Photo mode with the Presets list open above the shutter bar and Golden hour chosen: the house from the garden at 17:00, with the street behind](images/photo-presets.png)

#### The photo album

Each house has its own album of up to **30 photos**, kept in this browser.

![Photo mode at night with the album open above the shutter bar: three photos of the house, taken at 21:15 in clear weather, 18:30 in the rain and noon, each with Download and Delete](images/photo-album.png)

- **Save to album** takes the shot and keeps a copy: a JPEG of at most 2048 pixels on its longer side, with a small thumbnail, the time you took it and the scene's hour and weather. The hint on the bar says how it went: "Kept in the album", "Kept · oldest removed", "Not kept", "No room left to keep it" or "Couldn't keep it". The full-size PNG is what **Take photo** downloads; the album doesn't keep it.
- **Album** opens the album above the shutter bar, newest first. Each photo shows its thumbnail, how long ago it was taken ("3 min ago"), and the scene's hour and weather ("18:30 · Rain"). **Share** hands the photo to the device's share sheet, to send it in a message or save it to the photo library; it's there only where the browser can share an image, as on most phones and tablets. If sharing fails, the photo is downloaded instead, and the hint on the bar says "Photo shared" or "Couldn't share · downloaded". **Download** saves the album's JPEG, named after the house (`garden-cottage-photo.jpg`). **Delete** asks first, since a deleted photo can't be brought back. Press **Album** again, or **Esc**, to close it; a second **Esc** leaves photo mode.
- With 30 photos of the house already kept, saving another asks first ("The album keeps 30 photos of each house"), and **Keep and remove** makes room by removing the oldest. Cancel keeps the album as it was.
- Albums go by house: a house's copies (a library copy, a kept copy of a shared house) share its album. A new house, a template or a challenge starts an empty one.
- The album lives in the browser's IndexedDB, apart from the saved houses: it isn't in share links, JSON files, restore points or the backup file, and clearing the site's data deletes it. A browser that won't store it, such as some private windows, keeps the photos until the tab closes and says so. Several tabs share the album, and a save or delete in one shows in the others. See [[Data safety|Data-safety]].

While photo mode is on, the editor's keyboard shortcuts are switched off, so a stray key can't change the house; only **Tab**, **Enter** and **Space** on the shutter bar's buttons and **Esc** work. During a walkthrough the walking keys still work too, so you can take a photo from inside the house. Photo mode is 3D only: on the 2D plan its button is disabled ("Photo mode — switch back to 3D view"). For a picture with the panels in it, use **Manage → Camera → Screenshot PNG**; see [[Export and print|Export-and-print]].

### Distance tool

Measures the straight-line distance between two points on the floor, in 3D or on the 2D plan, and on the plan can pin the measurement so it stays.

1. Open **View options** and switch on **Distance tool** ("Click two points, in 3D or on the plan"). It stays in the view you're in, and wall or zone drawing stops, since they'd share its clicks; picking one of those afterwards puts the distance tool away. A chip at the top says "Click a floor point to measure from · Esc to stop" ("Tap a floor point to measure from" on a touch screen).
2. Click a point. A green marker appears and the chip says "Click a second point…".
3. Click a second point. A line joins the two and the chip shows the distance, for example "Distance: 3.42 m", or in feet and inches with **ft** chosen.
4. Click again to start a new measurement from that point.

**Points snap.** A point near something worth measuring from catches on it: a corner (the end of a wall, a corner of the house, a corner of an item), an item's centre or the middle of one of its sides, and failing those, the line of an item's side or a wall's face, inside or out. On the plan, a dot under the pointer shows where the point would land before you click. Hold **Shift** as you click to place the point exactly where the pointer is. In 3D the catch reaches 15 cm; on the plan it's a few pixels, a little more under a finger.

In 3D, clicks go to the floor, even over furniture, so you can measure across a room. On the plan, a drag pans and a pinch zooms as usual; only a tap or a click places a point. A right-click places no point: it pans the camera. **Esc** (or the switch) turns the tool off and clears the markers; changing floor clears them too.

![The distance tool on the 2D plan: a measurement from the sofa to the TV snapped to the middle of each, 2.70 m, with Pin on the chip, and two pinned dimensions along the house's north and east walls](images/plan-measure-pins.png)

#### Pinned dimensions

On the 2D plan, once both points are placed, the chip offers **Pin** ("Keep this measurement on the plan, in prints and exports"). Pinning keeps the measurement on that storey as a dimension line, with ticks at both ends and its length written along it, drawn a little to the side of the points so it clears the edges they snapped to.

- A pinned dimension shows on the 2D plan, the printed blueprint, the print to scale, the SVG and the DXF (on its DIMENSIONS layer, always in metres). It belongs to its storey and is saved with the house, in share links and in JSON files. The 3D view doesn't show pins.
- With the distance tool on, click a pinned line on the plan to pick it. The chip says "Pinned: 4.20 m" with **Unpin**, which takes it off with an Undo on the notice ("Dimension unpinned."). In EXPLORE a pin can be picked but not unpinned.
- Pinning and unpinning are ordinary edits: each is one undo step.
- A storey keeps up to 100 pins; the 101st is refused with "A floor keeps at most 100 pinned dimensions: unpin one first."
- A pin follows the walls it measures: resize the house or change the corner cut of an L and the ends that stood on an outside wall move with it, so "the house is 11 m wide" stays true.

### Item labels

Shows each item's name on a small tag above it, for every item on the active floor, in 3D. Handy to tell similar pieces apart from a distance. Labels move with their items. A tag floats just above its item, so a window's label isn't drawn across the glass and a pendant's isn't hidden under its shade.

### Cost heatmap

Tints the 2D plan by where the money is. Switching it on also switches to the 2D plan. The floor of the house is divided into a 20 × 20 grid and each cell is coloured by the value of the furniture over it, counting only the part of each item that covers the cell. A small legend in the plan's bottom-right corner shows the range, in dollars per m² or per sq ft; on smaller windows the mode panel can cover part of it.

The heatmap covers the inside of the house; garden items outside the walls aren't counted. Press **M** to hide the dimension labels if the plan gets busy.

![The cost heatmap over the ground floor, with dimension labels turned off](images/cost-heatmap.png)

### Outdoor scenery

Hides the lawn, paths, bushes, the trees around the lot and the road. Neighbours and the garden items you placed yourself stay. See [[Site and neighbours|Site-and-neighbours]].

### Snap to walls and Snap to items

Both act while you drag an item:

- **Snap to walls**: an item dragged within about 35 cm of an outside wall is pulled flush against it (garden items against its outer face). It doesn't turn the item.
- **Snap to items** lines its edges up with nearby items.

They work together with **Snap to grid** and take the item's rotation into account. Garden items are never pulled into the house. Doors, windows and cameras always snap to walls, with or without these switches.

### Render quality

The **Quality** row at the bottom of the menu trades looks for speed. Pick one of four; the arrow keys move along the row.

| Choice | What you get |
| --- | --- |
| **Auto** | The default. Each device keeps the picture it had before the choice existed: phones draw as on **Low**, other touch screens as on **Medium**, computers with a mouse as on **High**, all with the usual sun shadow. |
| **Low** | Fewer pixels (at most 1.5 per screen pixel), a coarser sun shadow and ground, a simpler sky without clouds, no kerb, and no ground or road fading out past the lot. The fastest. |
| **Medium** | Full sharpness on high-density screens, the usual sun shadow, and all the scenery. |
| **High** | As Medium, with a sharper sun shadow and textures that stay crisp at a low angle. Since 2.1.0, when the camera comes to rest the picture also settles into soft shading in corners and under furniture, which fades in over a moment and goes as soon as anything moves; photos and PNG screenshots get it too. It uses more graphics memory, and the sharper shadow is only redrawn when something that casts it, or the sun, moves. **Auto** never adds the settled shading, even on a computer with a mouse: choose **High** for it. |

The choice takes effect at once. It's remembered on this device, in this browser, and isn't saved with the house or put in share links.

On a phone some detail is left out whatever the choice: wall and floor patterns are drawn at a smaller size without their relief, and doors and windows sit flush in the outer walls instead of in reveals. See [[Phones and tablets|Phones-and-tablets]].

## Minimap

**Show minimap** in the mode panel adds a small top-down map of the active floor in the top-right corner of the 3D view, under the floor and walls pills. It shows the floor's walls, items, zones and garden items, the selected item, and the floor-plan image if there is one. While an item is selected, the minimap moves left so the item editor doesn't cover it. It's compact on phones.

![The minimap in the top-right corner of the 3D view](images/minimap.png)

The minimap only exists in 3D; on the 2D plan its button is disabled.

## Hover tooltips

Rest the mouse on an item in 3D and a tooltip shows its icon, name, price and footprint (width × depth). It disappears when you move off. There's no hover on touch screens.

![Item labels switched on, and the tooltip for the refrigerator](images/item-labels.png)

## Dimension labels on the plan

**M** shows or hides the measurements on the 2D plan: the room's width and depth, each item's size and each zone's area. They're on when the editor opens. They don't appear in 3D. See [[The 2D plan|The-2D-plan]].

## Camera

### Mouse and keyboard

- Left-drag to orbit, right-drag to pan, the wheel to zoom.
- **F** frames the selected item. It looks past partitions, and frames an item outside the house from outside.
- Tooltips on buttons that have a key name it, for example "Show the 2D plan (2)", with the Mac's key names on a Mac. The full list is on [[Keyboard shortcuts|Keyboard-shortcuts]].

### The camera pad

The **Camera** card at the bottom left (under the Build Tools or Furniture panel):

- **Tilt up** / **Tilt down** (the N and S arrows) tilt the view.
- **Orbit left** / **Orbit right** (W and E) turn around the house.
- The centre button (**Fit room**) frames the whole house.
- The slider zooms; it follows the wheel, and the **−** and **+** ends step it.

The pad drives the 3D camera, so it's disabled on the 2D plan. On a touch tablet, pinch replaces the zoom row.

The orbit view uses a 40° lens, close to architectural photography: verticals stay calm and the house keeps true proportions. The camera can tilt lower than it used to, nearly to the horizon, which shows more sky, and it stays above the ground on a sloped site. The [[walkthrough|Walkthrough]] keeps a wide view, because a long lens indoors feels like tunnel vision.

The camera glides to a stop after you let go. With the system's "reduce motion" setting on, it stops at once; see [[Accessibility|Accessibility]].

### Presets

**Manage → Camera** has:

- **📐 Isometric**, **⬇️ Top-down**, **⬅️ Front** and **↗️ Corner**: fixed viewpoints.
- **🔍 Fit to room**: frames the whole house, roof included, in the space the panels leave free.
- **📸 Screenshot PNG**: saves the current view. See [[Export and print|Export-and-print]].

The presets and Fit are 3D only; the screenshot also works on the 2D plan, but not during the walkthrough.

A preset, **Fit** (the pad's centre button or **Fit to room**) and **F** glide the camera to the new view in about a third of a second instead of cutting to it. In the 3D view, switching floors (the floor pill, **PgUp** and **PgDn**) glides the camera up or down to the new storey the same way; a click or a drag on the scene during the glide lands it at once rather than stopping it between storeys. The camera swings round the house on an arc, so a preset on the far side goes round the house rather than through it. With the system's "reduce motion" setting on, they cut straight to the view as before; see [[Accessibility|Accessibility]].

### Touch screens

On a touch screen, round **Orbit**, **Pan**, **In**, **Out** and **Fit** buttons appear down the left edge (in the top bar on short screens). **Orbit** or **Pan** decides what one finger does; two fingers always pinch to zoom and pan. See [[Phones and tablets|Phones-and-tablets]].

## Walls and floors in view

- **Walls pill** (top right): the **2D** switch at its head shows the [[2D plan|The-2D-plan]] and goes back to 3D (also **2**; on a phone it's in the ⋯ tray). **Up** shows every wall, **Cut** hides the walls between the camera and the room as you orbit, **Down** lowers them all. It changes the view only. See [[Building the house|Building-the-house]].
- **All** (in the floor pill): shows every storey at once; other floors are see-through, or solid with the walls Up. See [[Floors and stairs|Floors-and-stairs]].

## Tidying the screen

- The **Build Tools** header (**Furniture** in FURNISH) and the catalogue's header have a small arrow button ("Hide build tools" or "Hide furniture", and "Hide catalogue") that folds the panel down to its title. Press it again to unfold.
- **P** shows or hides the side panels.

## Sounds

The sound tile in the mode panel steps through three settings, and its tooltip says what the next press does:

| Setting | Tooltip | What plays |
| --- | --- | --- |
| Off | **Enable sounds** | Nothing. This is how the editor opens. |
| Sounds | **Add ambience: rain, footsteps, birds and doors in EXPLORE** | Short sound effects: a click when you place an item, one for removing, one for rotating, and a chime when you unlock an achievement. |
| Sounds + ambience | **Mute sounds and ambience** | The same, plus, while you walk in EXPLORE, rain on the roof, your footsteps, birds by day, crickets at night and the doors as they swing. See [[Walkthrough|Walkthrough]]. |

Muting turns both off, so the ambience never plays with the sounds off. Everything is made by the browser on the spot; nothing is downloaded.

Every action plays its sound once, however many items it touches: rotating, duplicating or deleting a whole selection is one cue, not one per item. When the editor declines something, a short low **refused** sound plays instead, so it isn't silent: turning a locked item, a purchase over the [[hard budget|Budget]], a furniture set with no free spot, or a new item on a floor that already holds as many items as it can.

## The `?debug` overlay

Add `?debug` to the address (`https://ch-bas.github.io/threejs-sims-house-builder/?debug`) to show the renderer's live counters in a corner: draw calls and triangles in the last frame, geometries, textures and shader programs in memory, and frames drawn. The frame count stands still while nothing moves, because the editor only redraws when something changes. It also stands still on the 2D plan, which doesn't draw the hidden 3D scene. It's meant for performance bug reports.
