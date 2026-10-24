# Data safety

People's houses live only in their browser, so the code treats every write as something that might fail and every read as something that might be broken, old or hostile. The user-facing side is described in [[Saving, sharing and history|Saving-sharing-and-history]]; this page is the developer's view.

## Schema migration and repair

Anything that brings layout data in from outside (the autosave, a JSON import, the library, the paste-board, a share URL, another tab's save) must go through `parseStoredLayout` in `lib/schema.ts`. Never `JSON.parse` straight into a `RoomLayout`.

`parseStoredLayout`:

- upgrades legacy single-floor saves into a one-floor building, and accepts retired fields so old saves still load;
- **repairs rather than rejects**: names, ids and colours are trimmed, far-away items are pulled in, over-full floors are cut down to the caps (`MAX_ITEMS_PER_FLOOR`, `MAX_INTERIOR_WALLS_PER_FLOOR`, `MAX_ROOM_DIMENSION`), always keeping the porch door and wall, duplicate ids are fixed, and the optional hard-budget field (`layout.budget`) is repaired by `repairHardBudget` in `lib/budget.ts`, with a write-off that isn't a sane amount clamped;
- returns `null` only for data that isn't a house at all.

Size is checked before parsing: a share hash longer than 64 KB is refused before a byte is inflated (`MAX_SHARE_HASH_LENGTH` in `lib/share.ts`; links the app makes stay under 12,000 characters), and a JSON file over 8 MB is refused before it's read (`MAX_LAYOUT_JSON_BYTES`).

## Storage

All `localStorage` access goes through `lib/safe-storage.ts`, which never throws (some browsers throw on any access when storage is blocked). Failures are classified by `lib/storage-errors.ts` as quota, blocked or unknown, and the header shows the matching message.

The keys, all prefixed `standalone-room-organizer-`:

| Key | Holds |
| --- | --- |
| `layout` | The autosaved house |
| `layout-recovery-<savedAt>-<random>` | Recovered copies of saves that failed to load (two kept) |
| `layout-versions`, `layout-versions-meta` | The restore-point ring |
| `layout-pasteboard` | Received houses (30 kept) |
| `library:_index`, `library:<slug>` | Saved layouts |
| `custom-sets` | User furniture sets |
| `achievements`, `recent-colors`, `sidebar-tab`, `welcome-dismissed` | Small preferences |

### Eviction order

**Restore points are the lowest-priority tenant.** The main save, the library, the paste-board and custom sets all write through `setItemEvictingSnapshots` (`lib/version-history.ts`), which on a quota error drops restore points oldest-first and retries. Never add a writer that can fill the quota without yielding the same way.

Recovered copies outrank restore points. If a recovery copy still can't be written, autosave stays suspended, so the unreadable save is never overwritten by the fallback house.

## Restore points

The ring (`lib/version-history.ts`) keeps at most ten points within a size budget of about 512 KB:

- **Cadence**: at most one every five minutes of editing, per house, plus a forced one on `pagehide`.
- **Before replacement**: every whole-layout replacement calls `snapshotBeforeReplace(outgoing)` (`lib/restore-point.ts`) first: share link, template, saved layout, received house, History restore, JSON import, cross-tab adopt. Undo, redo and in-place edits don't. A new "load something over the current house" path must do the same, and should ask through `confirmReplace`, which only asks when the current house holds work.
- **No floor-plan images.** A data URL alone can be megabytes, so restore points never carry `floorPlanImage`. On restore, the History panel re-attaches the current image only when its `floorPlanFingerprint` matches the one the point was taken with.
- **Stable ids.** Entries are looked up by an `id` written once, never by `savedAt`, which may be clamped after a clock change.
- **Deduplication.** An unchanged design doesn't use up a slot.

## House ids

Every new house is called "My Home", so names can't tell houses apart. The store gives any layout without one a random `layout.id` (`withHouseId` in `lib/ids.ts`), in `applyLayout` and in the initial state. The id survives edits, undo, saves, library saves, exports and share links.

- Restore-point cadence and deduplication compare ids, falling back to the name only when neither side has one (data from before ids existed).
- Copies of a house share an id, so content decisions (such as re-attaching a floor-plan image) use `floorPlanFingerprint`, not the id.

## Recovery

- If the stored blob exists but fails to load, it's copied to a dated recovery key before the fallback layout's autosave can overwrite it. Untouched houses are never kept, and copies are deduplicated by content (ignoring the id). The History panel lists them with Restore, Download and Delete (`panels/recovery-entry.tsx`).
- A shared link that fails to apply falls back to the local save, not to the default layout.
- The error boundary (`app/error.tsx`) offers Reload first. Only if the crash recurs straight after a reload does it offer "Start fresh, keep a copy", which moves the save aside as a recovered copy.
- A JavaScript chunk that 404s or hangs (stale HTML after a deploy) triggers one automatic reload per ten minutes, guarded by a `sessionStorage` stamp shared between the head script in `app/layout.tsx` and `lib/chunk-reload.ts`. If it keeps failing, the page stops on "Couldn't load the app" instead of looping.

## Several tabs

Autosave is last-writer-wins across tabs. `use-layout-persistence.ts` listens for `storage` events; when another tab saves a different version of the house, the header shows "Changed in another tab" with Load (an undoable replacement, with a restore point first) and dismiss. A tab doesn't warn about its own echo, or about an identical house.

## Checklist for a change that touches persistence

- Ingesting data? Route it through `parseStoredLayout`, with a size check first.
- Writing to storage? Use `safe-storage`, and `setItemEvictingSnapshots` for anything that can be large.
- Replacing the whole house? `confirmReplace`, then `snapshotBeforeReplace(outgoing)`, then apply.
- Adding a layout field? Teach the schema to validate and repair it, keep it optional so old saves still load, and add tests in `lib/schema.test.ts`.
