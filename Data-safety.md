# Data safety

People's houses live only in their browser, so the code treats every write as something that might fail and every read as something that might be broken, old or hostile. The user-facing side is described in [[Saving, sharing and history|Saving-sharing-and-history]]; this page is the developer's view.

## Schema migration and repair

Anything that brings layout data in from outside (the autosave, a JSON import, the library, the paste-board, a share URL, another tab's save) must go through `parseStoredLayout` in `lib/schema.ts`. Never `JSON.parse` straight into a `RoomLayout`.

`parseStoredLayout`:

- upgrades legacy single-floor saves into a one-floor building, and accepts retired fields so old saves still load;
- **repairs rather than rejects**: names, ids and colours are trimmed, far-away items are pulled in, Wi-Fi and camera ranges are capped at 1 km (`MAX_RANGE_M`), over-full floors are cut down to the caps (`MAX_ITEMS_PER_FLOOR`, `MAX_INTERIOR_WALLS_PER_FLOOR`, `MAX_ROOM_DIMENSION`), always keeping the porch door and wall, duplicate ids are fixed, and the optional hard-budget field (`layout.budget`) is repaired by `repairHardBudget` in `lib/budget.ts`, with a write-off that isn't a sane amount clamped;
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
| `layout-pasteboard` | Received houses (30 kept) |
| `library:_index`, `library:<slug>`, `library:u_<name>` | Saved layouts. A name that doesn't reduce to its own ASCII slug gets a Unicode slot under `u_`; older slots still load |
| `custom-sets` | User furniture sets |
| `achievements`, `recent-colors`, `sidebar-tab`, `welcome-dismissed` | Small preferences |
| `first-steps` | The Getting started card: offered or dismissed, and a boolean per step |

The length unit (`length-unit`, `metric` or `imperial`) is a per-browser preference stored without the prefix; it's never part of the house.

`lib/storage-meter.ts` sorts every key into a tenant for **Manage → Storage & backup**. `other` is whatever another project wrote: GitHub Pages serves many projects from one origin, and they share the quota.

The meter re-measures when something in this tab changes what it counts. Restore points and custom sets already published a change signal; since 1.31.0 `lib/library.ts` does too (`subscribeLibrary`), after every library save and delete, so a layout saved in Saved Layouts shows in the meter straight away. A backup restore writes many library entries, so it wraps them in `batchLibraryChanges` and the meter measures once at the end. A new writer whose size the meter shows should publish the same kind of signal.

### Eviction order

**Restore points are the lowest-priority tenant.** The main save, the library, the paste-board and custom sets all write through `setItemEvictingSnapshots` (`lib/version-history.ts`), which on a quota error drops restore points oldest-first and retries. Never add a writer that can fill the quota without yielding the same way.

Recovered copies outrank restore points. If a recovery copy still can't be written, autosave stays suspended, so the unreadable save is never overwritten by the fallback house.

The open house outranks the library. `saveNamedLayout` refuses a copy that would leave autosave too little room to grow (`autosaveHeadroom`), with the reason `'autosave-room'`. That check evicts nothing; the save itself may. A save that adds nothing is never refused for room.

### When saves happen

Autosave is debounced, but `use-layout-persistence.ts` also flushes on `pagehide`, on unmount and when the page turns `hidden`: mobile browsers discard a background tab without firing `pagehide`. `pagehide` forces a restore point; `hidden` stays within the cadence, so switching tabs after every edit can't push older points out of the ring.

A crash must not save the house that caused it. The error screens call `noteEditorCrashed()` while they render, so the unmount flush writes the last settled layout instead of the one on screen.

## Restore points

The ring (`lib/version-history.ts`) keeps at most ten points within a size budget of about 512 KB:

- **Cadence**: at most one every five minutes of editing, per house, plus a forced one on `pagehide`.
- **Before replacement**: every whole-layout replacement calls `snapshotBeforeReplace(outgoing)` (`lib/restore-point.ts`) first: share link, template, saved layout, received house, History restore, JSON import, cross-tab adopt. Undo, redo and in-place edits don't. A new "load something over the current house" path must do the same, and should ask through `confirmReplace`, which only asks when the current house holds work. It resolves asynchronously, so read the current layout again after the answer.
- **No floor-plan images.** A data URL alone can be megabytes, so restore points never carry `floorPlanImage`. On restore, the History panel re-attaches the current image only when its `floorPlanFingerprint` matches the one the point was taken with.
- **Stable ids.** Entries are looked up by an `id` written once, never by `savedAt`, which may be clamped after a clock change.
- **Deduplication.** An unchanged design doesn't use up a slot.

## The photo album (IndexedDB)

Since 1.35.0 the photo album (`lib/photo-album.ts`, loaded with `import()` as photo mode opens) is the app's first use of IndexedDB: a database named `standalone-room-organizer-album` with one `photos` store, indexed by `houseId`. It is a separate tenant with its own quota and never goes near `localStorage`, the restore points or the backup.

- **Per house, capped.** Photos are keyed by `layout.id`, so copies of a house share an album. At 30 photos (`ALBUM_CAP`) a save asks before the oldest go, writes the new photo first and only then removes the old ones, so a full disk loses nothing; another tab's save in between is caught by re-reading.
- **Plain bytes.** Records hold an `ArrayBuffer` (a JPEG copy of at most 2048 px) and a data-URL thumbnail, never a Blob: Safari's private windows open IndexedDB but refuse to store Blobs. Records this version can't read are skipped (`isAlbumPhoto`).
- **Fallbacks.** Where the database won't open, the album runs in memory for the session (`session`), or `blocked` when a newer version of the page holds the database in another tab; the album says so. A failure other than the quota moves it to memory for the rest of the session; a full quota reports "No room left to keep it".
- **Several tabs.** Saves and deletes are announced on a `BroadcastChannel`, so every open album stays current. A connection closed by another tab's upgrade is reopened once.
- **Not in backups.** The backup file, JSON exports, share links and restore points don't carry photos, and the storage meter doesn't count them. Clearing the site's data deletes the album; the user docs tell people to download photos they want to keep.

## Backups

`lib/backup.ts` writes one versioned file (`format: 'house-builder-backup'`, `BACKUP_VERSION`) holding the open house, library, restore points, recovery copies, received houses, custom sets and an explicit list of settings keys (`BACKUP_SETTINGS_KEYS`).

- **Validated whole first.** `parseBackup` checks the entire file before anything is written, and every house goes through `parseStoredLayout`. A file from a newer version is refused.
- **Add-only.** `restoreBackup` never replaces or deletes a house, set or setting. A library name that's taken becomes "name (backup)", a house already held is skipped, the backup's open house goes to the library, and a setting is written only where none is stored. It never writes the main save.
- **Restore order.** Library first; received houses, sets, settings and restore points fill what their caps leave; recovery copies come last, into free room only, so they can't take room anything else needs.
- **Only known keys.** A crafted file can't plant arbitrary keys or reach another site's data.
- **Report honestly.** `describeRestore` says only what happened: what was added, what wasn't and why, and how many older restore points gave way.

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

## Several tabs

Autosave is last-writer-wins across tabs. `use-layout-persistence.ts` listens for `storage` events; when another tab saves a different version of the house, the header shows "Changed in another tab" with Load (an undoable replacement, with a restore point first) and dismiss. A tab doesn't warn about its own echo, or about an identical house.

## Checklist for a change that touches persistence

- Ingesting data? Route it through `parseStoredLayout`, with a size check first.
- Writing to storage? Use `safe-storage`, and `setItemEvictingSnapshots` for anything that can be large.
- Replacing the whole house? `confirmReplace`, then `snapshotBeforeReplace(outgoing)`, then `history.commitNow()`, `applyLayout`, `markLayoutLoaded()`.
- Asking or refusing? `askConfirm` and `notifyRefused`, never a native dialog. See [[Architecture|Architecture]].
- Adding a stored key? Decide its storage-meter tenant, and whether a backup carries it. Large binary data (like the album) belongs in IndexedDB, not `localStorage`.
- Adding a layout field? Teach the schema to validate and repair it, keep it optional so old saves still load, and add tests in `lib/schema.test.ts`. The challenge brief (`layout.challenge`, 1.35.0) is the latest example: `repairChallenge` drops an unknown brief and the house loads without it, never refused.
