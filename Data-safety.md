# Data safety

People's houses live only in their browser, so the code treats every write as something that might fail and every read as something that might be broken, old or hostile. The user-facing side is described in [[Saving, sharing and history|Saving-sharing-and-history]]; this page is the developer's view.

## Schema migration and repair

Anything that brings layout data in from outside (the autosave, a JSON import, a dropped or launched file, the library, the paste-board, a share URL, another tab's save) must go through `parseStoredLayout` in `lib/schema.ts`. Never `JSON.parse` straight into a `RoomLayout`.

`parseStoredLayout`:

- upgrades legacy single-floor saves into a one-floor building, and accepts retired fields so old saves still load;
- **repairs rather than rejects**: names, ids and colours are trimmed, far-away items are pulled in, Wi-Fi and camera ranges are capped at 1 km (`MAX_RANGE_M`), over-full floors are cut down to the caps (`MAX_ITEMS_PER_FLOOR`, `MAX_INTERIOR_WALLS_PER_FLOOR`, `MAX_ROOM_DIMENSION`), always keeping the porch door and wall, duplicate ids are fixed, and the optional hard-budget field (`layout.budget`) is repaired by `repairHardBudget` in `lib/budget.ts`, with a write-off that isn't a sane amount clamped; since 1.38.0 also garden surfaces (`layout.grounds`, `repairGrounds` in `lib/grounds.ts`: a known kind, a sane rectangle, at most 32, a surface the house now covers kept but not drawn), pinned dimensions (`floor.dimensions`: well-formed pins with ids of their own, at most 100 a storey, numbers in range; a bad one is dropped, never the house) and the traced plan's `floorPlanMode` (`drawing` or `underlay`; missing means `drawing`, so older traced houses load unchanged);
- returns `null` only for data that isn't a house at all.

Saved sets get the same treatment: `parseCustomSet` repairs a set with a negative price or other bad values, so it can't fake the budget. Item types are looked up in type-keyed tables with `Object.hasOwn`, because a crafted type such as "constructor" once crashed the editor.

Size is checked before parsing: a share hash longer than 64 KB is refused before a byte is inflated (`MAX_SHARE_HASH_LENGTH` in `lib/share.ts`; links the app makes stay under 12,000 characters), and a JSON file over 8 MB is refused before it's read (`MAX_LAYOUT_JSON_BYTES`). A link that won't open says why: `readShareHash` returns `too-large`, `newer-version` or `unreadable`, and `shareFailureMessage` words it.

A share link never touches the visitor's house. Since 1.34.0 it opens as a read-only tour (`lib/tour-session.ts`): `use-layout-persistence.ts` doesn't read the local save, autosave and the pagehide flush are off, and no restore point is taken. The hash stays, so a reload tours again. **Keep a copy** (`saveOverStoredHouse` in `lib/persistence.ts`) first copies a stored house with work in it, or one that can't be read, aside as a recovered copy, which no save evicts, then saves the toured house over it; if either write fails, every entry of the saved house is put back and the action is refused, leaving the tour and the hash as they were. A crash during a tour drops the link (`leaveCrashedTour` in `lib/saved-house.ts`), so the reload opens the visitor's own house, and the error screens never offer Start fresh then.

## Storage

All `localStorage` access goes through `lib/safe-storage.ts`, which never throws (some browsers throw on any access when storage is blocked). Failures are classified by `lib/storage-errors.ts` as quota, blocked or unknown, and the header shows the matching message.

The keys, all prefixed `standalone-room-organizer-`:

| Key | Holds |
| --- | --- |
| `layout` | The autosaved house |
| `layout-recovery-<savedAt>-<random>` | Recovered copies of saves that failed to load (two kept) |
| `layout-versions`, `layout-versions-meta` | The restore-point ring |
| `layout-versions-kept` | Kept versions (five at most, about 512 KB) |
| `layout-pasteboard` | Received houses (30 kept) |
| `library:_index`, `library:<slug>`, `library:u_<name>` | Saved layouts. A name that doesn't reduce to its own ASCII slug gets a Unicode slot under `u_`; older slots still load |
| `custom-sets` | User furniture sets |
| `achievements`, `recent-colors`, `sidebar-tab`, `welcome-dismissed` | Small preferences |
| `first-steps` | The Getting started card: offered or dismissed, and a boolean per step |
| `saved-by` | The app version that last saved the house (`lib/saved-by.ts`) |
| `storage-care` | The browser's answer to `persist()`, when it last said no, when the last backup was written, the days with edits since, when the backup reminder last showed and whether it's turned off (`lib/backup-reminder.ts`) |
| `seen-version` | The last app version this browser opened (`lib/app-version.ts`) |
| `app-mode` | Game or Home builder, and game mode's "show every tool" (`lib/career/app-mode.ts`, since 2.1.0). Absent for a player from before the choice, who is in Home builder |
| `layout-mode` | Which mode the main save belongs to: the stamp `lib/career/mode-guard.ts` checks before a save |
| `mode-house-home`, `mode-house-game` | The parked house of the mode not on screen (`lib/career/mode-houses.ts`) |
| `career` | The architect career: earnings, reputation, finished commissions (newest 200), the active commission and the daily streak (`lib/career/career-store.ts`) |

`saved-by`, `storage-care` and `seen-version` describe this browser, not the houses, so backups don't carry them.

The length unit (`length-unit`, `metric` or `imperial`) is a per-browser preference stored without the prefix; it's never part of the house.

`lib/storage-meter.ts` sorts every key into a tenant for **Manage → Storage & backup**. `other` is whatever another project wrote: GitHub Pages serves many projects from one origin, and they share the quota.

The meter re-measures when something in this tab changes what it counts. Restore points and custom sets already published a change signal; since 1.31.0 `lib/library.ts` does too (`subscribeLibrary`), after every library save and delete, so a layout saved in Saved Layouts shows in the meter straight away. A backup restore writes many library entries, so it wraps them in `batchLibraryChanges` and the meter measures once at the end. A new writer whose size the meter shows should publish the same kind of signal.

### Eviction order

**Restore points are the lowest-priority tenant.** The main save, the library, the paste-board and custom sets all write through `setItemEvictingSnapshots` (`lib/version-history.ts`), which on a quota error drops restore points oldest-first and retries. Never add a writer that can fill the quota without yielding the same way.

**Kept versions sit above restore points and below the open house.** They live in their own key, which the ring never evicts, and the library, the paste-board, sets and backups never evict them either. Their own writes evict nothing: a keep from the ring takes the room of the ring copy it replaces, a keep or unpin that fails puts the bytes it changed back exactly, and a keep is refused when it would leave the open house too little room to grow (`keepRoomShortfall`, the same headroom rule as the library). Only the open house's own save passes `setItemEvictingSnapshots(..., { evictKept: true })`: once the ring is empty, kept versions go too, oldest kept first, each named in a notice ("A kept version, “…”, was removed so your house could be saved."). If the save still fails, they're put back, since nothing was gained for them.

**The career yields like a house.** `saveCareer` writes through `setItemEvictingSnapshots`, so restore points give way to it, but the open house's save never does, and a career write is refused when it would leave the autosave too little room. Nothing in a tour writes it. A forged record is refused value by value (reputation per star, pay past the ceilings), and a commission id is paid once (`hasFinishedId`), so a copy of a house or a brief started again can't be paid twice. `finishCommission` saves the finished house as its own library entry and then the pay: both or neither.

Recovered copies outrank restore points. If a recovery copy still can't be written, autosave stays suspended, so the unreadable save is never overwritten by the fallback house.

The open house outranks the library. `saveNamedLayout` refuses a copy that would leave autosave too little room to grow (`autosaveHeadroom`), with the reason `'autosave-room'`. That check evicts nothing; the save itself may. A save that adds nothing is never refused for room.

### The saved-by stamp

With the offline cache (below), a tab can run an older build after a newer one has saved. The older schema would drop fields it doesn't know, and its autosave would make that permanent. So every main save also writes `standalone-room-organizer-saved-by` with the build's version (`NEXT_PUBLIC_APP_VERSION`, stamped from `package.json` by `next.config.mjs`). `saveLayout` refuses with the reason `'newer'` when the stamp names a newer version than the running build, and the first such refusal of a session asks through `askConfirm`: **Save here anyway** (`chooseSaveHere`, which lets saves through for the rest of the session and saves at once) or **Not now**. The header then shows "Not saved — a newer version saved this house" with the same button. It is never a permanent block: a stamp can be newer for no good reason (a reverted release), so the user can always keep working. Library entries record their own saver, and loading one written by a newer version adds a note (`newerLibraryNote`). Builds without a version (tests) stamp and check nothing.

### Asking the browser to keep the storage

`localStorage` is best-effort: a browser may clear it under storage pressure unless the site is marked persistent, and Safari clears it after a week without a visit. `hooks/use-storage-persist.ts` calls `navigator.storage.persist()` after the first real edit of a session, never on a whole-house load, so opening a link or a template asks nothing. The answer goes into `storage-care` (`lib/backup-reminder.ts`). A yes is final. After a no, Chromium and Safari, which answer silently from their own heuristics, are asked again in the next session with an edit; Firefox, which shows a prompt, waits a week (`PERSIST_ASK_AGAIN_MS`). **Storage & backup** reads `navigator.storage.persisted()` for its "Kept by the browser" or "May be cleared by the browser" line, and `storage-care`'s `lastBackupAt` (written by **Back up all**) for "Last backup". 

### The backup reminder

Since 1.39.0 `hooks/use-backup-reminder.ts` shows the rule in `lib/backup-reminder.ts`. Every real edit (not a whole-house load, not in a tour) records its local day in `editDays`; four seconds after an edit, once per tab per day, `backupReminderDue` decides: with no backup, edits on three separate days (`BACKUP_FIRST_AFTER_DAYS`); with one, older than 14 days (`BACKUP_STALE_AFTER_MS`) with edits since; never more often than every seven days (`remindedAt`), never in EXPLORE, and never once `remindersOff` is set (**Remind me to back up** in Storage & backup). A reminder time ahead of the clock counts as long ago, so a clock set back can't silence it for good. It waits out photo mode, the open drawer and any modal, and shows again once if it timed out under one. It is an ordinary notice in its own slot (`backup-reminder`) whose **Back up** button calls the same `backUpFromClick` as **Back up all**; `recordBackup` clears `editDays` only once a complete file was handed to the browser. On iOS and iPadOS Safari outside the home-screen app (`homeScreenKeepsHouses`, an iPad read as a Mac with touch points), the message adds Add to Home Screen, since Safari clears a site's storage after seven days without a visit.

### When saves happen

Autosave is debounced, but `use-layout-persistence.ts` also flushes on `pagehide`, on unmount and when the page turns `hidden`: mobile browsers discard a background tab without firing `pagehide`. `pagehide` forces a restore point; `hidden` stays within the cadence, so switching tabs after every edit can't push older points out of the ring.

A crash must not save the house that caused it. The error screens call `noteEditorCrashed()` while they render, so the unmount flush writes the last settled layout instead of the one on screen.

## Restore points

The ring (`lib/version-history.ts`) keeps at most ten points within a size budget of about 512 KB:

- **Cadence**: at most one every five minutes of editing, per house, plus a forced one on `pagehide`.
- **Before replacement**: every whole-layout replacement calls `snapshotBeforeReplace(outgoing)` (`lib/restore-point.ts`) first: share link, template, saved layout, received house, History restore, JSON import, cross-tab adopt. Undo, redo and in-place edits don't. A new "load something over the current house" path must do the same, and should ask through `confirmReplace`, which only asks when the current house holds work. It resolves asynchronously, so read the current layout again after the answer.
- **No floor-plan images.** A data URL alone can be megabytes, so restore points never carry `floorPlanImage`. Since 1.39.0 a point records the image's ref (`floorPlanRef`) when the image is in the image store (below), and a restore fetches it back; a ref that can't be read now is kept unless the image is gone for good. Without a ref (older points), the History panel re-attaches the current image only when its `floorPlanFingerprint` matches the one the point was taken with.
- **Stable ids.** Entries are looked up by an `id` written once, never by `savedAt`, which may be clamped after a clock change.
- **Deduplication.** An unchanged design doesn't use up a slot.

## The photo album (IndexedDB)

Since 1.35.0 the photo album (`lib/photo-album.ts`, loaded with `import()` as photo mode opens) is the app's first use of IndexedDB: a database named `standalone-room-organizer-album` with one `photos` store, indexed by `houseId`. It is a separate tenant with its own quota and never goes near `localStorage`, the restore points or the backup.

- **Per house, capped.** Photos are keyed by `layout.id`, so copies of a house share an album. At 30 photos (`ALBUM_CAP`) a save asks before the oldest go, writes the new photo first and only then removes the old ones, so a full disk loses nothing; another tab's save in between is caught by re-reading.
- **Plain bytes.** Records hold an `ArrayBuffer` (a JPEG copy of at most 2048 px) and a data-URL thumbnail, never a Blob: Safari's private windows open IndexedDB but refuse to store Blobs. Records this version can't read are skipped (`isAlbumPhoto`).
- **Fallbacks.** Where the database won't open, the album runs in memory for the session (`session`), or `blocked` when a newer version of the page holds the database in another tab; the album says so. A failure other than the quota moves it to memory for the rest of the session; a full quota reports "No room left to keep it".
- **Several tabs.** Saves and deletes are announced on a `BroadcastChannel`, so every open album stays current. A connection closed by another tab's upgrade is reopened once.
- **Not in backups.** The backup file, JSON exports, share links and restore points don't carry photos, and the storage meter doesn't count them. Clearing the site's data deletes the album; the user docs tell people to download photos they want to keep.

## Floor-plan images (IndexedDB)

Since 1.39.0 the traced plan's data URL is also kept in IndexedDB (`lib/plan-image-store.ts`, database `standalone-room-organizer-plan-images`, loaded with `import()` the first time a house has an image to store or a ref to resolve), keyed by `sha256-<hex>` of its text. `lib/plan-image-ref.ts` is the light half every save needs at once.

- **The house in memory always holds the image.** Only stored copies may carry `floorPlanImageRef` in its place, so drawing, exports and comparisons don't change. The schema validates the ref's shape; share links strip both fields.
- **A ref only for a confirmed image.** A save may name an image by ref only once this tab has put it, read it back and matched the hash (`storedPlanImageRef`); a record that doesn't hash to its key reads as missing.
- **Only on persistent storage.** Chromium can evict IndexedDB under storage pressure while `localStorage` survives, and a ref without its image is a lost image. So `compactPlanImage` names by ref only when `navigator.storage.persisted()` is true; elsewhere the save stays inline unless inline won't fit at all (`saveLayout` retries by ref on a quota error, before kept versions give way; `saveNamedLayout` does the same against the autosave headroom). `compactStoredHouse` migrates an existing inline save once its image is confirmed and storage is persistent, and stamps saved-by.
- **Loading.** A saved house that names a ref opens behind a placeholder while the image is fetched, for up to `PLAN_IMAGE_WAIT_MS` (5 s); meanwhile `setOpeningHouse` makes the replace question and the restore point about the saved house, not the placeholder. If the image can't be had, the house opens with the ref kept (so the next save still names it) and Room Settings shows `planImageProblemText`: `unreadable` (try again) or `gone` (restore a backup or upload again).
- **Files stand alone.** JSON export, the backup (`inlineBackupPlanImages`) and a recovered copy's download (`downloadStoredHouse`) put the image back in. A backup that still names a ref after that says so (`PLAN_IMAGES_NOT_IN_BACKUP`) and isn't recorded as a backup. A restore stores the backup's images first, so restored library copies can name them.
- **One per storey (since 2.1.0).** The ground floor's plan stays on the house (`RoomLayout.floorPlanImage` and its fields), where every older save has it, so an old save loads as stored and an older build still opens the ground floor's; every other storey's sits on its own `FloorLayout` under the same field names. `lib/storey-plans.ts` is the only way in (`storeyPlan`, `withStoreyPlan`), and a reorder or removal moves each plan with its storey (`plansFollowFloors`). Saves, the library and backups compact, store and inline every storey's image; restore points name the upper storeys' images by fingerprint and ref in their header; share links and received houses drop them all.
- **Never deleted.** Library copies, recovered copies, restore points, the parked mode house, other tabs and older builds may still name an image, and an older tab's undo can name one again, so the store never removes one, not even one nothing seems to name.
- **No store, no change.** Where IndexedDB can't be used (some private windows, blocked storage, a newer page holding the database, no `crypto.subtle`), nothing is stored and every save stays inline.
- **Older builds.** A build before 1.39.0 doesn't know the ref and opens the house without its plan; since a compacted save is stamped by the newer build, the saved-by check makes the older one ask before saving over it.

## The offline cache is not your houses

Since 1.37.0 a service worker (`out/sw.js`, written by `scripts/build-sw.mjs`, registered by `lib/service-worker.ts` after the first frame of a production build) lets the app open offline. It caches only the app's own files: the page, the manifest and icons, and everything under `_next/static/`. It never touches `localStorage`, IndexedDB, the houses, the restore points or the backups, and clearing its caches loses no work. Conversely, clearing the site's data clears the houses as well as the cache, so the user docs keep pointing at **Back up all**.

- **Integrity.** GitHub Pages serves every project site of an account from one origin, and the Cache API is per origin, so a sibling site could write into these caches. The worker carries a SHA-256 for every precached file, checks each one at install (copies carried forward from an older cache included) and again before serving it, and builds the content type from the file name, not from the cache. A mismatch deletes the entry and goes to the network; offline, the worker answers with its own script-free "Couldn’t open offline" page.
- **What it answers.** Hashed files (`_next/static/{chunks,css,media}`) cache first; the page and the other precached files network first, so online the page is always the deployed one. Anything else isn't touched. Cache names are `pc-shell:<scope path>:<hash of the worker>`, and `activate` deletes only this site's older caches.
- **Updates.** A new worker waits while an old one controls a page. A reload of the only tab hands over: the page tells the old worker it is leaving, and the new one takes over for that navigation. With several tabs open, an older build can keep running, which is what the saved-by stamp above is for. Since 1.39.0 the page offers the hand-over itself (`hooks/use-update-prompt.ts`): once a newer worker waits, a notice "A new version is ready" with **Reload**; once another tab's update put a newer worker in charge of this older page, "This tab is on an older version". It is raised only when calm (no drag or wall gesture, no modal or confirm, no focused text field, not in EXPLORE, photo mode, the walk, a held placement ghost, a wall draft or zone or ground drawing), re-offered after 30 minutes in a visible tab, three times at most. **Reload** flushes the autosave first (`applyUpdate`): if the save fails, or a newer version saved the house, it refuses with a notice and doesn't reload. A long-lived tab checks for a new build when it becomes visible, at most once an hour (`UPDATE_CHECK_MS`).
- **Kill switch.** Building with `NEXT_PUBLIC_SERVICE_WORKER=off` (or `false`, or `0`) writes a worker that deletes this site's caches, unregisters itself and reloads its pages; CI takes the value from the repository variable `SERVICE_WORKER`. See [[Releasing|Releasing]]. In development the page removes any worker an earlier `npm start` left on the same origin.

## Backups

`lib/backup.ts` writes one versioned file (`format: 'house-builder-backup'`, `BACKUP_VERSION`) holding the open house, library, restore points, kept versions, recovery copies, received houses, custom sets and an explicit list of settings keys (`BACKUP_SETTINGS_KEYS`). Kept versions are a part of their own (`keptVersions`); a file written before 1.37.0 lacks it and reads as having none, and an older editor ignores it.

- **Validated whole first.** `parseBackup` checks the entire file before anything is written, and every house goes through `parseStoredLayout`. A file from a newer version is refused.
- **Add-only.** `restoreBackup` never replaces or deletes a house, set or setting. A library name that's taken becomes "name (backup)", a house already held is skipped, the backup's open house goes to the library, and a setting is written only where none is stored. It never writes the main save.
- **Restore order.** Library first; then kept versions (before restore points, so a point the file keeps comes back kept, not into the ring), within the kept caps and the autosave headroom rule; received houses, sets, settings and restore points fill what their caps leave; recovery copies come last, into free room only, so they can't take room anything else needs.
- **One path in.** The **Restore…** button and a backup file dropped on the page both go through `offerBackupRestore` (`lib/backup-file.ts`): the question, the add-only restore and the notice.
- **Only known keys.** A crafted file can't plant arbitrary keys or reach another site's data.
- **Images included.** Since 1.39.0 stored floor-plan images are put back into the file (`inlineBackupPlanImages`), so a backup never depends on this browser's IndexedDB; see Floor-plan images above.
- **Report honestly.** `describeRestore` says only what happened: what was added, what wasn't and why, and how many older restore points gave way.
- **The career and the modes' houses (since 2.1.0).** The file carries `career` (validated whole by `parseCareer`) and `modeHouses` (each mode's parked house, through `parseStoredLayout`). The restore stays add-only: `mergeCareer` gives a browser without a career the file's, and otherwise adds the finished commissions it lacks with their pay and reputation, counting only entries that stay in the capped history, so a second restore of the same file changes nothing. A mode house goes into its parked slot only when that mode isn't shown and has none; otherwise it's filed in the library (unless it's already there or untouched). `app-mode` is among the settings, written only where none is stored.

