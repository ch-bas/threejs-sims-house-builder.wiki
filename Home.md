# Three.js House Builder

A house builder that runs entirely in your browser. Lay out a lot, raise walls, make the house a rectangle or an L, add floors and a roof, furnish every room from a catalogue of 158 items, many in a choice of colours, with barn, pocket and French doors and shuttered windows, lay patios, decks and lawns and fence the garden, then walk through it in first person, upstairs and out into the street, with walkers who keep the clock, eat at the table and step out into the garden, play a challenge brief for its badge, keep the best shots in a photo album, or measure the plan, pin the dimensions and export it for print and CAD, or look at it on a table in AR on an iPhone or iPad. Lengths show in metres or in feet and inches, whichever you prefer, and the editor speaks English, German, Turkish, French, Simplified Chinese and Japanese.

There is no account and no server: your house is saved in your browser, and you share it by sending a link, which opens as a read-only tour your friend can keep a copy of. Drop a house file on the page to open it. You can also install it, so it opens in its own window like an app, and once you've opened it online it works offline too (see [[Getting started|Getting-started]]).

**Open the app: <https://ch-bas.github.io/threejs-sims-house-builder/>**

![The editor in 3D: a furnished two-storey house with the walls cut away on the camera side](images/editor-3d.png)

| The 2D plan | The house from outside |
| --- | --- |
| ![The 2D plan of the ground floor, with named zones and garden items around the house](images/plan-2d.png) | ![The same house with every floor shown and all walls up, under a gable roof](images/exterior-all-floors.png) |

## Start here

1. [[Getting started|Getting-started]] — the start chooser, choosing your language, the Getting started card, What's new after an update, the screen, the camera, your first piece of furniture, installing the app, working offline and updating.
2. [[Building the house|Building-the-house]] — room size, the L-shaped house, walls, doors and windows of every type, paint inside and out.
3. [[Rooms and zones|Rooms-and-zones]] — interior walls you can move, room stamps, closed rooms and named zones, in 3D or on the plan, and whole rooms to move, mirror or copy.
4. [[Roof and dormers|Roof-and-dormers]] — flat, gable and hipped roofs, their pitch and ridge, and dormer windows.
5. [[Site and neighbours|Site-and-neighbours]] — sloped ground, neighbours, the street, pavement, a recessed porch, and paving, gravel, decks and lawns in the garden.
6. [[Tracing a floor plan|Tracing-a-floor-plan]] — build over a drawing of a real house, as the floor itself or as a guide under the walls.
7. [[Furnishing|Furnishing]] — placing, moving, locking, grouping and copying items, laying fences and hedges in runs or round the whole lot, and the walkers and their cards. The [[Catalogue|Catalogue]] lists every item, and [[Budget|Budget]] covers the funds, the budget and the optional hard budget.
8. [[Templates, themes and sets|Templates-themes-and-sets]] — ready-made houses, six challenge briefs, colour themes, furniture sets, Surprise me.
9. [[Floors and stairs|Floors-and-stairs]] — more storeys and the stairs between them.
10. [[Lighting, weather and time of day|Lighting-weather-and-time]] — the sun and sky, lit windows and lamps at night, rain and snow.
11. [[Wi-Fi and security planning|Wi-Fi-and-security-planning]] — access point coverage and CCTV vision cones.
12. [[Views and tools|Views-and-tools]] — the camera and its gliding presets, metres or feet and inches, the distance tool with snapping and pinned dimensions, labels, the heatmap, the minimap, render quality, sounds, photo mode with its presets, and the photo album.
13. [[The 2D plan|The-2D-plan]] — a top-down plan where you can edit items, walls, zones and garden surfaces, and measure.
14. [[Walkthrough|Walkthrough]] — walk the house, climb the stairs, open doors, sit down, switch the lamps and the TV, listen to the rain, the birds and the doors, and step outside, with the keyboard and mouse or by touch.
15. [[Phones and tablets|Phones-and-tablets]] — the touch layout and the back gesture.
16. [[Achievements and statistics|Achievements-and-statistics]] — the 19 achievements, the challenge badges, room scores, what the walkers go without and the numbers behind your house.
17. [[Saving, sharing and history|Saving-sharing-and-history]] — autosave, the library, opening house files, share links and the shared-house tour, restore points and kept versions, and the one-file backup with its weekly reminder.
18. [[Export and print|Export-and-print]] — JSON, CSV, GLB, USDZ and View in AR, PNG, SVG, DXF and print to scale.
19. [[Accessibility|Accessibility]] — reduced motion, high-contrast mode, the keyboard and screen readers.
20. [[Keyboard shortcuts|Keyboard-shortcuts]] (press **?** in the editor for the same list) and [[FAQ and troubleshooting|FAQ-and-troubleshooting]].

| A street of neighbours | Night, with the lamps on |
| --- | --- |
| ![Party-wall neighbours and the street along the road](images/neighbours-street.png) | ![The house at night with its lamps lit](images/night-lamps.png) |

## For contributors

The app is a Next.js 15 static export with React 18 and raw Three.js (no react-three-fiber), written in strict TypeScript.

- [[Architecture|Architecture]] — the layers, how state flows, the stores.
- [[Rendering|Rendering]] — render-on-demand, quality tiers, the frame budget, disposal, shadows, the lamp pool.
- [[Data safety|Data-safety]] — schema migration, storage, restore points and kept versions, the saved-by stamp, the offline cache, backups, house ids.
- [[Development and testing|Development-and-testing]] — commands, CI, checking changes in a browser.
- [[Releasing|Releasing]] — milestone branches, the release pull request, the GitHub release and the Pages deploy.

The code lives at [ch-bas/threejs-sims-house-builder](https://github.com/ch-bas/threejs-sims-house-builder). Bugs and ideas go in [the issue tracker](https://github.com/ch-bas/threejs-sims-house-builder/issues). This wiki describes version 2.0.0 and is in English only; the [changelog](https://github.com/ch-bas/threejs-sims-house-builder/blob/main/CHANGELOG.md) lists what each release added. The site's [third-party-licenses.txt](https://ch-bas.github.io/threejs-sims-house-builder/third-party-licenses.txt) lists the licences of every package, font and model it ships.
