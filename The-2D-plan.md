# The 2D plan

The 2D plan is a top-down drawing of the active floor that you can edit, just like the 3D view. Press **2** to switch between them. On a phone, the 2D/3D switch is in the **⋯** tray (see [[Phones and tablets|Phones-and-tablets]]).

![The 2D plan of the ground floor, with zones, stairs and the garden](images/plan-2d.png)

## What it shows

- The outside walls with their doors and windows, interior walls, and the recessed entrance if there is one.
- Every item on the floor, layered so nothing small hides: rugs at the bottom, then furniture, then tabletop pieces, then hung decor and wall items. Doors and windows are easy to pick even when furniture is close.
- Stairs as treads with an arrow showing the way up, and on the floor above, the stairwell as a dashed "open below" void.
- Room zones, tinted and labelled with their area.
- The floor-plan image on the ground floor, at the opacity and fit you chose.
- Wi-Fi rings and camera cones when the coverage overlay is on (**W**).
- Dimension labels for the room and each item, which **M** turns on and off.
- A cost heatmap, if you switch on **Cost heatmap** in the View options menu (the eye button). It tints the plan by how much money sits where, with a legend.

## Fitting the plan

The plan fits the whole lot you've furnished, not just the house: a tree a few metres out in the garden is on the plan and can be clicked. It sits in the space the panels leave free, so nothing is hidden under them.

The house never shrinks below half the size it would have on its own. If garden items are so far out that they would shrink it further, the furthest ones are left off the plan and drawn as **markers** on its edge instead: an icon, the distance and an arrow pointing to the item. Click a marker to select the item; **Centre** in its editor brings it back into the room, and the Placed Items list (Buy tab) lists it as usual.

The plan is measured once when you press and stays still while you drag, so dragging an item past the walls never rescales the plan under the pointer; it refits when you let go.

## Editing on the plan

- **Click** to select, **Ctrl/⌘+click** to add to the selection, **Alt+click** for one member of a group.
- **Drag** to move, with the same snapping, wall settling, locking and single undo step as in 3D. Locked items need unlocking first (see [[Furnishing|Furnishing]]).
- **Drop** a catalogue tile straight onto the plan.
- A drag released over a panel or off the plan is cancelled and the item goes back.
- There's no pinch zoom on the plan; a second finger cancels a drag in progress.

Controls that only make sense in 3D (the walls pill, the **All** floors toggles, the minimap, walkers, camera cones and the time of day) are disabled on the plan, with a "switch back to 3D view" tooltip.

## Room zones

Zones are named, coloured rectangles that say which part of a floor is the kitchen, the bedroom and so on. They tint the plan, the printed blueprint and the SVG export, and the Statistics panel gives each zone's item count, cost and area. An item belongs to a zone when its centre is inside it.

1. Open **Build → Zones** and press **Draw zone**. The plan opens (and the side panel steps aside) if it wasn't already showing.
2. Drag a rectangle on the plan.
3. Type a name in the field that appears at the top and press Enter.

While drawing, a chip at the top says you're in zone mode, with **Done** to finish (handy on a touch screen). **Esc**, Done, or leaving the 2D plan all end it. Each floor holds up to 32 zones.

The Zones panel lists the floor's zones: **Rename** one, use its colour box to recolour it, or delete it. A zone name is left off when it's wider than its zone.

## The minimap

The minimap button in the mode panel shows a small top-down map of the active floor in a corner of the 3D view. On a desktop it steps aside when the item editor opens. It's a 3D-view helper, so it's disabled on the plan.

## Printing and exporting the plan

The plan is also what the blueprint, SVG, DXF and print-to-scale exports draw. See [[Export and print|Export-and-print]].
