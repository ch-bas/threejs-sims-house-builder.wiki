# Development and testing

## Setting up

You need Node.js 22 or newer (the jsdom test environment needs it; CI uses 22) and npm.

```bash
git clone https://github.com/ch-bas/threejs-sims-house-builder.git
cd threejs-sims-house-builder
npm install
npm run dev
```

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Dev server at <http://localhost:3000> (Next moves to 3001 if 3000 is taken). |
| `npm run build` | Production build. The app is a static export, so the output is plain files in `out/`. |
| `npm run typecheck` | `tsc --noEmit`. |
| `npm run lint` | ESLint over `app/`, `components/` and `lib/`. |
| `npm run test` | The Vitest unit suite, once. |
| `npm run test:watch` | Vitest in watch mode. |

To try a production build locally, serve the `out/` folder with any static file server (for example `npx serve out`). `next start` doesn't serve a static export. Setting `GITHUB_PAGES=true` during the build adds the `/threejs-sims-house-builder` base path used on GitHub Pages.

## The CI gates

`.github/workflows/ci.yml` runs on every pull request and every push to `main`:

1. `npm ci`
2. `npx tsc --noEmit`
3. `npm run lint -- --max-warnings=0`
4. `npm run test`
5. `npm run build`

Branch protection on `main` requires this check, so every change lands through a pull request. Run the same three locally before pushing:

```bash
npm run typecheck && npm run lint -- --max-warnings=0 && npm run test
```

## Code conventions

- **TypeScript is strict**, with no `any`, plus `exactOptionalPropertyTypes` and `verbatimModuleSyntax`. Pass an optional field through with a conditional spread (`...(x.terrain ? { terrain: x.terrain } : {})`) rather than `terrain: x.terrain`. Where `undefined` genuinely means "clear", say so in the input type rather than casting at the call site. In tests, leave a key out instead of setting it to `undefined`.
- **Lint is type-aware**: unhandled promises, non-exhaustive `switch`es over unions (a `default:` counts) and value imports of types all fail CI.
- **Imports** are alphabetised (`import/order`, no blank lines between groups). `no-console` allows only `console.warn` and `console.error`.
- **Layers**: pure logic in `lib/`, Three.js in `three/`, React glue in `hooks/`, UI in `panels/`. See [[Architecture|Architecture]].
- Don't add runtime dependencies without opening an issue first.

## Unit tests

Tests are Vitest files next to the code they test (`geometry.ts` → `geometry.test.ts`). The default environment is Node, which suits the pure `lib/` code most tests cover. React and DOM suites (mostly named `*.react.test.ts(x)`) opt into jsdom with a comment on their first line:

```ts
// @vitest-environment jsdom
```

What's well covered: the reducer (including locks, no-ops and caps), geometry and collision, snapping, the schema and repairs, persistence and restore points, the share codec, the plan exporters (the DXF test includes a structural validator), the 2D renderer's maths, and the stores.

What unit tests can't tell you: whether the layout looks right, whether a drag feels right, or whether the scene renders. For that, run the app.

## Checking a change in the browser

For any UI or scene change:

- Try it in **3D and on the 2D plan**, and check **undo and redo**.
- Check a **phone-sized** window (the browser's device toolbar is fine) if the HUD is involved.
- Watch the **`?debug`** counters (add `?debug` to the URL) before and after: geometries and textures should come back to the same numbers after a rebuild, and the frame count should stand still when nothing moves. See [[Rendering|Rendering]].

### Scripted checks with Playwright

Playwright isn't a project dependency; install it in your checkout when you need it (`npm install --no-save playwright`, then `npx playwright install chromium`). A useful pattern is to seed a house into local storage before the page loads, then drive the UI:

```js
import { chromium } from 'playwright';

const layout = { /* a RoomLayout: name, width, height, floors[], roof, … */ };
const browser = await chromium.launch({
  // A real GPU instead of software rendering (macOS shown).
  args: ['--use-angle=metal', '--enable-gpu', '--ignore-gpu-blocklist'],
});
const page = await browser.newPage({ viewport: { width: 1280, height: 800 } });

// Seed once per session, so a reload keeps whatever the app saved since.
await page.addInitScript((json) => {
  if (sessionStorage.getItem('seeded')) return;
  sessionStorage.setItem('seeded', '1');
  localStorage.setItem('standalone-room-organizer-layout', json);
}, JSON.stringify(layout));

await page.goto('http://localhost:3000/');
await page.getByRole('button', { name: /let's build/i }).click(); // first-run welcome
await page.waitForSelector('canvas:not(.hidden)');                // engine ready
await page.keyboard.press('2');                                   // 2D plan
await page.screenshot({ path: 'plan.png' });
await browser.close();
```

Tips:

- After an edit, wait at least 1.5 s (the autosave debounce) before reading `localStorage`.
- Accept `window.confirm` prompts with `page.on('dialog', (d) => d.accept())`.
- Mobile layouts: use a Playwright device such as `devices['iPhone 13']` and `tap()` rather than `click()`.
- You can simulate a lost GPU with the `WEBGL_lose_context` extension, and a stale deploy by routing a `/_next/static/chunks/` request to a 404.

Headless browsers have limits: they can't take pointer lock (the walkthrough stops at "Click again to look around"), modifier-click multi-select is unreliable to script, and software rendering says nothing about real shadow quality or frame rates. Check those by hand in a real browser.

## Pull requests

The PR template asks for a description, screenshots for visual changes, how to test, and a short checklist (typecheck, Chrome and Safari, no new console warnings, placement/drag/undo/save still work, mobile checked for UI changes). Write one closing keyword per issue on its own line (`Closes #12` and `Closes #34`); a comma-separated list closes only the first.

Also see the repository's [CONTRIBUTING.md](https://github.com/ch-bas/threejs-sims-house-builder/blob/main/CONTRIBUTING.md) and [[Releasing|Releasing]].
