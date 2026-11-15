# Views and tools

This page collects the controls that change how you look at the house rather than the house itself: the camera, the walls pill, the View options menu (metres or feet and inches, photo mode and the photo album, distance tool, item labels, cost heatmap, outdoor scenery, snapping, render quality), the minimap, hover tooltips, sounds and the debug overlay.

None of these are saved with the house. They're reset every time you open the editor (coverage, camera cones and the scenery on; everything else off), and they never create an undo step. The exceptions are **Quality** and the length unit (**m | ft**), which this browser remembers.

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

Press the eye button to open it. It has two groups of switches, each showing whether it's on, and the **Quality** choice at the bottom. The **m | ft** switch and the **Photo mode** button sit at the right of the View heading, and **Getting started** at the right of the Quality heading. Press **Esc** or click anywhere else to close the menu. On a short window the menu scrolls inside rather than running under the pills at the top.

**View**

- **Distance tool** — "Click two floor points in 3D"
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

- **Getting started** brings the Getting started card back, with its tips and the steps you've already done, even after you've dismissed or finished it. Its tooltip names the version of the app you're running. See [[Getting started|Getting-started]].

![View options open, with the Getting started button at the right of the Quality row](images/help-getting-started.png)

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

1. Open **View options** and press **Photo mode** (beside the View heading). The menu closes and every panel, pill and chip disappears, leaving the house and a small shutter bar at the bottom: "Frame the shot", **Take photo**, **Save to album**, **Album** with the number of photos, and **Done**.
2. Frame the shot with the mouse or your fingers: drag to orbit, right-drag or two fingers to pan, the wheel or a pinch to zoom. The view is centred on the whole window while the panels are hidden, and dragging only moves the camera: nothing in the house can be picked or moved.
3. Press **Take photo**. The browser downloads a PNG named after the house, such as `garden-cottage-photo.png`, at twice the screen's resolution (a 1440 × 900 window gives a 2880 × 1800 picture; the longer side is capped at 4096 pixels, 3072 on a phone). Take as many as you like.
4. Or press **Save to album** to keep the shot in the house's album instead; see below.
5. Press **Done** or **Esc** to bring the editor back, with the keyboard focus on View options.

![Photo mode: the HUD hidden, the house framed, and the shutter bar at the bottom](images/photo-mode.png)

#### The photo album

Each house has its own album of up to **30 photos**, kept in this browser.

![Photo mode at night with the album open above the shutter bar: three photos of the house, taken at 21:15 in clear weather, 18:30 in the rain and noon, each with Download and Delete](images/photo-album.png)

- **Save to album** takes the shot and keeps a copy: a JPEG of at most 2048 pixels on its longer side, with a small thumbnail, the time you took it and the scene's hour and weather. The hint on the bar says how it went: "Kept in the album", "Kept · oldest removed", "Not kept", "No room left to keep it" or "Couldn't keep it". The full-size PNG is what **Take photo** downloads; the album doesn't keep it.
- **Album** opens the album above the shutter bar, newest first. Each photo shows its thumbnail, how long ago it was taken ("3 min ago"), and the scene's hour and weather ("18:30 · Rain"). **Download** saves the album's JPEG, named after the house (`garden-cottage-photo.jpg`). **Delete** asks first, since a deleted photo can't be brought back. Press **Album** again, or **Esc**, to close it; a second **Esc** leaves photo mode.
- With 30 photos of the house already kept, saving another asks first ("The album keeps 30 photos of each house"), and **Keep and remove** makes room by removing the oldest. Cancel keeps the album as it was.
- Albums go by house: a house's copies (a library copy, a kept copy of a shared house) share its album. A new house, a template or a challenge starts an empty one.
- The album lives in the browser's IndexedDB, apart from the saved houses: it isn't in share links, JSON files, restore points or the backup file, and clearing the site's data deletes it. A browser that won't store it, such as some private windows, keeps the photos until the tab closes and says so. Several tabs share the album, and a save or delete in one shows in the others. See [[Data safety|Data-safety]].

While photo mode is on, the editor's keyboard shortcuts are switched off, so a stray key can't change the house; only **Tab**, **Enter** and **Space** on the shutter bar's buttons and **Esc** work. During a walkthrough the walking keys still work too, so you can take a photo from inside the house. Photo mode is 3D only: on the 2D plan its button is disabled ("Photo mode — switch back to 3D view"). For a picture with the panels in it, use **Manage → Camera → Screenshot PNG**; see [[Export and print|Export-and-print]].

### Distance tool

Measures the straight-line distance between two points on the floor.

1. Open **View options** and switch on **Distance tool**. If the 2D plan was showing, the editor switches to 3D, and wall or zone drawing stops, since the tool needs the 3D floor. A chip at the top says "Click a floor point to measure from · Esc to stop".
2. Click a point on the floor. A green marker appears and the chip says "Click a second point…".
3. Click a second point. A line joins the two and the chip shows the distance, for example "Distance: 3.42 m", or in feet and inches with **ft** chosen.
4. Click again to start a new measurement from that point.

Clicks go to the floor, even over furniture, so you can measure across a room. A right-click places no point: it pans the camera. **Esc** (or the switch) turns the tool off and clears the markers; changing floor clears them too. Top-down (Manage → Camera) makes it easy to measure precisely.

![The distance tool measuring diagonally across the ground floor from above](images/distance-tool.png)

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
| **High** | As Medium, with a sharper sun shadow and textures that stay crisp at a low angle. It uses more graphics memory, and the sharper shadow is only redrawn when something that casts it, or the sun, moves. |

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

A preset, **Fit** (the pad's centre button or **Fit to room**) and **F** glide the camera to the new view in about a third of a second instead of cutting to it. The camera swings round the house on an arc, so a preset on the far side goes round the house rather than through it. With the system's "reduce motion" setting on, they cut straight to the view as before; see [[Accessibility|Accessibility]].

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
| Sounds | **Add ambience: rain and footsteps in EXPLORE** | Short sound effects: a click when you place an item, one for removing, one for rotating, and a chime when you unlock an achievement. |
| Sounds + ambience | **Mute sounds and ambience** | The same, plus rain on the roof and your footsteps while you walk in EXPLORE. See [[Walkthrough|Walkthrough]]. |

Muting turns both off, so the ambience never plays with the sounds off. Everything is made by the browser on the spot; nothing is downloaded.

Every action plays its sound once, however many items it touches: rotating, duplicating or deleting a whole selection is one cue, not one per item. When the editor declines something, a short low **refused** sound plays instead, so it isn't silent: turning a locked item, a purchase over the [[hard budget|Budget]], a furniture set with no free spot, or a new item on a floor that already holds as many items as it can.

## The `?debug` overlay

Add `?debug` to the address (`https://ch-bas.github.io/threejs-sims-house-builder/?debug`) to show the renderer's live counters in a corner: draw calls and triangles in the last frame, geometries, textures and shader programs in memory, and frames drawn. The frame count stands still while nothing moves, because the editor only redraws when something changes. It also stands still on the 2D plan, which doesn't draw the hidden 3D scene. It's meant for performance bug reports.