### Replace restore

Since 2.1.0 **Replace…** (`offerBackupReplace` in `lib/backup-file.ts`, the plan in `lib/backup-replace.ts`) makes the library, the received houses, the custom sets and the settings match a backup exactly, as a plan and then a commit:

1. `planReplace` works out every write and every delete up front, from the stored keys themselves, so index entries the library can't list and house blobs no entry names are in the plan too, and counted for the question.
2. Before anything changes, the caller keeps a **safety copy** of every value the plan overwrites or deletes (`recoveryRecordFor`) in IndexedDB (`lib/replace-recovery.ts`, database `standalone-room-organizer-replace-recovery`), written with strict durability and read back. In `localStorage` it would take the very room the restore needs. Without a working store there is no Replace.
3. `commitPlan` checks storage still holds what was planned (else `changed`), applies the plan with plain writes, never `setItemEvictingSnapshots`, and stops at the first refused write and puts every key it touched back, byte for byte. A plan that would leave the autosave too little room is refused (`autosave-room`).

Out of its reach: the open house, restore points, kept versions, recovery copies, the career, the mode (`REPLACE_SETTINGS_KEYS` is `BACKUP_SETTINGS_KEYS` without `app-mode`), the save's mode stamp and the parked mode houses, because the mode follows the house on screen. What the file holds of those is named in the question as left out. **Undo replace** puts the newest safety copy back through the same plan and commit, after taking a safety copy of what is there now, so a put-back can be undone too; the three newest copies whose restore ran are kept, and whether one ran is decided on read (`copyRan`).

