# Three.js Sims-like House Builder

A house builder that runs entirely in your browser. Lay out a lot, raise walls, add floors and a roof, furnish every room from a catalogue of 69 items, then walk through it in first person or export the plan for print and CAD.

There is no account and no server: your house is saved in your browser, and you share it by sending a link.

**Open the app: <https://ch-bas.github.io/threejs-sims-house-builder/>**

![The editor in 3D: a furnished two-storey house with the walls cut away on the camera side](images/editor-3d.png)

| The 2D plan | The house from outside |
| --- | --- |
| ![The 2D plan of the ground floor, with named zones and garden items around the house](images/plan-2d.png) | ![The same house with every floor shown and all walls up, under a gable roof](images/exterior-all-floors.png) |

## Start here

1. [[Getting started|Getting-started]] — the screen, the camera and your first piece of furniture.
2. [[Building the house|Building-the-house]] — room size, walls, doors and windows, paint, roof, the street.
3. [[Furnishing|Furnishing]] — the catalogue, moving and locking items, sets, the budget.
4. [[Floors and stairs|Floors-and-stairs]] — more storeys and the stairs between them.
5. [[The 2D plan|The-2D-plan]] — a top-down plan you can edit, and room zones.
6. [[Walkthrough|Walkthrough]] — walk around inside with the keyboard and mouse.
7. [[Phones and tablets|Phones-and-tablets]] — the touch layout.
8. [[Saving, sharing and history|Saving-sharing-and-history]] — autosave, the library, share links and restore points.
9. [[Export and print|Export-and-print]] — JSON, CSV, GLB, PNG, SVG, DXF and print to scale.
10. [[Keyboard shortcuts|Keyboard-shortcuts]] and [[FAQ and troubleshooting|FAQ-and-troubleshooting]].

## For contributors

The app is a Next.js 15 static export with React 18 and raw Three.js (no react-three-fiber), written in strict TypeScript.

- [[Architecture|Architecture]] — the layers, how state flows, the stores.
- [[Rendering|Rendering]] — render-on-demand, disposal, shadows, the lamp pool.
- [[Data safety|Data-safety]] — schema migration, storage, restore points, house ids.
- [[Development and testing|Development-and-testing]] — commands, CI, checking changes in a browser.
- [[Releasing|Releasing]] — version bump, changelog, GitHub release, Pages deploy.

The code lives at [ch-bas/threejs-sims-house-builder](https://github.com/ch-bas/threejs-sims-house-builder). Bugs and ideas go in [the issue tracker](https://github.com/ch-bas/threejs-sims-house-builder/issues). This wiki describes version 1.20.0; the [changelog](https://github.com/ch-bas/threejs-sims-house-builder/blob/main/CHANGELOG.md) lists what each release added.
