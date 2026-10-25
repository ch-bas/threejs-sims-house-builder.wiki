# Saving, sharing and history

Nothing leaves your computer unless you send it. The house is stored in your browser's local storage, and sharing works by putting the whole house in a link.

![Export / share, and the library: Saved Layouts, Paste-board and History](images/export-and-library.png)

## Autosave

Every change is saved about a second and a half after you stop. The header shows the state: "Auto-save on", "Saving…", "Saved just now", "Saved 40 s ago" or "Saved 3 min ago".

If a save fails, the header says so in place of "Saved" and explains why:

- **Storage full — changes not saved**: the browser's storage for the site (typically about 5 MB) is used up. Remove the floor-plan image, delete saved layouts or recovered copies, or keep your work with **Manage → Export / share → JSON**.
- **Saving is blocked in this browser**: private browsing, blocked cookies or a privacy setting stops the site storing anything. Export a JSON to keep the house.

These notices show on every screen size. The editor never writes over a saved house it couldn't back up first.

Autosave keeps one house: the one on screen. To keep several, use the library.

## Undo and redo

**Ctrl+Z** undoes and **Ctrl+Shift+Z** or **Ctrl+Y** redoes, as do the Undo and Redo buttons in the mode panel. Undo covers every change to the house, including loading a template, a saved layout, a received house or a restore point, and importing a JSON file. It keeps the last 50 steps, for the current visit; reloading the page starts a fresh history.

## The library

**Manage → Saved Layouts** keeps named copies of houses in the browser:

- Type a name and press **Save**. Saving under an existing name asks before overwriting it.
- Each entry shows a small plan thumbnail, its item count and the date it was saved, with buttons to load or delete it.
- Loading asks first if the house on screen has work in it, and Undo brings that house back.

## Share links

**Manage → Export / share → Link** copies a link that contains the whole house. Anyone who opens it gets your house in their own browser; nothing is uploaded.

- The floor-plan image is left out to keep the link short, and the message says so.
- A very large house may not fit in a link. You'll be told, and can share a JSON file instead.
- If the browser won't let the page write to the clipboard, the link is shown for you to copy.

**Opening** a share link replaces the house on screen with the shared one, after taking a restore point of yours (see History below), so you can always get it back. A broken or truncated link loads your own house and says the link couldn't be opened.

### The Paste-board

To keep a friend's house without replacing yours, paste their link into **Manage → Saved Layouts → Paste-board** and press **Add**. It's kept with its name, floors, cost and a thumbnail; load it later (undoable) or remove it. The board keeps 30 houses and tells you which one it dropped to make room.

## History: restore points

**Manage → Saved Layouts → History** lists automatic restore points of your work:

- at most one every five minutes while you edit;
- one when you close the page;
- one before anything replaces the whole house: opening a share link, loading a template, a saved layout or a received house, restoring another point, importing JSON, or loading another tab's version.

Each row names the house it belongs to, says how long ago it was taken ("3 min ago", "2 h ago", "4 days ago") and what changed since the previous one (items and floors added or removed), with a thumbnail. **Restore** brings it back, and Undo reverses the restore.

Restore points are the first thing given up when storage runs short, so they never stop your house from saving. They don't include the floor-plan image; restoring puts the image back only if it's the same one that point was taken with. The history keeps the ten most recent points.

### Recovered copies

If a saved house can't be opened (say the save was damaged), the editor keeps a dated copy of it before carrying on, and lists it in History as a **Recovered copy** with **Restore**, **Download** and **Delete**. The same happens when you choose "Start fresh, keep a copy" on the error screen. Two copies are kept, and a blank lot is never kept.

Older saves, or saves with values out of range, are repaired on load rather than rejected: names and colours are trimmed, far-away items pulled in, over-full floors cut down. The original is kept aside.

## Working in two tabs

Each tab autosaves the house it shows. If another tab saves over this one, the header says **Changed in another tab** with **Load** (take the other tab's version; Undo reverses it) and **✕** (keep this tab's version, which wins at the next save).

## Moving houses between browsers

Local storage belongs to one browser on one computer. To move a house, send yourself a share link or export a JSON file and import it on the other side. See [[Export and print|Export-and-print]].
