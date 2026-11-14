# Saving, sharing and history

Nothing leaves your computer unless you send it. The house is stored in your browser's local storage, and sharing works by putting the whole house in a link.

![Export / share, and the library: Saved Layouts, Paste-board and History](images/export-and-library.png)

## Autosave

Every change is saved about a second and a half after you stop, and straight away if you switch to another tab or app or close the page, so a phone browser that closes the tab in the background doesn't lose your last edit. The header shows the state: "Auto-save on", "Saving…", "Saved just now", "Saved 40 s ago" or "Saved 3 min ago".

If a save fails, the header says so in place of "Saved" and explains why:

- **Storage full — changes not saved**: the browser's storage for the site (typically about 5 MB) is used up. **Manage → Storage & backup** shows what is taking the room. Remove the floor-plan image, delete saved layouts or recovered copies, or keep your work with **Manage → Export / share → JSON**.
- **Saving is blocked in this browser**: private browsing, blocked cookies or a privacy setting stops the site storing anything. Export a JSON to keep the house.

These notices show on every screen size. The editor never writes over a saved house it couldn't back up first.

Autosave keeps one house: the one on screen. To keep several, use the library.

## Undo and redo

**Ctrl+Z** undoes and **Ctrl+Shift+Z** or **Ctrl+Y** redoes, as do the Undo and Redo buttons in the mode panel. Undo covers every change to the house, including loading a template, a saved layout, a received house or a restore point, and importing a JSON file. An edit you made just before a load keeps its own undo step. Undo and redo also show you the right floor: undoing a change made on another floor switches to it. Undo keeps the last 50 steps, for the current visit; reloading the page starts a fresh history.

Removing items also shows a notice with its own **Undo** button; see [[Furnishing|Furnishing]].

## The library

**Manage → Saved Layouts** keeps named copies of houses in the browser:

- Type a name and press **Save**. Saving under an existing name asks before overwriting it. Any name works: "東京の家" and "Café" each get a slot of their own, so saving one again asks to overwrite it rather than adding a duplicate, and "Café" no longer lands on "Caf". Houses saved under the old slots still load.
- A copy that would leave the house you are editing no room to grow and autosave is refused with a message saying so; your restore points aren't touched by that check. A house with a large floor-plan image can still be copied, and saving a copy again when it adds nothing is never refused.
- Each entry shows a small plan thumbnail, its item count and the date it was saved, with buttons to load or delete it. Deleting asks first, because a saved layout can't be brought back.
- Loading asks first if the house on screen has work in it, and Undo brings that house back.

## Share links

There are two ways to make one:

- the **Share** button (the link icon) at the right end of the header stats, beside the save status;
- **Manage → Export / share → Link**.

Either copies a link that contains the whole house. On a touch screen that has one, it opens the phone's share sheet instead. Anyone who opens it gets your house in their own browser; nothing is uploaded. On a phone or a tablet narrower than 1101 px the header stats are hidden, so use **Manage → Export / share → Link**, or the **Share** step of the Getting started card.

- The floor-plan image is left out to keep the link short, and the message says so.
- A very large house may not fit in a link. The editor says so at once, without a pause: "This layout is too large to fit in a share link. Try exporting it as JSON and sharing the file instead."
- If the browser won't let the page write to the clipboard or refuses the share sheet, the link is shown for you to copy, already selected, with a **Share** button where the sheet may still open. It stays until the link has gone; **Esc** puts it away.

### Opening a shared link: the tour

A share link opens as a read-only **tour** of the shared house. Your own house isn't opened, changed or saved over while you look around.

![A shared house open as a tour: its name at the top left, the floors and walls pills, the camera pad, and Walk through, Keep a copy and Build your own at the bottom](images/shared-tour.png)

- The house's name sits at the top left, marked "Shared house · look around". The floor and walls pills, the **2D** switch and the camera pad work as usual, so you can look at every floor and the plan.
- **Walk through** walks you through it in first person (see [[Walkthrough|Walkthrough]]).
- Nothing can be changed: the build tools, the catalogue and the side panels are hidden, and clicking an item only selects it. Nothing is saved, no restore point is taken, and the start chooser and Getting started card stay away.
- The link stays in the address bar, so reloading the page tours the house again.

At the bottom of the screen:

- **Keep a copy** makes the shared house yours: it's saved in this browser and you can edit it. If you already had a house with work in it, that house is kept first as a **recovered copy** in **Manage → Saved Layouts → History** (see below), and the notice says so. If the browser hasn't room to keep your house and save the copy, nothing changes: you stay on the tour, your house is untouched, and a notice says why ("No room to keep a copy of your own house first, so nothing was changed…"). Free some space in **Manage → Storage & backup** (**Build your own** takes you there) and open the link again. Undo starts fresh from the kept copy.
- **Build your own** leaves the tour and opens your own house, or an empty lot if you haven't got one.

