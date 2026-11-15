# Architecture

The app is a Next.js 15 static export (`output: 'export'`) with React 18, raw Three.js (no react-three-fiber), Tailwind and a little Zustand. There's no backend and no runtime data fetching: everything runs in the browser, persistence is `localStorage` (and, for the photo album alone, IndexedDB), and sharing is a URL. The project is deliberately light on runtime dependencies; please open an issue before adding one.

This page is the map. For a file-by-file list see [docs/architecture.md](https://github.com/ch-bas/threejs-sims-house-builder/blob/main/docs/architecture.md) in the repository, and for the reasoning behind individual decisions [docs/design-notes.md](https://github.com/ch-bas/threejs-sims-house-builder/blob/main/docs/design-notes.md).

`docs/architecture.md` is kept honest by a unit test, `lib/docs-drift.test.ts`: it fails when a source file under `components/room-organizer/`, `app/` or `scripts/`, or a root `*.config.*` file, has no line there, or when the furniture count it states (or the README's) differs from the catalogue. A new module gets its line in the same pull request.

## Where the code lives

```
app/                      Next.js shell: layout (with the head script and the JavaScript-off notice), page, error boundaries, the 404 page, icons, the install manifest and the committed fonts
docs/                     architecture.md (the module layout, file by file) and design-notes.md
scripts/                  the post-build steps (chunk preloads, CSP, licence notices), the bundle budget and smoke test, and the icon and people.glb generators
components/ui/            shadcn-style primitives (button, card, native select, …)
components/room-organizer/
  room-organizer.tsx      the orchestrator: wires hooks into contexts and composes the panels
  lib/                    pure domain logic
  three/                  Three.js scene builders
  hooks/                  React glue: state, scene lifecycle, interaction
  contexts/               React contexts for the editor and the selection
  panels/                 presentational UI
  canvas-2d/              the 2D renderer
  plotcraft/              the SVG icon set
```

## The orchestrator

`room-organizer.tsx` wires the hooks into the contexts and composes the panels. It used to hold much of the editor's behaviour itself; since 1.32.0 that is split by seam into hooks, each with its own tests where it has logic of its own:

- `use-selection-actions.ts`: the selection (primary, extras, the selected wall), group expansion and custom sets.
- `use-wall-draft.ts`: the wall tool's draft: the anchor and snapped tip, a typed length, the room stamp in hand, reset on a tool or floor change.
- `use-item-commands.ts`: rotate, twist, remove, duplicate, copy and paste, nudge and lock on the selection, with their refusals and cues.
- `use-scene-life.ts`: what moves on its own: the walk and its exit, the walkers and the people model, the weather, the camera cones; since 1.35.0 also the clock the walkers read (a ref the view store writes, so a clock tick re-renders nothing), the door swinger for the player and the walkers, the lamp switch and the ambience.
- `use-start-challenge.ts`: a challenge brief over the house through the whole-house load path, like `use-load-template.ts`.
- `use-house-loading.ts`: the loads the editor makes on its own: the opening house (a share link's as a read-only tour), a toured house kept with Keep a copy, another tab's save, each by the load rules.
- `use-load-template.ts`: a template over the house through the whole-house load path, shared by the Templates panel and the start chooser.
- `use-set-game-mode.ts`: the DESIGN / FURNISH / EXPLORE switch with what it brings along, shared by the mode panel and the Getting started card.
- `useCameraPad` (in `use-camera-presets.ts`): the camera pad's orbit and zoom.

New behaviour belongs in one of these, or a new hook, rather than back in the orchestrator.

## The layers

The layering inside `components/room-organizer/` is strict. Put new code in the lowest layer it can live in.

- **`lib/`**: pure domain logic. No React, no Three.js. Types, the catalogue and constants, geometry and collision, snapping, schema migration and repair, persistence, the share-URL codec, themes, achievements, storeys, the site and street, dormers, stairs, version history and restore points, zones, the walkthrough's world (`walk-world.ts`: floors, treads and the lot; `walk-collision.ts`: furniture, shell and neighbour colliders; `walk-spawn.ts`; `walk-interact.ts` for seats), walker navigation (`npc-path.ts`, a grid with A*), the seats walkers can sit on, the end of a bed among them (`npc-seats.ts`), their needs (`npc-needs.ts`: hunger, energy and fun running down, what meets each, and the weighted pick of where to go) and the hand-off that makes the player and the walkers each other's obstacles (`npc-bodies.ts`: the walkers' boxes for the player's collision, the player's spot and seat for the walkers and the camera cones), how a door swings in EXPLORE (`door-swing.ts`: openness by distance, the eased angle, the side away from the walker), room types and scores for Statistics (`room-score.ts`), the photo mode switch and the photo's size and file name (`photo-mode.ts`), the catalogue's colour variants (`catalog-variants.ts`), the hard budget and the house's funds (`budget.ts`), the traced plan's placement by fit mode or calibration, with the two-point calibration maths (`floor-plan-fit.ts`), the one way lengths, areas, ages and money are written (`format.ts`: `formatMetres`, `formatSize` and `formatArea` in metres or feet and inches, `parseLength` for typed lengths such as `12'6"` or `12.5 ft`, the display-unit mirror the view store sets for strings written outside React, and `formatMoney` with its compact "$100M"), the Getting started card's five steps (`first-steps.ts`: progress derived from edits like achievements, never from loads, per-step tips, and the stored record of the card's state and a boolean per step), the shared-link tour's page phase (`tour-session.ts`: `touring`, `kept` or `none`, read from the hash on first use, so the editor's first render already knows it), the "reduce motion" query (`reduced-motion.ts`), the placement preview's maths (`placement-ghost.ts`), the in-app question queue and notices (`confirm-dialog.ts`, `editor-notices.ts`), the storage meter and one-file backup (`storage-meter.ts`, `backup.ts`), which floor undo lands on (`history-floor.ts`), the one table of seat heights (`seat-surface.ts`) and the one key guard (`isTypingTarget` in `walk-input.ts`), the render quality tiers (`render-quality.ts`), the stairwell holes a floor is cut with, shared by the 3D slab and the plans (`floor-holes.ts`), the first frame's hold while shaders compile (`shader-warmup.ts`), what a storey's contact-shadow map shows (`contact-shadow.ts`), the furniture's wood, fabric and leather detail images (`detail-patterns.ts`), the saved house's raw read and crash flag for the error screens, and `leaveCrashedTour`, which drops a share link from the address when a tour crashes so the reload opens the visitor's own house (`saved-house.ts`), keyboard selection on the scene (`item-cycle.ts`: the floor's items in plan order, rows from the top, each left to right, and the status line Tab announces), the touch buzz beside the sound cues (`haptics.ts`: a coarse pointer with `navigator.vibrate` only, never under reduced motion, a per-device switch, and the snap ticker that buzzes once as a dragged item meets a wall), and the plan exporters (`lib/plan-export/`: SVG, DXF, print to scale, loaded on click; `print-popup.ts` opens the print window inside the click, `print-scale.ts` holds the scale maths the editor needs up front). Since 1.35.0 also: the challenge briefs (`challenges.ts`: five lots with funds and goals read from the room scores, the spend and the storey count, the starting house, live progress and the `layout.challenge` repair), the walkers' clock (`npc-schedule.ts`: the 23:00 to 07:00 sleep window and the mealtime tilt of the needs), the fourth need and what each storey lacks (`npc-needs.ts`: hygiene, `householdLacks`), pushed-in chairs and bed places (`npc-seats.ts`), the room goals (`achievements.ts`, 19 achievements, four read from `furnishedRooms` in `room-score.ts`, which also gives the plan's stars line and the zone chip's hint), `E` on lamps (`walk-interact.ts`: `findInteractable`), EXPLORE's ambience (`ambience.ts`: rain by weather and indoors, footsteps by distance walked, a Web Audio graph on the shared context of `sounds.ts`) and the photo album (`photo-album.ts`: per-house JPEG copies in IndexedDB, loaded with `import()`). Since 1.36.0 also: the roof's shape (`roof-shape.ts`: peak height, pitch, the gable's ridge axis, the eave overhang and the party walls that rule out a north–south ridge, read by the roof, the dormers, the GLB, the street and the camera framing; `dormers.ts` swaps dormers across when the ridge turns and lists the ones a pitch can't take), fence, hedge and stepping-stone runs (`item-run.ts`: sections along a line, the end snap, corner insets, the lot a run stays in and `fitRun`, which leaves out what stands in the house and names a blocker), door and window types (`opening-style.ts`: single, double, sliding and arch, standard, tall and fixed, with leaf spans, the sliding door's walkable span and the arch head), what stands in a door's swing (`door-clearance.ts`: a soft warning for the plan and the popover, never a collision), the outer walls' outside finish (`facade.ts`: the facade's own pattern and colours over the inside finish, and the porch wall facing the street), and the stairwell guard rail (`stairwell-rail.ts`: runs along each hole, left open at the arrival and along walls, shared by the scene, the walker colliders, the plan and the exports). `geometry.ts` gained the partition faces that **Snap to walls** pulls to, and `plan-export/plan-geometry.ts` the double, sliding and archway symbols and outward swings. Almost all unit tests are here.
- **`three/`**: Three.js scene builders. No React. Furniture mesh builders live in `three/builders/builders-<category>.ts` and are registered in `three/furniture-builders.ts`. The people model (`people-model.ts`) and how each person is dressed (`people-outfits.ts`: the shared mannequin geometry is split into body regions, one material per region, with hair hung on the head bone). Also the room (with an upper storey's floor slab), walls, interior walls and openings, the reveals round doors and windows (`reveals.ts`), roof and dormers, terrain, entrance, neighbours, procedural CanvasTexture patterns and their relief (`surface-maps.ts`), furniture materials (`furniture-materials.ts`), contact shadows (`contact-shadow.ts`), the sky (`sky.ts`) and ground surfaces (`ground-surfaces.ts`), the door leaves the walkthrough swings and shuts again on the way out (`door-leaves.ts`), lighting, the night glow (`night-glow.ts`) and the mask that keeps indoor lamps indoors (`outdoor-lamps.ts`), weather, overlays, the frame budget the decorative loops share (`frame-budget.ts`), and the GLB building export. Since 1.35.0 `door-leaves.ts` swings each door for the nearest person on its storey, the player or a walker (`doorWalkersOf`), and `night-glow.ts` darkens the shades of lamps switched off in EXPLORE. Since 1.36.0 `door-leaves.ts` also turns both leaves of a double door, slides a sliding pane and keeps an outward door to its side; `stairwell-rail.ts` builds the rail (posts, handrail, bottom rail and balusters merged into one mesh per storey, hidden with the partitions); `roof.ts` builds at the pitch and ridge of `lib/roof-shape.ts`; `room-builder.ts`, `entrance.ts` and `reveals.ts` give the outside faces the facade; and `interior-walls.ts` draws a pattern on each face of a partition. The engine imports Three.js only through `three/three-runtime.ts`, which re-exports the named symbols the app uses so the bundler can drop the rest; to use a new symbol, add it there.
- **`hooks/`**: the React glue. The layout store and reducer, undo history, the scene lifecycle (`use-three-scene.ts`), the effects that rebuild scene pieces (`use-scene-effects.ts`), dragging in both views (`use-item-drag.ts`, fed by `use-canvas-2d-interaction.ts` in 2D), placement and the placement preview (`use-placement-ghost.ts`), keyboard shortcuts, the walkthrough, the walkers (`use-npcs.ts`, kept per storey by floor id and parked while their storey isn't drawn), photo mode (`use-photo-mode.ts`: `html[data-photo]`, the key guard and the 2× capture), the traced plan's calibration session (`plan-calibration.ts`: points, length, move), achievements, the Getting started session (`use-first-steps.ts`: steps done from edits, `markFirstStep` for the walk and the share, stored with the card's offered or dismissed state), the tour phase as React state (`use-tour-phase.ts`), persistence and import/export. Since 1.35.0 also: a challenge brief's start through the whole-house load path (`use-start-challenge.ts`), one house's album photos (`use-photo-album.ts`), and EXPLORE's rain and footsteps on the frame budget (`use-ambience.ts`). Since 1.36.0 `use-placement-ghost.ts` lays a run when a fence, hedge or stepping stone is dragged (each preview mesh built once and moved, by the drag fast-path rule), and `use-item-placement.ts` buys the run as one purchase in one dispatch, so it is one undo step.
- **`contexts/`**: `RoomEditorContext` (layout, actions, history, collisions, engine state), `EditorViewContext` (carries the view store), `SelectionContext` (single and multi-select), and `HeldEditorContexts` (freezes the editor and selection for the closed drawer so it doesn't re-render).
- **`panels/`**: presentational components. Among the newer ones: `welcome-banner.tsx` (the first-run start chooser: start empty, a template with its plan, or a random one), `first-steps-card.tsx` (the Getting started checklist, a thin occluding line on phones), `tour-banner.tsx` (the shared-link tour's HUD: the house's name, Walk through, Keep a copy, Build your own), `photo-bar.tsx` (the shutter: Take photo, Save to album, Album and Done, the one HUD photo mode leaves on screen), `photo-album.tsx` (the album above the shutter, loaded lazily), `challenge-chip.tsx` (a brief's live checklist under the house card, folded on phones, hidden on a walk, in a tour or under a tool's top chip), `variant-dots.tsx` (a tile's colour dots, or the one colour button on touch) and `plan-calibration-chip.tsx` (the chip that walks through a calibration). They read state through contexts and store selectors, not props; props are kept for one-off callbacks with side effects.
- **`canvas-2d/render.ts`**: the pure top-down renderer behind the 2D plan, the minimap, the printed blueprint and the thumbnails. `get2DViewTransform` and `canvasToWorld` are the only source of plan ↔ world coordinates: never work out the scale or offsets anywhere else.
- **`canvas-2d/plan-zoom.ts`**: the on-screen plan's own zoom and pan (pinch, wheel, a drag on empty floor, double tap back to the fit). It is view state, never layout state, so nothing is saved, undone or shared. It's held in world terms over the fit (`zoom` times the fit's scale, with a plan point at the canvas centre), so a sheet opening or a rotation that changes the fit keeps the same point in the middle. `zoomedTransform` applies it to the fit; the plan's paint, its overlays, the placement outline and the pointer all read that one transform. The minimap, blueprint and print never pass a zoom and keep the plain fit.

## The data model

`RoomLayout` is a **building**: it owns `floors[]`, the roof and dormers, the footprint (`width` × `height`, where `height` is the depth), the terrain, neighbours, frontage and entrance, the floor-plan image and its calibration (`floorPlanTransform`), the budget (`budget`: the hard budget switch, what selling back wrote off, and the house's funds), the challenge brief it is played under (`challenge`: an id and a start time), and a house `id`. Each `FloorLayout` owns its items, interior walls, zones, floor and wall finishes (since 1.36.0 with an optional `facade` for the outside faces), hidden walls and storey height. The roof carries an optional `pitch` and `ridge`, a door an optional `swingOut` and a door or window an optional `openingStyle`; each is left out when it is the default, so older saves load unchanged. Types are in `lib/types.ts`.

## State flow

All changes to the house go through actions on `hooks/layout-reducer.ts`:

```
panel / hook  →  action  →  layoutReducer  →  layoutStore  →  selectors re-render subscribers
                                                   │
                                                   ├→ use-history (snapshots for undo)
                                                   ├→ use-layout-persistence (autosave, restore points)
                                                   └→ use-scene-effects (rebuild what changed)
```

- **Item actions target the active floor** through the reducer's `withActiveFloor` helper. New item operations should follow the same pattern.
- **Undo is snapshot-based** at the layout level (`use-history.ts`, debounced, 50 entries), so any reducer action is undoable without extra code. Undo and redo go through the store's `restoreLayout`, which picks the floor (`lib/history-floor.ts`). A whole-house load calls `history.commitNow()` first, so a recent edit keeps its own step.
- **No-op actions return the same state object.** A refused or unchanged mutation must hand back its input, or it creates an undo entry and an autosave with nothing visible. `patchItem` treats a `null` patch as "refused".
- **Rules live in the reducer, not in callers.** Geometry changes refuse locked items, and wall-mounted items (doors, windows, cameras) are re-settled onto a wall after every move, align or rotate. A lock pins position, not existence: removal paths ignore locks.
- **Collision checks** go through `hasCollisions(item, items, width, depth, { keepOut, interiorWalls, … })`. The porch and stairwell keep-out come from `useFloorKeepOut`, and hung decor uses its mount band (`lib/mount-band.ts`).

## Stores

Fast-changing state sits in Zustand stores read through selectors, so a change re-renders only the components showing it:

- **`layoutStore`** (`hooks/use-layout-store.ts`) holds the layout and reuses `layoutReducer` unchanged. `use-layout-state.ts` is a thin adapter over it.
- **The editor view store** (`hooks/editor-view-store.ts`) holds view settings, the catalogue search, the game mode, the time auto-cycle and the length unit. The unit is a per-browser preference with its own storage key, never part of the house; geometry is always metres, and only what is shown follows it. Components read it with `useLengthUnit()` and pass it to the `format.ts` helpers. Its context carries only the store, so components select the fields they need (`useViewSettings('view2D')`) instead of the whole view. It also applies view invariants, such as zone drawing only existing on the 2D plan. Since 1.35.0 it also holds `lampsOff`, the lamps switched off with `E` in EXPLORE: session state, never part of the house, cleared when EXPLORE ends and on a whole-house load. The sound tile's three settings are `soundsEnabled` and `ambienceEnabled` (`nextSoundSetting` in `lib/view-options.ts`).
- **The save status** (saving, last saved, save error) has its own small store that only the header subscribes to.

`SidebarDrawer` and `BottomHud` are memoised and get stable callbacks through `useEvent`, so an edit to the house doesn't re-render ~70 catalogue tiles.

## Questions and refusals

Native `window.confirm`, `alert` and `prompt` freeze the render loop and the autosave, so the app doesn't use them. Both channels below are plain module-level queues, because many callers are hooks outside any provider or effects that run long after the click.

- **`askConfirm(options)`** (`lib/confirm-dialog.ts`) returns a promise of the answer; one host, `panels/confirm-dialog.tsx`, shows the oldest open question. The dialog traps focus, Enter presses the focused button, Escape cancels, and a short grace period stops the rest of the opening gesture from answering. `danger: true` starts focus on Cancel. Window key handlers check `confirmOpen()` and stand back. The answer takes time, so read current state again after it.
- **`notifyRefused(message, playCue)`** (`lib/editor-notices.ts`) plays the `refused` cue and shows an error notice, so no refusal is silent and none plays its cue twice. Don't add a second `playCue` at a call site. Components can use `hooks/use-refusal.ts`.
- **`notify(message, tone, options)`** shows a status notice, with an optional action button. **`notifyWithUndo`** adds an Undo that only runs while the state it was raised for is still on screen.

Under the hard budget, purchases go through `purchaseRefusal` and `refuseOverBudget`.

## Photo mode hides, it doesn't remove

Photo mode sets `html[data-photo]`, and CSS hides everything in the HUD but the 3D canvas and the shutter with `visibility: hidden`, so no box moves and the scene occluders keep their size. The projection shift that keeps the house clear of the HUD is dropped while it's on and put back after. A photo is one frame rendered at twice the pixel ratio and read with `toBlob` in the same task, so the renderer still runs without `preserveDrawingBuffer`. **Save to album** encodes the same capture to a JPEG copy and keeps it in IndexedDB (see [[Data safety|Data-safety]]); a save still running when photo mode ends stops, and its question is withdrawn. Escape is claimed by the open album first (`claimPhotoEscape` in `lib/photo-mode.ts`).

## EXPLORE never edits

EXPLORE is a game mode, not just the 3D walk, so gate edits on it rather than on the walkthrough being active: `useExploring()` (`hooks/use-exploring.ts`) for a single control, with `NOT_WHILE_EXPLORING` as its hint, and `EditLock` in `panels/sidebar-drawer.tsx` around a whole panel. A press on an item in EXPLORE selects it and arms no drag (`selectOnly` in `three/drag-handlers.ts`), as the 2D plan already did, and the orchestrator drops any drag that slips past.

## The shared-link tour

A `#layout=` hash opens the house read-only. `lib/tour-session.ts` reads the phase from the hash before the first render, so the editor starts in EXPLORE with `TourBanner` in place of the lot badge, header stats, bottom HUD and drawer, and without the start chooser or Getting started card. While touring nothing saves: no autosave, no flush on pagehide, no restore point, no cross-tab notice, and the visitor's own save isn't even read. **Keep a copy** goes through `saveOverStoredHouse` (`lib/persistence.ts`): the visitor's house, if it has work in it or can't be read, becomes a recovered copy first, then the toured house is saved; if either step fails, every entry of the saved house is put back and the action is refused. Only then does the ordinary whole-house load run (`snapshotBeforeReplace` where it fits, `history.commitNow()`, `applyLayout`, `markLayoutLoaded`), with hydration re-baselined so that load isn't an edit. **Build your own** hydrates the visitor's house, or a fresh lot.

## Responsive layout

The HUD has desktop, tablet and phone layouts. The media queries live in `lib/hud-layout.ts` and must match `app/globals.css`. Panels that cover the canvas carry `data-scene-occluder`; the camera framing (`lib/scene-insets.ts`) and the 2D plan fit (`lib/plan-view-fit.ts`) use those rectangles to place the house in the free space. The [design notes](https://github.com/ch-bas/threejs-sims-house-builder/blob/main/docs/design-notes.md) cover the details.

## Adding a furniture item

1. Add the catalogue entry to `FURNITURE_CATALOG` in `lib/constants.ts`.
2. Write a mesh builder in `three/builders/builders-<category>.ts` and register it in `three/furniture-builders.ts`.

In the builder, give parts a surface with `surfaceMaterial(ctx, colour, 'woodOiled' | 'fabric' | …)` (`three/furniture-materials.ts`), and pass `{ detailed: true }` only on `softBox` geometry, whose UVs are in metres. Use `softBox` with an `EDGE` radius rather than a plain box, and join static parts that share a material with `mergeParts` (both in `three/builder-utils.ts`).

Placement, dragging, collision, persistence, sharing and undo then work without further changes. Check it in 3D and on the 2D plan.

## A feature that changes the plan

The 2D plan, minimap, blueprint, SVG and DXF all draw from floor data and know nothing about the 3D-only build. A feature that changes the footprint or the usable floor must be drawn in all of them, or the plan misleads. Shared plan maths lives in `lib/plan-export/plan-geometry.ts`.

See also [[Rendering|Rendering]] and [[Data safety|Data-safety]].
