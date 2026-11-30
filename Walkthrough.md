# Walkthrough

**EXPLORE** mode puts you inside the house at eye height. You can walk from room to room, with the doors opening as you come, climb the stairs, switch the lamps at night, go out of the front door and look round the street, with rain on the roof and your footsteps if you like. It works with a keyboard and mouse, and on phones and tablets with touch controls.

![Walking through the living room in EXPLORE mode](images/walkthrough.png)

## Starting and stopping

1. Press **EXPLORE** in the mode panel (bottom right). The build tools disappear, the selection is cleared and editing is locked, so walking can't change the house (see EXPLORE doesn't edit the house below).
2. You arrive just inside the entrance, looking into the house: the porch's door if the house has a recessed entrance, otherwise a door on the street side, otherwise any outside door. A house without an outside door starts you at the top of the stairs, or in the roomiest spot on the floor, without a pause even in a very large house. You never start inside a piece of furniture.
3. **Click the view** to start looking around. The browser locks the mouse pointer to the page, and moving the mouse turns your head. If the browser refuses the first click, the hint at the bottom says "Click again to look around".
4. Walk with **W A S D** or the **arrow keys**. Hold **Shift** to go twice as fast.
5. **Esc** gives the pointer back to you (browsers reserve this first press). Press **Esc** again to leave the walkthrough, or press **DESIGN** or **FURNISH**.

When you leave, you go back to the mode you came from (DESIGN or FURNISH), and the camera goes back to where it was before you started.

## The walk HUD

![The walk HUD before the first click: the floor and the clock at the top, the start hint at the bottom](images/walk-hud-desktop.png)

While you walk, a few hints sit over the view:

- **At the top**: the floor you're on and the time of day, with a sun or moon.
- **At the bottom**, before you click: "Click to look around · Esc again to exit". Once the pointer is locked it lists the walking keys: **WASD** walk, **Shift** sprint, **PgUp/PgDn** floor (only in a house with more than one floor), **[ ]** time and **Esc** release.
- **In the middle**, a small dot marks where you're looking. When a seat is in reach it grows into a ring with a prompt such as "E Sit on Sofa", or "E Stand up" while you're sitting. At night a lamp in reach gives "E Switch off the lamp" or "E Switch on the lamp", and a TV, at any hour, "E Switch on the TV" (see [Switching lamps and the TV](#switching-lamps-and-the-tv)).

## Stairs and floors

- Walk onto a flight and you climb it step by step; the floor you're on becomes the active floor as you reach the landing. Walking down works the same way. You can't step onto a flight from the side half way up, or walk off a landing into the stairwell: on the floor above, a guard rail runs round the hole, open only where the stairs arrive and along the walls. It stops you but not your view, and from the top treads you can't climb over it sideways onto the landing. See [[Floors and stairs|Floors-and-stairs]].
- **PgUp** and **PgDn** change floor without walking. Going up you land at the top of the stairs; going down, at the foot of the flight, facing away from it. Picking a floor in the floor pill, or the floor buttons beside the thumb stick on a touch screen, does the same.
- Indoors you see your own storey. Near the stairs the storeys above and below are drawn too, so you can look up and down the flight. Stairwells are lined, so you look up a shaft rather than at the sky.
- Lamps light the storey you're on; from the top tread of a flight, the lamps of the storey above take over. At night a room with a lamp on fills with a soft warm light while you stand in it, and since 2.1.0 the view out through a window is dark too, no longer lit like dusk; at dusk the glass keeps its glow.

## Doors

Doors open for you. Walk up to one and, once you're within about 1.8 m, it swings open away from you, so it never swings into your face; by the time you reach the doorway it stands fully open. Walk on and it shuts again behind you. That works for interior doors and outside doors alike, and from either side: a door swings the way you're going. A door set to open **Outward** in its editor always swings out of the room it faces, whichever side you come from.

The other door types open their own way. Both leaves of a double door swing open together. A sliding door slides one pane across the other, and only the slid-open part is a way through: walk at the fixed pane and you meet glass. An archway has nothing to open, so you just walk through it.

![Walking up to an interior door in EXPLORE: it has swung open away from the walker, into the room beyond](images/door-open.png)

Doors open for the walkers too, the nearest person deciding which way a door swings, and with the walkers on they do so in the orbit view as well; see [[Furnishing|Furnishing]]. Otherwise doors move only while you walk. On the 2D plan, in the exports and in the GLB they are always shut, and leaving EXPLORE shuts any door that was open (unless a walker is passing through it). With the system's "reduce motion" setting on, a door opens and shuts in one step instead of swinging, and since the walkers then stand still, only you open doors.

## Outside

Outside doors are open to you: walk through one and you're out on the lot, on the ground as it slopes, and the whole house is drawn. If the house has a recessed entrance, you come out through the porch and down its steps. Walk round the garden and along the street; the neighbours' houses are solid, so you go round them, and the edge of the lot keeps you in. Walk back in through any outside door.

Garden items are solid outside, like furniture is indoors.

## Sitting down

Stand near a chair, sofa, armchair, bench, bed or toilet, look towards it and press **E**. The seat has to be on your side of the wall: you can't sit on a seat behind a wall or a partition, or on an indoor sofa from the lawn outside. You sit down facing the nearest TV in front of the seat, if it's in the same room, or the way the seat faces if not. You sit at the same height as the walkers on the same sofa, chair or bench, and a resized seat raises you both. Press **E** again, or take a step, to stand up where you were. A garden bench works too. Sitting and standing ease you into place, unless the system's "reduce motion" setting is on, in which case they happen in one step.

## Switching lamps and the TV

At night, when the lamps are lit (from 17:00 to 07:00), walk up to a lamp, floor lamp, pendant light or lamppost, look towards it and press **E** to switch it off; press **E** again to switch it back on. The prompt in the middle says what **E** will do: "Switch off the lamp" or "Switch on the lamp". A switched-off lamp casts no light, its shade goes dark and the windows of its room stop glowing if no other lamp lights them.

A **TV** switches the same way, at any hour, since a screen shows by day too: walk up to it, look at it and press **E** for "Switch on the TV". Its screen lights up with a cool glow; **E** again switches it off. A lit screen adds no light to the room, only the glow of the picture.

![At 22:00 in EXPLORE, facing a lit lamp in the bedroom, with the E prompt to switch it off](images/lamp-switch.png)

- Like a seat, a lamp or a TV has to be within reach and on your side of the wall. What you face comes first, and a seat before a switch, so a lamp beside the sofa never takes **E** from sitting down. Sitting on the sofa in front of the TV, stand up first to switch it.
- By day no lamp is offered: switching one would change nothing you can see.
- Switching isn't an edit. It's only for this walk: there's no undo step and nothing is saved, every lamp is back on and every TV back off when you leave EXPLORE, and loading another house resets them.
- On a touch screen the **Sit** button becomes **Switch off** or **Switch on**, with a lamp or a TV icon, while one is in reach.

## Rain, footsteps, birds and doors

The sound tile in the mode panel has a third setting, **Sounds + ambience** (see [[Views and tools|Views-and-tools]]). With it on, EXPLORE adds these sounds, all made by the browser on the spot:

- **Rain** while the weather is rain: soft and dull through the roof when you're indoors, louder and brighter out on the lot. It fades in and out rather than starting with a click. Snow is silent.
- **Footsteps** paced by the distance you walk, about one every 0.75 m: standing still or walking into a wall makes no sound, and sprinting steps twice as often. They land on a floor indoors and, softer, on grass outside.
- **Birds** by day: a dawn chorus from 05:00, loudest from 06:00 to 08:00, quieter through the day and gone by 20:30. Rain silences them, and in the snow only a few call.
- **Crickets** at night, from about 21:00 until 04:00 or so, in clear weather only.
- **Doors**: a creak as a door starts to swing open and a soft knock as it shuts, yours and the walkers' alike. A door is loudest close by and fades out by 12 m; one on another storey is faint.

Indoors, the birds and the crickets are much quieter, as if heard through the walls and the glass. With the system's "reduce motion" setting on, the footsteps are left out and the rest stays. The ambience plays only on the 3D walk, and goes quiet while the tab is hidden.

## Time of day

**[** and **]** move the clock back or forward an hour while you walk (on a touch screen, tap the clock to go forward an hour), so you can watch a room go from day to night. The clock at the top shows the time. Lamps light the rooms at night, and the weather keeps going outside the windows. See [[Lighting, weather and time of day|Lighting-weather-and-time]].

## On a phone or tablet

On a touch screen there's no pointer to lock:

- **Drag** on the view with one finger to look around.
- The **thumb stick** at the bottom left walks: push it the way you want to go. A light push walks slowly, most of the way at walking speed, and right to the rim to **sprint**, as Shift does on a keyboard. The knob fills while you sprint, and you slow down again as soon as you ease off the rim.
- In a house with more than one floor, **floor up** and **floor down** buttons sit beside the stick, doing what PgUp and PgDn do: you land at the stairs on the next floor. The button with no floor beyond it is greyed out.
- A **Sit** button appears at the bottom right when a seat is in reach, and becomes **Stand** while you're sitting.
- The bar at the top shows the floor, the time and "Drag to look", with an **✕** button that leaves the walkthrough. **Tap the clock** to move the time on an hour, as **]** does.

![Walking on a phone: the floor, clock and leave button at the top, the thumb stick with the floor buttons beside it at the bottom left](images/walk-touch.png)

See [[Phones and tablets|Phones-and-tablets]].

## What you'll notice

- Your eye height follows the storey height of the floor you're on.
- You can't walk through furniture, interior walls or outside walls: you slide along sofas and partitions, and pass through doorways. Rugs are walked over. Partitions reach the ceiling.
- Every wall and the roof stand up while you walk, whatever the walls pill says; your Up, Cut or Down choice comes back when you leave.
- Lower storeys have a ceiling. Under a roof, the attic ceiling on the top storey is plain plaster just under the roof, not the underside of the shingles, and each dormer opens into the room, so you can see its window from inside.
- Every template has a front door and windows, so you can walk out of any of them onto the lot.
- On a low attic or loft, pictures and curtains hang below the ceiling instead of poking through it. See [[Furnishing|Furnishing]].
- Camera cones hide with their storey while you walk, and don't show through floors and ceilings.
- If the walkers are on, they keep going about their day while you walk: wandering, sitting down, giving way, going to the fridge, the sofa, the TV, the computer or the bathroom when they need to, to bed at night and to the kitchen at mealtimes (see [[Furnishing|Furnishing]]). Walk up to a sleeper's bed or sofa and they get up: it's yours. You and they are solid to each other: you can't walk through a walker, and a walker never walks into you, but waits a moment and then goes round you. Nobody takes a seat someone else is sitting in, so a walker won't sit on top of you, and you can't sit where a walker sits. A walker who is in your way on the way to or from a seat steps aside after a couple of seconds.
- In the daytime, in dry weather, the ground floor's walkers step out into the garden through any outside door: to the bench, the barbecue, the pool or the picnic table. They come back in at dusk or when it starts to rain or snow. Walkers also take a meal from the fridge to the dining table. See [[Furnishing|Furnishing]].
- Walkers belong to their storey. Climbing the stairs, pressing PgUp or PgDn or switching floors doesn't make them vanish and reappear somewhere else: the walkers on the floor you left carry on where they were when you come back.
- Security cameras spot you, as they spot the walkers: a camera's cone turns red when you walk into it. See [[Wi-Fi and security planning|Wi-Fi-and-security-planning]].
- Standing still costs nothing: the view only redraws when you move or something in it does. Walking speed stays the same on slow machines, down to about 10 frames per second. Ctrl, Cmd and Alt shortcuts never make you walk.
- Keys typed into a search field stay in that field: on a touch walk, Esc doesn't leave EXPLORE and E doesn't sit you down.

## EXPLORE doesn't edit the house

EXPLORE is for looking around, whichever view you're in. Controls that would change the house are disabled, with the hint "Not while exploring — switch to DESIGN or FURNISH to change the house", and the same note shows at the top of the side panels.

**Off in EXPLORE:**

- the editing shortcuts: rotate, nudge, duplicate, copy, paste and delete;
- the item panel's editing controls;
- clicks on the 2D plan, which only select;
- the Up, Cut and Down walls pill (the walls stay up while you walk);
- Surprise me, Add floor and the Hard budget switch;
- the side panels' Arrange, Clear floor, Lock all, Import, Templates, Saved Layouts, themes and the Build and Buy tabs, and Restore and the delete buttons in Storage & backup.

**Still on:** undo and redo, the exports, Back up all, time of day, the weather, and switching lamps and TVs with **E**, which isn't an edit.

## Limitations

- The Screenshot PNG button is disabled while you walk. For a picture without the HUD, use photo mode from the View options menu before you start; see [[Views and tools|Views-and-tools]].
- Neighbours are scenery: you walk round them, not into them.