A link that won't open leaves the tour and opens your own house, with a notice saying why:

- it's far larger than any house;
- it's broken or incomplete, usually because it was cut off when it was copied;
- it was made by a newer version of the app, in which case reload the page to get the latest version.

If the shared house crashes the editor, the error screen offers a plain reload, and the reload opens your own house with a notice. It never offers to set your own save aside.

### The Paste-board

To keep a friend's house beside yours rather than in its place, paste their link into **Manage → Saved Layouts → Paste-board** and press **Add**. It's kept with its name, floors, cost and a thumbnail; load it later (undoable) or remove it. The board keeps 30 houses and tells you which one it dropped to make room. A link that can't be read says why here too.

## History: restore points

**Manage → Saved Layouts → History** lists automatic restore points of your work:

- at most one every five minutes while you edit;
- one when you close the page;
- one before anything replaces the whole house: keeping a copy of a shared house, loading a template, a saved layout or a received house, restoring another point, importing JSON, or loading another tab's version.

Each row names the house it belongs to, says how long ago it was taken ("3 min ago", "2 h ago", "4 days ago") and what changed since the previous one (items and floors added or removed), with a thumbnail. The question **Restore** asks names the house and the time. The list leaves out a restore point that is the house on screen. **Restore** brings it back, and Undo reverses the restore.

Restore points are the first thing given up when storage runs short, so they never stop your house from saving. They don't include the floor-plan image; restoring puts the image back only if it's the same one that point was taken with. The history keeps the ten most recent points.

### Recovered copies

If a saved house can't be opened (say the save was damaged), the editor keeps a dated copy of it before carrying on, and lists it in History as a **Recovered copy** with **Restore**, **Download** and **Delete**. The same happens when you choose "Start fresh, keep a copy" on the error screen. Two copies are kept, and a blank lot is never kept.

When you keep a copy of a shared house, your previous house is kept the same way, as a recovered copy.

Older saves, or saves with values out of range, are repaired on load rather than rejected: names and colours are trimmed, far-away items pulled in, over-full floors cut down. The original is kept aside. A house that loads with something left out says what was dropped and why.

A house that crashes the editor is never saved over the last good one, so a reload opens your house rather than crashing again.

## Storage & backup

**Manage → Storage & backup** shows what this browser holds for the editor.

![The Storage & backup card: a usage bar, a size per part, saved layouts with delete buttons, and the Backup buttons](images/storage-backup.png)

- The bar and the list show how much is used, split into the open house, saved layouts, restore points, recovery copies, received houses, custom sets, settings and other sites on this address. GitHub Pages serves many projects from one address, and they share the storage. A warning appears when it's nearly full. The meter updates as soon as you save or delete a layout, and once after a backup restore.
- **Saved layouts** lists each one with its size and a delete button.
- **Delete all restore points** frees their space, after asking. Saved layouts and the open house are kept.

### Back up everything to one file

**⬇ Back up all** downloads `house-builder-backup-<date>.json`: the house, saved layouts, restore points, recovery copies, received houses, custom sets and settings. A saved layout that can't be read stays in the browser, and a notice says so. Keep this file somewhere safe: it's the only copy that survives clearing the browser's site data.

### Restoring adds, and never replaces

**⬆ Restore…** reads a backup file, tells you what it holds and asks before going on. A restore adds what this browser lacks. It never replaces or deletes your houses, sets or settings, and the open house stays as it is:

- A saved layout whose name is taken by a different house comes back as "name (backup)". A house that's already here isn't added twice.
- The backed-up open house goes to **Saved Layouts**, unless it's untouched or already here.
- Received houses, custom sets and restore points only fill the room left beside your own. Older restore points may give way to make room.
- A setting is only written where none is stored.

The notice afterwards says what was added and names whatever didn't fit, for example "Added 1 saved layout, 1 restore point. Nothing here was replaced or deleted." To open a single house rather than a backup, use **Import** in Layout actions.

## Working in two tabs

Each tab autosaves the house it shows. If another tab saves over this one, the header says **Changed in another tab** with **Load** (take the other tab's version; Undo reverses it) and **✕** (keep this tab's version, which wins at the next save).

## Moving houses between browsers

Local storage belongs to one browser on one computer. To move a house, send yourself a share link or export a JSON file and import it on the other side. See [[Export and print|Export-and-print]]. To move everything, use **Back up all** and **Restore…** (see Storage & backup above).
