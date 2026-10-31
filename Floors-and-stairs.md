# Floors and stairs

A house can have up to four floors: the ground floor and three above it. All floors share the building's footprint and roof, but each has its own items, interior walls, zones, wall colours, floor finish and storey height.

## Working with floors

You always edit one floor at a time, the **active floor**. Items you place, paste or arrange go onto it.

- **Floor pill** (top right): one button per floor, numbered from the ground up, and **+** to add a floor on top.
- **PgUp / PgDn** move up and down a floor.
- **Build → Floors** in the side panel lists the floors with their item counts and storey heights, and has more:
  - **+ Floor** adds a new empty floor; **Clone** duplicates the active floor with everything on it. Under the [[hard budget|Budget]], a clone you can't afford is refused with a message saying what it would buy and what's left.
  - The pencil (or a double-click on the name) renames a floor.
  - ✕ removes a floor and its items, after asking. Undoing it stays on the floor you were on; undoing a change made on another floor switches to that floor so you can see it.
  - The arrows move a floor up or down the stack.
  - The note under the list gives the building's height to the eaves.

Garden items stay on the ground floor: they can't be placed or pasted upstairs, and cloning a floor doesn't copy the garden into the sky.

## Showing every floor

**All** (in the floor pill, and in the Floors panel) shows every storey at once. Floors other than the active one are drawn translucent so you can see through them; with the walls **Up** the house is drawn solid, roof and all, which is the best way to look at it from outside.

![Every floor shown with the walls up](images/exterior-all-floors.png)

Both **All** toggles work in 3D only. On the 2D plan you see the active floor.

## Storey heights

Each floor has its own floor-to-floor height, from 1 m to 6 m (3 m unless you change it), set in **Build → Room Settings → Storey height** for the active floor. **Reset** beside the field goes back to 3 m. Walls, furniture, lamps, the roof, dragging, the walkthrough eye height and the camera all follow it, and the floor list shows each storey's height. A low top storey (say 1.1 m) makes a loft knee wall under the roof, and hung decor on a low storey comes down to fit under its ceiling.

## Stairs

Stairs are items in the **Structure** category (DESIGN mode → **Openings**):

- **Stairs**: a straight flight of 14 steps with stringers and handrails.
- **Winder Stairs**: a half-turn dog-leg: an up flight, a fan of winder treads, and a return flight.

Place stairs on the **lower** of the two floors they connect. They climb exactly to the storey above, whatever its height.

Every [[template|Templates-themes-and-sets]] has a front door and windows, and the Two-Story Home's floors are joined by stairs, so you can walk from the lot to the upper floor in EXPLORE.

In the item editor beside the selected stairs, and in the size panel (Style tab), you can switch a stair between **Straight** and **Winder** and set the **up-flight lead-in** (how many steps before the turn). A stair too shallow for its winder fan is laid out straight instead of producing odd treads.

### Stairwells

The floor above gets a hole only where a tread comes within 2.0 m of headroom under it, not over the whole stair. For a winder that's an L over the turn and the return flight. A stairwell has one shape everywhere: the hole you see, where furniture may not stand and where you can't walk all match, on every storey height, and a winder against a wall no longer cuts a whole box out of the floor above. The stairwell:

- is cut through the slab in 3D, and lined in the walkthrough so it doesn't open onto the sky;
- appears on the floor above in the 2D plan, the minimap, the blueprint and the SVG/DXF exports as a dashed "open below" void;
- counts as a collision for furniture placed over it on the floor above, and Arrange keeps furniture out of it;
- stops you in the walkthrough, so you can't step into the hole.

Mirroring a winder flips which way it turns, and moves its stairwell with it. Shortening a stair never makes the hole bigger.

On the 2D plan, stairs are drawn as treads with an arrow showing the way up.
