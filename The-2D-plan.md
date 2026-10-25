# The 2D plan

The 2D plan is a top-down drawing of the active floor that you can edit, just like the 3D view. Press **2**, or the **2D** switch at the head of the walls pill (top right), to switch between them; the switch stays lit while the plan is showing. On a phone, the 2D/3D switch is in the **⋯** tray instead (see [[Phones and tablets|Phones-and-tablets]]).

![The 2D plan of the ground floor, with zones, stairs and the garden](images/plan-2d.png)

## What it shows

- The outside walls with their doors and windows, interior walls, and the recessed entrance if there is one.
- Every item on the floor, layered so nothing small hides: rugs at the bottom, then furniture, then tabletop pieces, then hung decor and wall items. Doors and windows are easy to pick even when furniture is close.
- Stairs as treads with an arrow showing the way up, and on the floor above, the stairwell as a dashed "open below" void.
- Room zones, tinted and labelled with their area.
- The floor-plan image on the ground floor, at the opacity and fit you chose (see [[Tracing a floor plan|Tracing-a-floor-plan]]).
- Wi-Fi coverage circles and camera wedges while coverage is on (**W**). See [[Wi-Fi and security planning|Wi-Fi-and-security-planning]].
- Dimension labels for the room and each item, which **M** turns on and off.
- A cost heatmap, if you switch on **Cost heatmap** in the View options menu (the eye button). It tints the plan by how much money sits where, with a legend. See [[Views and tools|Views-and-tools]].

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

Controls that only make sense in 3D (the walls pill's **Up**, **Cut** and **Down**, the **All** floors toggles, the minimap, walkers, camera cones and the time of day) are disabled on the plan, with a "switch back to 3D view" tooltip.

## Room zones

Zones are named, coloured rectangles you drag on the plan to say which part of the floor is the kitchen, the bedroom and so on. Start one with **Build → Zones → ✏️ Draw zone**; a chip at the top says you're drawing, with **Done** to finish, and **Esc** or leaving the plan also ends it. Zones tint the plan, the minimap, the blueprint and the SVG, and the Statistics panel reports each one's items, cost and area. See [[Rooms and zones|Rooms-and-zones]] for the full steps.

## The minimap

The minimap is a small copy of this plan in the corner of the 3D view, switched on from the mode panel. It's a 3D-view helper, so its button is disabled while the plan is showing. See [[Views and tools|Views-and-tools]].

## Printing and exporting the plan

The plan is also what the blueprint, SVG, DXF and print-to-scale exports draw. See [[Export and print|Export-and-print]].
