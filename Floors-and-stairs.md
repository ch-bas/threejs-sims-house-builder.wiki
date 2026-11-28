# Floors and stairs

A house can have up to four floors: the ground floor and three above it. All floors share the building's footprint and roof, so a corner cut out for an L-shaped house is cut on every floor, but each has its own items, interior walls, zones, wall colours, floor finish and storey height.

## Working with floors

You always edit one floor at a time, the **active floor**. Items you place, paste or arrange go onto it.

- **Floor pill** (top right): one button per floor, numbered from the ground up, and **+** to add a floor on top.
- **PgUp / PgDn** move up and down a floor. The camera glides up or down to the new storey rather than jumping (with the system's "reduce motion" setting on, it cuts straight there).
- **Build → Floors** in the side panel lists the floors with their item counts and storey heights, and has more:
  - **+ Floor** adds a new empty floor; **Clone** duplicates the active floor with everything on it. Under the [[hard budget|Budget]], a clone you can't afford is refused with a message saying what it would buy and what's left.
  - The pencil renames a floor, as does a double-click on the name with a mouse.
  - ✕ removes a floor and its items, after asking. Undoing it stays on the floor you were on; undoing a change made on another floor switches to that floor so you can see it.
  - The arrows move a floor up or down the stack.
  - The note under the list gives the building's height to the eaves.

Garden items stay on the ground floor: they can't be placed or pasted upstairs, and cloning a floor doesn't copy the garden into the sky.

## Showing every floor

**All** (in the floor pill, and in the Floors panel) shows every storey at once. Floors other than the active one are drawn translucent so you can see through them; with the walls **Up** the house is drawn solid, roof and all, which is the best way to look at it from outside.

![Every floor shown with the walls up](images/exterior-all-floors.png)

Both **All** toggles work in 3D only. On the 2D plan you see the active floor, and **Floor below** in the View options menu adds the walls and stairs of the storey underneath as a faint guide. See [[The 2D plan|The-2D-plan]].

## Storey heights

Each floor has its own floor-to-floor height, from 1 m to 6 m (3 m unless you change it), set in **Build → Room Settings → Storey height** for the active floor. **Reset** beside the field goes back to 3 m. Walls, furniture, lamps, the roof, dragging, the walkthrough eye height and the camera all follow it, and the floor list shows each storey's height. A low top storey (say 1.1 m) makes a loft knee wall under the roof, and hung decor on a low storey comes down to fit under its ceiling.

Every storey above the ground floor stands on a thin floor slab with a plaster underside. Seen from below, an upper storey is closed rather than open to the sky, and in the sun it shades the storey below instead of letting the light through.

## Stairs

Stairs are items in the **Structure** category (DESIGN mode → **Openings**). They can't stand in the cut corner of an L-shaped house, and a cut through them is refused, on any floor: moving a flight would drag its stairwell under what stands upstairs.


- **Stairs**: a straight flight of 14 steps with handrails and a closed string along each side that follows the steps.
- **Winder Stairs**: a half-turn dog-leg: an up flight, a fan of winder treads, and a return flight.

Place stairs on the **lower** of the two floors they connect. They climb exactly to the storey above, whatever its height. A flight on the top storey has nowhere to go: it stops just under the roof, and its controls say "This flight leads nowhere: there is no floor above it."

Every [[template|Templates-themes-and-sets]] has a front door and windows, and the Two-Story Home's floors are joined by stairs, so you can walk from the lot to the upper floor in EXPLORE.

In the item editor beside the selected stairs, and in the size panel (Style tab), you can switch a stair between **Straight** and **Winder** and set the **up-flight lead-in** (how many steps before the turn). A stair too shallow for its winder fan is laid out straight instead of producing odd treads.

### Stairwells

The floor above gets a hole only where a tread comes within 2.0 m of headroom under it, not over the whole stair. For a winder that's an L over the turn and the return flight. A stairwell has one shape everywhere: the hole you see, where furniture may not stand and where you can't walk all match, on every storey height, and a winder against a wall no longer cuts a whole box out of the floor above. The stairwell:

- is cut through the slab in 3D, and lined in the walkthrough so it doesn't open onto the sky;
- isn't counted as part of a closed room, and a room's own floor stops at it;
- appears on the floor above in the 2D plan, the minimap, the blueprint and the SVG/DXF exports as a dashed "open below" void;
- counts as a collision for furniture placed over it on the floor above, and Arrange keeps furniture out of it;
- has a guard rail round it on the floor above (see below);
- stops you in the walkthrough, so you can't step into the hole.

Mirroring a winder flips which way it turns, and moves its stairwell with it. Shortening a stair never makes the hole bigger. A hole never runs past the outside walls, and two stairs whose holes overlap make one opening: the two flights' own holes joined together, not the box round both, so the floor between them that you can walk on is solid in 3D too. The plans draw it exactly as the floor is cut.

### The guard rail

The floor above gets a rail round its stairwell: posts, balusters, a bottom rail and a handrail 0.9 m up, standing just inside the edge of the hole so it never takes floor space from furniture. It's left open:

- where you step off the flight, at least a person wide;
- along an outside wall or a partition, which guards that edge already, except across a door in it, or along an outside wall the storey hides;
- where two stairwells meet, so overlapping stairs get one rail round their one hole.

The rail follows the hole, so it moves and changes shape with the stairs below. It hides with the walls on **Down**, and in the walkthrough it stops you, but you can see over it. The plan, the minimap, the blueprint and the SVG and DXF exports draw it as a solid line just inside the dashed outline of the hole, and the GLB has it. There's nothing to place or pay for.

![The first floor with the walls cut away: a rail round three sides of the stairwell, open on the side where the stairs arrive](images/stair-rail.png)

### Headroom

When a flight has less than 2 m of clear height, its controls say so, in the item editor and in the size panel (Style tab): for example "Only 1.9 m of headroom on this flight; 2 m is the minimum." It's a warning only: you can keep the stair as it is.

![A selected stair on the 2D plan, with the headroom warning in the item editor and the hatch over its treads](images/stair-headroom.png)

The clear height is the least on the flight, from the floor at its foot to its top tread, so a storey under 2 m high always warns. A stair on the top storey has no floor above, so it gets the "leads nowhere" note instead. A flight up to the top storey only has that storey's ceiling to clear under a flat roof: a pitched roof rises from the top of the walls, and with no roof nothing is overhead.

On the 2D plan, stairs are drawn as treads with an arrow showing the way up. The treads under the stairwell carry a hatch, on the plan and the blueprint, in the SVG, in the print-to-scale sheet and on the DXF's STAIR-CUT layer. The minimap leaves it off, because it's too small to show it.
