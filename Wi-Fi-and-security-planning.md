# Wi-Fi and security planning

You can plan wireless coverage and CCTV in the same house you furnish: Wi-Fi access points show their range as rings, and security cameras show what they can see as a cone that turns red when something is in view. Both appear in 3D, on the 2D plan, on the printed blueprint and in the SVG and DXF exports.

![Seen from above: a Wi-Fi access point's rings and two wall cameras' vision cones](images/coverage-3d.png)

## Wi-Fi access points

**FURNISH → Tech → Wi-Fi AP** ($140). Place it like any other item, anywhere on a floor.

- It draws **three rings** on the floor around it: green at a third of its range, yellow at two thirds, orange at the full range. Read them as strong, fair and weak signal.
- Set the range with **Signal** in the item editor (or **Signal Range** in Style → size panel): 2–20 m in 0.5 m steps, 10 m to start with.
- The rings are a simple distance guide. Walls don't block them.

The **Router** ($160, also in Tech) is just furniture: it has no coverage rings.

Placing your first access point earns the "Wi-Fi Everywhere" achievement.

## Security cameras

Cameras have their own category: **FURNISH → Security** (or **Buy → Catalogue → Security** in the side panel). Instead of item tiles, it shows five camera types, each with the number of real models behind it:

| Type | Description in the menu | Example model |
| --- | --- | --- |
| **Dome** | Wide-angle dome | Hikvision DS-2CD2143G2-I |
| **Bullet** | Long-range barrel | Reolink RLC-810A |
| **PTZ** | Pan-tilt-zoom dome | Hikvision DS-2DE4425IW-DE |
| **Indoor** | Compact indoor pod | Google Nest Cam (battery) |
| **Battery** | Wireless spotlight cam | Ring Spotlight Cam Plus |

Click or tap a type to place a camera of that type. It snaps to the nearest wall, outside or interior, at about 2.4 m up (lower under a low ceiling), facing into the room. Drag it along the walls to move it, as with doors and windows. Every camera is $380.

### Choosing a model, range and field of view

Select the camera. The item editor shows its brand and model under the name, and a **Choose a real camera** card:

- **Camera model**: a list of 19 real cameras grouped by type, plus **Custom**. Under it, a line gives the chosen model's type, resolution, field of view, night-vision range and any note.
- **FOV**: the field of view, 20°–140°.
- **Range**: how far the cone reaches, 2–100 m.

Picking a model sets its real FOV and range. Moving either slider yourself switches the model to **Custom**.

### Mounting

The **Stand-off bracket** switch in the item editor chooses the mount:

- **OFF** (flush mount): the camera sits on the wall. **Rotate** flips it between facing into the room and facing out through the wall.
- **ON**: the camera stands off the wall on an arm and can pan freely: **Rotate** and **R** turn it like any other item.

Like every item, a new camera is locked: press **Unlock** before moving, turning or changing its mount.

### The vision cone

Each camera projects a cone: a wedge on the floor, a faint light volume from the lens, and a scan line that sweeps from side to side across the field of view.

- The cone is **cyan** while nothing is in view. When furniture, a walker or you (walking in EXPLORE) come inside it, it turns **red**, the wedge pulses faster and the scan line flares as it passes over the target.
- Rugs, doors, windows and other cameras don't trigger it, and a camera only sees items on its own floor.
- The cone isn't blocked by walls or furniture, so it shows what the camera could cover, not exactly what it would see.
- The light volume is faint enough not to wash a wall white where it meets one. The sweep runs at a steady 30 frames a second and pauses while the tab is hidden.

![A camera's cone turned red because furniture is inside it](images/camera-cone-alert.png)

### The older CCTV Camera

**FURNISH → Tech → CCTV Camera** ($230) is a simpler camera kept so that houses made with early versions still load. It has no cone: it draws three blue-to-purple rings like a Wi-Fi access point, with a **Coverage** range of 2–15 m (8 m to start). For planning, use the Security cameras above.

## Showing and hiding coverage

| Control | What it does |
| --- | --- |
| **W** | Shows or hides the Wi-Fi rings (3D and 2D) and the camera wedges on the 2D plan. It only works when the active floor has a Wi-Fi AP or an older CCTV Camera. Coverage is on when the editor opens. |
| **Camera cones** button in the mode panel ("Show camera cones" / "Hide camera cones") | Shows or hides the 3D cones. On when the editor opens. Disabled on the 2D plan. |

With **All** floors shown, every floor's rings and cones are drawn.

## Coverage on the plan and in exports

On the [[2D plan|The-2D-plan]], access points draw their range as tinted circles and security cameras draw their field of view as a wedge. A camera without its own range or FOV shows the default 7 m, 70° wedge.

![The 2D plan with a Wi-Fi circle and two camera wedges](images/coverage-2d.png)

The same coverage is drawn on the printed blueprint and the SVG, and goes on its own **COVERAGE** layer in the DXF so you can switch it off in CAD. See [[Export and print|Export-and-print]].