## House ids

Every new house is called "My Home", so names can't tell houses apart. The store gives any layout without one a random `layout.id` (`withHouseId` in `lib/ids.ts`), in `applyLayout` and in the initial state. The id survives edits, undo, saves, library saves, exports and share links.

- Restore-point cadence and deduplication compare ids, falling back to the name only when neither side has one (data from before ids existed).
- Copies of a house share an id, so content decisions (such as re-attaching a floor-plan image) use `floorPlanFingerprint`, not the id.

## Recovery

- If the stored blob exists but fails to load, it's copied to a dated recovery key before the fallback layout's autosave can overwrite it. Untouched houses are never kept, and copies are deduplicated by content (ignoring the id). The History panel lists them with Restore, Download and Delete (`panels/recovery-entry.tsx`).
- A shared link that fails to apply falls back to the local save, not to the default layout.
- The error boundary (`app/error.tsx`) offers Reload first. Only if the crash recurs straight after a reload does it offer "Start fresh, keep a copy", which moves the save aside as a recovered copy.
- A crash never saves the house that caused it: see When saves happen above.
- A JavaScript chunk that 404s or hangs (stale HTML after a deploy) triggers one automatic reload per ten minutes, guarded by a `sessionStorage` stamp shared between the head script in `app/layout.tsx` and `lib/chunk-reload.ts`. If it keeps failing, the page stops on "Couldn't load the app" instead of looping.

