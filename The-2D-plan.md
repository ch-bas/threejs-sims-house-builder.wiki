# The 2D plan

The 2D plan is a top-down drawing of the active floor that you can edit, just like the 3D view. It draws the house's real outline, L-shaped or not. Press **2**, or the **2D** switch at the head of the walls pill (top right), to switch between them; the switch stays lit while the plan is showing. On a phone, the 2D/3D switch is in the **⋯** tray instead (see [[Phones and tablets|Phones-and-tablets]]).

![The 2D plan of the ground floor, with zones, stairs and the garden](images/plan-2d.png)

With **ft** chosen in View options, the plan and the header measure in feet and inches:

![The header and the 2D plan in feet and inches: the room is 19' 8" × 16' 5", and each item has its size in feet and inches](images/units-imperial.png)

## What it shows

- The outside and interior walls, the recessed entrance if there is one, and the cut corner of an L-shaped house, which shows as open ground.
- Doors and windows as proper plan symbols: a gap in the wall, then a door's leaf and swing arc or a window's double line. A mirrored door swings from the other jamb, and a door set to open **Outward** swings to the other side of its wall. A double door has two leaves and two arcs meeting in the middle; a sliding door shows its two panes overlapping in the wall; an archway has no leaf, only its head drawn as two dashed lines along the wall faces, the usual sign for something overhead. The minimap and the printed blueprint draw the same symbols, and the ink turns light on a dark floor so they stay readable.
- A door's swing washed **amber** when something stands where it opens, such as a chair or a sofa, with a note in the door's editor naming it. It's a warning, not a collision, and only the plan on screen shows it: the minimap, the blueprint, the exports and the thumbnails don't. See [[Building the house|Building-the-house]].
- Every item on the floor, layered so nothing small hides: rugs at the bottom, then furniture, then tabletop pieces, then hung decor and wall items. Doors and windows are easy to pick even when furniture is close, and a door's open leaf can be clicked as well as its gap.
- Stairs as treads with an arrow showing the way up, with a hatch over the treads that sit under the stairwell, and on the floor above, the stairwell as a dashed "open below" void, drawn exactly as the floor is cut: stopped at the outside walls, and one outline where two stairwells overlap. The guard rail round it is a solid line just inside the dashed outline, open where the stairs arrive and along walls. See [[Floors and stairs|Floors-and-stairs]].
- Room zones, tinted and labelled with their area, in the room's true shape. A room with a floor of its own shows that floor's colour; the plan shows no floor patterns.
- Under each zone's name, the room its furniture makes and its stars, for example "Kitchen · ★★★☆☆", on a white tag drawn over the furniture so it stays readable. It's left off a zone that isn't a room yet, or one too small for the tag. The stars are game information, so only the plan on screen shows them: the minimap, the blueprint, the exports and the saved-layout thumbnails don't. See [Room scores](Achievements-and-statistics#room-scores).
- The storey's floor-plan image, if it has one (each storey can have its own), at the opacity and fit you chose. Used as **a guide to trace walls over**, it shows on the plan only, under the walls, while the house is built as usual (see [[Tracing a floor plan|Tracing-a-floor-plan]]).
- Garden surfaces on the ground floor's lot: paving, gravel, timber deck and lawn, each in its own colour and outline, under the garden items (see [[Site and neighbours|Site-and-neighbours]]).
- Pinned dimensions: lines with ticks at both ends and their length, kept on the storey they were measured on (see [Measuring on the plan](#measuring-on-the-plan)).
- A fenced lot cleanly: fence, hedge and stepping-stone runs round the edge of the lot are drawn whole, as lines of sections, without a size label on every section, and the plan fits them in rather than showing them as edge markers.
- Wi-Fi coverage circles and camera wedges while coverage is on (**W**). See [[Wi-Fi and security planning|Wi-Fi-and-security-planning]].
- Dimension labels for the room and each item, which **M** turns on and off. Lengths and areas are in metres, or in feet and inches with **ft** chosen in View options (see [[Views and tools|Views-and-tools]]); a zone too small for its area in square feet leaves the label off.
- A cost heatmap, if you switch on **Cost heatmap** in the View options menu (the eye button). It tints the plan by how much money sits where, with a legend. See [[Views and tools|Views-and-tools]].
- The floor below as a faint guide, if you switch on **Floor below** in the same menu; see [Lining up an upper storey](#lining-up-an-upper-storey).

## Fitting the plan

The plan fits the whole lot you've furnished, not just the house: a tree a few metres out in the garden is on the plan and can be clicked. It sits in the space the panels leave free, so nothing is hidden under them.

The house never shrinks below half the size it would have on its own. If garden items are so far out that they would shrink it further, the furthest ones are left off the plan and drawn as **markers** on its edge instead: an icon, the distance (to the metre, or to the foot) and an arrow pointing to the item. Click a marker to select the item; **Centre** in its editor brings it back into the room, and the Placed Items list (Buy tab) lists it as usual.

The plan is measured once when you press and stays still while you drag, so dragging an item past the walls never rescales the plan under the pointer; it refits when you let go.

## Zooming and panning

The plan can be zoomed in, up to eight times its fitted size, to work on a small room or pick a small item on a phone.

| To | With a mouse | By touch |
| --- | --- | --- |
| Zoom in or out | Scroll the wheel; the point under the pointer stays put | Pinch |
| Pan | Drag empty floor once zoomed in | Two fingers, or drag empty floor with one once zoomed in |
| Fit the whole plan again | Scroll all the way back out | Double-tap empty floor |

A drag that starts on an item, a wall or a zone handle still edits it, so panning only happens from empty floor. A click or tap on empty floor clears the selection as before; a pan or a pinch keeps it. The zoom is only a view: it isn't saved, shared or undone, and the plan is fitted again each time you switch back to it. Opening the item sheet or turning the phone keeps the same spot in the middle. The minimap, the blueprint and the exports always show the whole plan.

![The 2D plan zoomed in on a phone](images/plan-zoom-phone.png)

## Editing on the plan

- **Click** to select, **Ctrl/⌘+click** to add to the selection, **Alt+click** for one member of a group. From the keyboard, **Tab** and **Shift+Tab** step through the floor's items with the plan focused; see [[Keyboard shortcuts|Keyboard-shortcuts]].
- **Drag** to move, with the same snapping, wall settling, locking and single undo step as in 3D. A door or window dragged to another wall turns to that wall before you let go.
- A drag that meets a locked item leaves it where it is and a notice says how to unlock it (see [[Furnishing|Furnishing]]).
- **Drop** a catalogue tile straight onto the plan.
- With a fence, hedge or stepping stone in hand, **drag** to lay a run; a label at the tip gives its length and how many sections it lays. See [[Furnishing|Furnishing]].
- A drag released over a panel or off the plan is cancelled and the item goes back.
- A second finger cancels a drag in progress (the item goes back) and starts a pinch.

## Measuring on the plan

The **Distance tool** (View options) works on the plan as well as in 3D. Click or tap two points; each snaps to the nearest corner, item centre, middle of an item's side, item edge or wall face, and a dot under the mouse shows where it would land. **Shift** places a point exactly where you click. Dragging pans and pinching zooms as usual, so only a tap places a point.

Once both points are down, **Pin** on the chip keeps the measurement as a dimension line on the storey, in the prints and exports too. Click a pinned line with the tool on to pick it, then **Unpin** to take it off. Both are one undo step. See [[Views and tools|Views-and-tools]] for the details.

![Measuring on the plan: a snapped 2.70 m measurement with Pin on the chip, beside two pinned dimensions](images/plan-measure-pins.png)

## Walls on the plan

Interior walls can be drawn, stamped, selected, moved and demolished on the plan as well as in 3D, by mouse or by touch. The drawing is the same as in 3D, and the full steps are on [[Rooms and zones|Rooms-and-zones]].

![The wall tool on the 2D plan: a dashed wall in progress with its length, and the hint at the top](images/plan-wall-tool.png)

- **Draw**: in DESIGN mode, press **Walls**, then click or tap to place points. While the tool is on, every click on the plan is a wall point, even on furniture. The wall in progress is dashed, with its length and angle beside it; the dot at its tip fills in when it catches a wall, a corner or a right angle. It turns in 15° steps at lengths on a 0.1 m grid (**Shift** draws free), and you can type an exact length: just type the digits, or press **Type length**. The length is in the unit you've chosen: `3.2` or `3.2 m` in metres, `12'6"` or `12.5 ft` in feet and inches.
- **Stamp**: press **Stamp Room** in the Room Stamp panel, then click to drop the room or drag to size it. The room shows as dashed walls, red where it can't land.
- **Stop**: **Esc** ends the chain, and **Esc** again or **Walls** again leaves the tool.
- **Select**: click or tap an interior wall where no item is in the way. It turns green with a round handle on each end, and the Paint panel opens for it, set to the side of the line you clicked. Outside walls are selected in 3D only.
- **Move**: drag the wall to slide it, or a handle to move that end. In DESIGN mode you can drag a wall straight away without selecting it first, with the mouse or one finger; it's selected when you let go. Joined walls, doors, windows and hung decor come along, and it's one undo step. The plan stays still while you drag. A move that would leave a picture, mirror, shelf or clock hanging over a door or window is refused, and a notice names both, for example "Painting would end up over Door: move one first."
- **Demolish**: press **Demolish wall** in the Paint panel, or **Delete**. **Esc** clears the selection.

Controls that only make sense in 3D (the walls pill's **Up**, **Cut** and **Down**, the **All** floors toggles, the minimap, walkers, camera cones and the time of day) are disabled on the plan, with a "switch back to 3D view" tooltip.

## Room zones

Zones are named, coloured areas that say which part of the floor is the kitchen, the bedroom and so on. Start with **Build → Zones → ✏️ Draw zone**; a chip at the top says you're drawing, with **Done** to finish, and **Esc** or leaving the plan also ends it. While the tool is on, rooms your walls close and nobody has named yet are outlined in dashes with "Name this room": click one to make it a zone that follows its walls. Elsewhere, drag to add a rectangle, then click it to get its handles and move or resize it. A zone that follows its walls has no handles. Zones tint the plan, the minimap, the blueprint and the SVG, are outlined in the DXF, and the Statistics panel reports each one's items, cost and area. Selecting a zone that makes a room adds a line to the chip with its type, its stars and what would earn more, such as "For more stars: a lamp for the night". See [[Rooms and zones|Rooms-and-zones]] for the full steps.

![Draw zone with the living room selected: the chip says what the room lacks, and each room's type and stars are written under its name](images/room-stars-plan.png)

With a zone selected, the chip has a second row for its room: **Select room** takes the closed room the zone names, with its furniture and walls, so you can move it, mirror it or copy it to paste on any storey. See [Moving, mirroring and copying a room](Rooms-and-zones#moving-mirroring-and-copying-a-room).

## Garden surfaces

**Build → Garden surfaces** draws paving, gravel, a timber deck or a lawn on the plan of the ground floor: pick a kind, then drag a rectangle outside the house. See [[Site and neighbours|Site-and-neighbours]].

## Lining up an upper storey

**Floor below** in the View options menu (the eye button) draws the interior walls and stair treads of the storey underneath as faint lines, so you can line up an upper floor with it. Switching it on opens the plan if it wasn't showing. It's off by default, shows nothing on the ground floor, and only appears on the plan on screen: it isn't in the prints or exports.

## The minimap

The minimap is a small copy of this plan in the corner of the 3D view, switched on from the mode panel. It's a 3D-view helper, so its button is disabled while the plan is showing. See [[Views and tools|Views-and-tools]].

## Printing and exporting the plan

The plan is also what the blueprint, SVG, DXF and print-to-scale exports draw. The blueprint, SVG and print use the unit you've chosen; the DXF is always in metres. See [[Export and print|Export-and-print]].
