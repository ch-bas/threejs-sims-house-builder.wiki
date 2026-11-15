# Lighting, weather and time of day

The 3D view has a sun that moves through the day, a sky that follows it, lamps and windows that light up at night, and rain or snow if you want them. All of it is in **Style → Time of Day** in the side panel, with two shortcuts on the keyboard.

These are view settings, like the camera: they aren't saved with the house or put in share links, and the editor opens at noon in clear weather every time. They exist in the 3D view only. On the 2D plan the Time of Day controls and the speed-up button are disabled.

![The Time of Day panel in the Style tab: the clock, the slider, the presets, Speed up time and the weather buttons](images/time-of-day-panel.png)

## Setting the time

- **The slider** runs from 00:00 to 24:00 in quarter-hour steps. The clock in the panel's title shows the time.
- **Presets**: **Dawn** (06:00), **Noon** (12:00), **Dusk** (18:00) and **Night** (22:00).
- **[** and **]** move the clock back or forward an hour, wrapping round midnight. They work during a drag and while you walk through the house.
- **▶ Speed up time** runs the clock at an hour per second, so a whole day takes 24 seconds. Press **⏸ Stop time** to stop it where it is. The same switch is the fast-forward button in the mode panel ("Speed up time").

## What changes through the day

- **The sun** rises in the east at 06:00, is highest at noon and sets in the west at 18:00. It's white at noon and warm at dawn and dusk, and paints match their swatches in daylight. Walls, the roof, the trees and the furniture cast shadows that move with it, and the house shadows its lawn. Window and shower glass let the light through rather than casting a solid shadow. Outside walls that face the sun take it directly, so trees and eaves cast shadows on them.
- **The sky** is a dome all round the lot, pale at the horizon and deeper overhead: blue at noon, warm orange and lavender at dawn and dusk, near-black over navy at night. Soft clouds sit low in it, and the sun is a disc with a glow round it that sinks to the horizon at dusk. Dusk fades gradually rather than switching off at 18:00.
- **The horizon**: past the lot the grass, the pavement and the road thin out into a haze, so the lot has no hard edge. The lawn, the paths, the pavement and the road have a texture of their own, with a kerb between the pavement and the road. On **Low** [[render quality|Views-and-tools]] the clouds, the kerb and the ground past the lot are left out.
- **At night** stars come out as it gets darker (they twinkle gently while time is sped up) and a moon rises after dusk, is highest at midnight and sets before dawn. Once the twilight is over the moon takes over from the sun, with a cool light that casts shadows of its own. Stars and moon stay in the sky however large the house is.

## Lamps at night

Four catalogue items give off light from an hour before sunset:

| Item | Where in the catalogue |
| --- | --- |
| Lamp | FURNISH → Tech |
| Floor Lamp | FURNISH → Tech |
| Pendant Light | FURNISH → Decor (hangs from the ceiling of its storey) |
| Lamppost | FURNISH → Outdoor |

They start at 17:00 and go out at 07:00, an hour after sunrise, casting a warm light on the floor, walls and furniture around them. They fade in over the evening and reach full strength about 19:30, and fade out the same way before morning. Set the time to **Night** to see it best, with the walls on **Cut** so you can look inside.

![Night, with the floor lamp and the pendant lights lit over the dining table and in the kitchen](images/night-lamps.png)

At night the house looks lived in, without any extra lights:

- **Lit windows**: a window with a lamp on in its room glows warm from outside, brighter towards the ceiling, with curtains drawn at the sides. A partition between the lamp and the window keeps it dark. Dormers glow when the top storey has a lamp on. Every storey counts, even one that isn't being shown.
- **Glowing lamps**: lamp shades and bulbs glow brighter as it gets dark, and each lamp that casts light has a soft halo round its bulb.
- **The street**: the neighbours' houses have some windows lit and some dark.
- **Walking at night**: in the [[Walkthrough|Walkthrough]], a room with a lamp on fills with a soft warm light while you're in it. From inside, the windows show the dark outside rather than glowing.
- **Switching lamps**: in EXPLORE, while the lamps are lit, press **E** facing a lamp to switch it off or on. A lamp switched off casts no light, its shade stays dark and its room's windows stop glowing unless another lamp lights them. It's only for that walk: every lamp is back on when you leave EXPLORE. See [[Walkthrough|Walkthrough]].

Limits:

- At most **eight** lamps cast light at a time: the ones nearest the point the camera is looking at (or nearest you in the walkthrough). Turn the camera towards another room and its lamps take over. This keeps the editor fast however many lamps you place.
- Lamps don't cast shadows.
- Light stays on its side of the outside walls: a lamp indoors doesn't light the garden, the neighbours, the outside of the walls, the eaves or the dormers.
- A lamp on a floor that isn't being shown lights nothing; with **All** floors on, every floor's lamps can light.

## The walkers' day

The [[walkers|Furnishing]] keep the same clock:

| Time | What they do |
| --- | --- |
| 23:00 to 07:00 | They head for bed, or the sofa. A walker who gets there sleeps for 60 to 90 seconds of real time, then gets up and wanders a while before going back, so a stopped clock doesn't pin everyone in bed. At 07:00 everyone gets up. |
| Around 08:00, 13:00 and 19:00 | Mealtimes, from 45 minutes before to 45 minutes after: hunger presses sooner, so they drift to the fridge and the stove. |
| The rest of the day | They go where their needs take them, or wander. |

A bed sleeps one walker, or two if it's a double (1.35 m wide or more). In EXPLORE, walking up to a sleeper's bed or sofa gets them up. Speed up time to watch a house go to bed and get up again.

## Weather

The three buttons under the time controls choose the weather:

- **Clear**: the default.
- **Rain**: thousands of streaks fall over the lot, the sun and the sky dim, and the grass looks wet and darker.
- **Snow**: flakes drift down, the sun softens and the ground turns white.

Nothing falls indoors: the rain and snow stop at your walls and roof, and stay off the ground under the eaves. Outside, they fall all the way to the ground, on a sloping lot or one set lower than the house too. Weather also darkens the night. It keeps falling outside the windows during the [[Walkthrough|Walkthrough]].

| Snow | Rain |
| --- | --- |
| ![Snow over the house and the street](images/weather-snow.png) | ![Rain over the house with the walls cut away](images/weather-rain.png) |

Like the time of day, the weather is a view setting: it isn't saved and it isn't in share links.

## Performance

The sun's shadows are only recalculated when something that casts them changes, so a still scene costs almost nothing to draw, and the night glow costs no extra lights. Speeding up time keeps the view redrawing. Rain and snow, like the walkers and the camera cones, move at a steady 30 frames a second and pause while the tab is hidden. If the editor feels slow, stop time, set the weather back to **Clear**, or choose a lower [[render quality|Views-and-tools]]. See also [[FAQ and troubleshooting|FAQ-and-troubleshooting]].