## Game and Home builder: one house each

Since 2.1.0 each mode keeps its own house (`lib/career/mode-houses.ts`). The main save holds the shown mode's house and is stamped with that mode (`layout-mode`); the other mode's house waits in `mode-house-<mode>`. A switch (`commitModeSwitch`) is one transaction, all written before the screen changes: the outgoing house is parked, the stamp turns, the incoming house becomes the main save, then the mode is stored. Any refused write rolls back what was written, so the mode and both houses stay as they were. `reconcileModeSave` runs before the saved house opens and finishes or undoes a switch that was interrupted (a stamp that disagrees with the mode means it didn't finish). Nothing deletes a house unless the same content is stored elsewhere; an unreadable parked house is kept as a recovered copy before its slot is reused.

In React (`useSwitchAppMode` in `hooks/use-app-mode.ts`) a switch flushes a pending save first, takes a restore point of the outgoing house and clears the undo history, so undo never brings the other mode's house back. A tab whose mode another tab switched is stale: `saveLayout` refuses with `otherMode` until it loads that tab's house or reloads.

## Several tabs

Autosave is last-writer-wins across tabs. `use-layout-persistence.ts` listens for `storage` events; when another tab saves a different version of the house, the header shows "Changed in another tab" with Load (an undoable replacement, with a restore point first) and dismiss. A tab doesn't warn about its own echo, or about an identical house.

## Checklist for a change that touches persistence

- Ingesting data? Route it through `parseStoredLayout`, with a size check first.
- Writing to storage? Use `safe-storage`, and `setItemEvictingSnapshots` for anything that can be large.
- Replacing the whole house (a template, a commission, the quick job, a mode switch)? `confirmReplace`, then `snapshotBeforeReplace(outgoing)`, then `history.commitNow()`, `applyLayout`, `markLayoutLoaded()`. A dropped or launched house file reuses `handleImport`, which does all of that.
- Writing the main save? Go through `saveLayout`, which checks and writes the saved-by stamp and is the only writer allowed to evict kept versions.
- Asking or refusing? `askConfirm` and `notifyRefused`, never a native dialog. See [[Architecture|Architecture]].
- Adding a stored key? Decide its storage-meter tenant, and whether a backup carries it. Large binary data (like the album) belongs in IndexedDB, not `localStorage`.
- Adding a layout field? Teach the schema to validate and repair it, keep it optional so old saves still load, and add tests in `lib/schema.test.ts`. The commission (`layout.commission`, 2.1.0) is the latest example: the house stores the client's brief itself, `repairCommission` checks it (the fee is always worked out again with `feeFor`, the funds capped, a daily brief's ref checked against its date's seed) and drops one that doesn't validate, and the house loads without it, never refused.
