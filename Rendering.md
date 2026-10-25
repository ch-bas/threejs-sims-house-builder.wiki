# Rendering

The 3D view is plain Three.js driven from React hooks. `hooks/use-three-scene.ts` owns the renderer, camera, controls, animation loop, resize handling and drag lifecycle; `hooks/use-scene-effects.ts` holds the effects that rebuild parts of the scene when state changes. Builders in `three/` know nothing about React.

These are the rules that keep it fast and leak-free. Most bugs in this area come from breaking one of them.

## Render on demand

The animation loop only draws a frame when something asks for one: OrbitControls reporting movement, or a call to the `invalidate()` function that `useThreeScene` returns. An idle editor draws nothing.

- Anything that changes the scene outside React state (an animation, a loader callback, a texture arriving late) must call `invalidate()`, or the change won't appear until the next orbit.
- Loops that need continuous frames (walkthrough, walkers, the CCTV cone sweep, weather) invalidate their own frames, and only while they run.
- During the walkthrough the loop skips `OrbitControls.update()`, which would otherwise fight the pointer-lock camera.
- PNG capture renders a fresh frame synchronously before reading the canvas, so `preserveDrawingBuffer` stays off.

You can watch this with the `?debug` overlay (add `?debug` to the URL): the frame counter stands still when nothing moves. It also shows draw calls, triangles, and live geometries, textures and programs, which is the quickest way to spot a leak.

## The drag fast path

While an item is dragged, its meshes are moved directly and nothing is dispatched; one state update happens on release, so each drag is one undo entry. Collision feedback stays live through a tint on the dragged group. Don't add per-mousemove dispatches or scene rebuilds. If the furniture changes under a drag (another tab's save, the people model loading), the drag aborts without committing.

## Rebuild only what changed

- **Narrow effect keys.** Key rebuild effects on the fields they actually read, not on whole objects. `layout.floors`, `layout.roof` and `layout.terrain` get a new identity on unrelated edits, so an effect keyed on them rebuilds meshes and the shadow map for nothing. The furniture effect's keys come from `lib/furniture-scene.ts`; labels and the Wi-Fi/vision overlays key on `lib/overlay-keys.ts`.
- **Per-item furniture diff.** The furniture effect keeps one group per item and storey and compares each item's build key (everything its builder reads, plus tint and ghosting). A move, turn, mirror or lock re-places the existing group; only items whose build key changed are disposed and rebuilt.
- **Show or hide before you rebuild.** The roof is built while visible and kept, hidden, when you go below the top storey, so a floor switch flips visibility instead of rebuilding every dormer.

## Disposal

Every path that removes something from the scene must free its GPU resources through the helpers in `three/builder-utils.ts`: `disposeObject` and `removeAndDispose` (geometries, materials, textures, shadow maps), and `disposeScene` when the editor unmounts. Skipping them leaks GPU memory on every rebuild.

- Procedural textures (wall and floor patterns) are cached in an LRU (`three/texture-lru.ts`) that disposes what it evicts.
- Placed and walking people share the cached `people.glb` geometry. It's marked with `markSharedGeometry` (a WeakSet that `disposeObject` skips) and released when the editor unmounts. Outfits don't copy it: at load its triangles are sorted into body regions, and each person draws a view of the same index and attributes with one material per run of same-coloured regions (at most five draws per mesh). Hair is built once and hung on each clone's head bone. Don't mutate a person's geometry.
- Clone rigged people with `SkeletonUtils.clone`, never plain `.clone()`: a plain clone shares the live skeleton and breaks anything that serialises the graph, such as the GLB export.

## Lighting and shadows

- **Pipeline**: ACES tone mapping, sRGB output, pixel ratio capped at 2 (1.5 on phones), PCF shadows softened by the sun's `shadow.radius`, and image-based lighting from a PMREM-filtered `RoomEnvironment`. The time of day drives the sun, sky, hemisphere, ambient and environment intensities, fading through dusk so nights are dark.
- **Shadows**: one 2048² sun shadow map. Its camera is fitted to a box around every shadow caster (house, roof, trees, street) in `lib/sun-shadow.ts`. `shadowMap.autoUpdate` is off: the map is refreshed only when a caster moves. Weather particles never cast shadows.
- **Lamps share a fixed pool of eight point lights** (`planLampPool` in `lib/night-lights.ts`, applied in `use-scene-effects.ts`). They're given to the lamps nearest the viewer (the orbit target, or the walker) on the storeys being drawn. The pool is only in the scene while a lamp is lit, and its shaders compile in the hours before dusk. **Never add a light per item**: every point light costs every lit fragment even at intensity 0, and changing the number of lights recompiles every shader.
- The WebGL context is restored automatically if the GPU drops it.

## Walls and the walkthrough

The walkthrough is its own wall-display mode: every wall and the roof are up, lower storeys get a ceiling and stairwells are lined. Effects read the derived `wallDisplay` and `ghostOtherFloors` (via `sceneWallDisplay` in `lib/walkthrough-view.ts`), never `view.wallDisplay` directly.

## Coplanar faces

A mesh that sits against a wall, the ground or the plinth needs a small gap, or it z-fights. Use the existing constants: `BASEBOARD_WALL_GAP` (`three/baseboard.ts`), `EARTH_WALL_GAP` (`three/terrain.ts`), `PARTY_WALL_GAP` (`lib/street-row.ts`).

## Scenery

The lot's grass tufts, shrubs, flowers, road dashes and stepping stones are `InstancedMesh`es, static meshes bake their matrices once, and the perimeter trees are merged into one mesh per kind and part. Keep high-count decoration instanced or merged.

## Checking your change

Unit tests can't see any of this. Run the app, look at it in 3D and 2D, check the `?debug` counters before and after (geometries and textures should return to the same numbers after a rebuild), and confirm undo still works. See [[Development and testing|Development-and-testing]].
