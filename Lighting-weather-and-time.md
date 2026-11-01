# Lighting, weather and time of day

The 3D view has a sun that moves through the day, a sky that follows it, lamps that come on at night, and rain or snow if you want them. All of it is in **Style → Time of Day** in the side panel, with two shortcuts on the keyboard.

These are view settings, like the camera: they aren't saved with the house or put in share links, and the editor opens at noon in clear weather every time. They exist in the 3D view only. On the 2D plan the Time of Day controls and the speed-up button are disabled.

![The Time of Day panel in the Style tab: the clock, the slider, the presets, Speed up time and the weather buttons](images/time-of-day-panel.png)

## Setting the time

- **The slider** runs from 00:00 to 24:00 in quarter-hour steps. The clock in the panel's title shows the time.
- **Presets**: **Dawn** (06:00), **Noon** (12:00), **Dusk** (18:00) and **Night** (22:00).
- **[** and **]** move the clock back or forward an hour, wrapping round midnight. They work during a drag and while you walk through the house.
- **▶ Speed up time** runs the clock at an hour per second, so a whole day takes 24 seconds. Press **⏸ Stop time** to stop it where it is. The same switch is the fast-forward button in the mode panel ("Speed up time").

## What changes through the day

- **The sun** rises in the east at 06:00, is highest at noon and sets in the west at 18:00. It's white at noon and warm at dawn and dusk, and paints match their swatches in daylight. Walls, the roof, the trees and the furniture cast shadows that move with it, and the house shadows its lawn. Outside walls that face the sun take it directly, so trees and eaves cast shadows on them.
- **The sky** is a gradient from the horizon up: blue at noon, warm orange and lavender at dawn and dusk, near-black over navy at night. Dusk fades gradually rather than switching off at 18:00.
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

![Night, with a floor lamp, a table lamp and the pendant lit inside and the lamppost lit outside](images/night-lamps.png)

Limits:

- At most **eight** lamps cast light at a time: the ones nearest the point the camera is looking at (or nearest you in the walkthrough). Turn the camera towards another room and its lamps take over. This keeps the editor fast however many lamps you place.
- Lamps don't cast shadows.
- A lamp on a floor that isn't being shown lights nothing; with **All** floors on, every floor's lamps can light.

## Weather

The three buttons under the time controls choose the weather:

- **Clear**: the default.
- **Rain**: thousands of streaks fall over the lot, the sun and the sky dim, and the grass looks wet and darker.
- **Snow**: flakes drift down, the sun softens and the ground turns white.

Nothing falls indoors: the rain and snow stop at your walls and roof. Weather also darkens the night. It keeps falling outside the windows during the [[Walkthrough|Walkthrough]].

| Snow | Rain |
| --- | --- |
| ![Snow over the house and the street](images/weather-snow.png) | ![Rain over the house with the walls cut away](images/weather-rain.png) |

Like the time of day, the weather is a view setting: it isn't saved and it isn't in share links.

## Performance

The sun's shadows are only recalculated when something that casts them changes, so a still scene costs almost nothing to draw. Speeding up time, rain and snow keep the view redrawing; if the editor feels slow, stop time and set the weather back to **Clear**. See also [[FAQ and troubleshooting|FAQ-and-troubleshooting]].
