# Saving, sharing and history

Nothing leaves your computer unless you send it. The house is stored in your browser's local storage, and sharing works by putting the whole house in a link.

![Export / share, and the library: Saved Layouts, Paste-board and History](images/export-and-library.png)

## Autosave

Every change is saved about a second and a half after you stop, and straight away if you switch to another tab or app or close the page, so a phone browser that closes the tab in the background doesn't lose your last edit. The header shows the state: "Auto-save on", "Saving…", "Saved just now", "Saved 40 s ago" or "Saved 3 min ago".

If a save fails, the header says so in place of "Saved" and explains why:

- **Storage full — changes not saved**: the browser's storage for the site (typically about 5 MB) is used up. **Manage → Storage & backup** shows what is taking the room. Remove the floor-plan image, delete saved layouts or recovered copies, or keep your work with **Manage → Export / share → JSON**.
- **Saving is blocked in this browser**: private browsing, blocked cookies or a privacy setting stops the site storing anything. Export a JSON to keep the house.

- **Not saved — a newer version saved this house**: see Opened in an older version below.

These notices show on every screen size. The editor never writes over a saved house it couldn't back up first.

### Opened in an older version

Each save notes which version of the app wrote it. The app can now open offline (see [[Getting started|Getting-started]]), so a tab can still be running an older version after a newer one has saved your house, and the older one might drop details it doesn't know about. So an older version doesn't save over a newer one's house without asking. The first time it would, it asks:

![The question: this house was last saved by version 1.38.0, newer than this one (1.37.0), with Not now and Save here anyway](images/save-anyway.png)

- **Save here anyway** saves in this version, now and for the rest of the visit.
- **Not now** leaves the house as the newer version saved it. The header then says "Not saved — a newer version saved this house" with its own **Save here anyway** button, so you can change your mind. **Manage → Export / share → JSON** keeps what's on screen either way.

If a newer version is already waiting, the question adds that reloading the page opens it. A version older than 1.39.0 can't read a floor-plan image that a save names rather than holds (see Floor-plan images below), so it opens that house without the plan; because the save was stamped by the newer version, it still asks before saving over it. Loading a saved layout that a newer version wrote says so too, since details only that version knows may be missing.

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

## Opening a house file

To open a house from a JSON file, use **Import** in **Manage → Layout actions**, or drag the file from your desktop or downloads and drop it anywhere on the page. While you drag, the page shows what dropping will do:

![A file dragged over the editor: a dashed frame round the page and "Drop to open the house file"](images/file-drop.png)

- A **house file** (the JSON that Export writes) opens like Import: it asks first if the house on screen has work in it, takes a restore point, and Undo brings your house back.
- A **backup file** (from **Back up all**) restores the way **Restore…** does: it adds what this browser lacks and replaces nothing (see Storage & backup below).
- Drop one file at a time; anything that isn't a .json file is refused with the reason. A file can't be opened while a question or another dialog is open, during a shared-house tour, in EXPLORE or in photo mode: the overlay says why, and nothing changes. The start chooser on a first visit is the exception: a house dropped on it opens, and answers the chooser.

If you've installed the app on a computer (Chrome or Edge), it can also open .json house files: choose it in your system's **Open with** menu, and the file opens in the app's window as if you'd dropped it there.

## Share links

There are two ways to make one:

- the **Share** button (the link icon) at the right end of the header stats, beside the save status;
- **Manage → Export / share → Link**.

Either copies a link that contains the whole house. On a touch screen that has one, it opens the phone's share sheet instead. Anyone who opens it gets your house in their own browser; nothing is uploaded. On a phone or a tablet narrower than 1101 px the header stats are hidden, so use **Manage → Export / share → Link**, or the **Share** step of the Getting started card.

- The floor-plan image is left out to keep the link short, and the notice says so. It also has a **Share file** button (on a touch screen whose share sheet takes files) or a **Download file** button (everywhere else), which hands over the whole house, image included, as the same JSON file Export writes.
- A very large house may not fit in a link. The editor says so at once, without a pause, and offers the same **Share file** or **Download file** button. Your friend opens the file by dropping it on the page or with **Import**.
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

**Manage → Saved Layouts → History** lists automatic restore points of your work, with your kept versions at the top:

- at most one every five minutes while you edit;
- one when you close the page;
- one before anything replaces the whole house: keeping a copy of a shared house, loading a template, a saved layout or a received house, restoring another point, importing JSON, loading another tab's version, starting a commission or the quick job in the game, or switching between Game and Home builder.

Each row names the house it belongs to, says how long ago it was taken ("3 min ago", "2 h ago", "4 days ago") and what changed since the previous one (items and floors added or removed), with a thumbnail. The question **Restore** asks names the house and the time. The list leaves out a restore point that is the house on screen. **Restore** brings it back, and Undo reverses the restore.

Restore points are the first thing given up when storage runs short, so they never stop your house from saving. They don't include the floor-plan image; restoring puts the image back only if it's the same one that point was taken with. The history keeps the ten most recent points.

### Kept versions

A restore point you want to hold on to can be kept, so it isn't cleared as new ones come in:

![History with two kept versions at the top, each with Restore, Rename and Unpin, and the restore points below with Restore and Keep](images/kept-versions.png)

- **📌 Keep** on a restore point keeps it. **📌 Keep this version**, beside the History heading, keeps the house as it is on screen right now.
- Kept versions sit at the top of History, marked 📌, with their name, the house, how long ago, and the item and floor counts. They start out named after the house; **✏️ Rename** gives one a name of its own (Enter saves, Esc cancels).
- **↩️ Restore** brings one back like any restore point, and Undo reverses it.
- **Unpin** stops keeping it, after asking. It goes back among the restore points, and the question says which older points, if any, will be cleared to make room. If History is already full of newer points, the question says it will be deleted instead.
- Up to **five** versions can be kept, within about 512 KB. Past that, a keep is refused with the reason ("5 versions are kept already. Stop keeping one first."). A keep that would leave your house no room to save is refused too.
- Kept versions travel in backups (**Back up all**), and a restore adds them back, within the same limits.

Kept versions are never cleared to make room for restore points, saved layouts or anything else. The one exception is your house itself: if the browser's storage is so full that the house on screen can't be saved even after every restore point has gone, the oldest kept version is removed so the house can be saved, and a notice names it: "A kept version, “Kitchen, first try”, was removed so your house could be saved." Like restore points, kept versions don't include the floor-plan image.

### Recovered copies

If a saved house can't be opened (say the save was damaged), the editor keeps a dated copy of it before carrying on, and lists it in History as a **Recovered copy** with **Restore**, **Download** and **Delete**. The same happens when you choose "Start fresh, keep a copy" on the error screen. Two copies are kept, and a blank lot is never kept.

When you keep a copy of a shared house, your previous house is kept the same way, as a recovered copy.

Older saves, or saves with values out of range, are repaired on load rather than rejected: names and colours are trimmed, far-away items pulled in, over-full floors cut down. The original is kept aside. A house that loads with something left out says what was dropped and why.

A house that crashes the editor is never saved over the last good one, so a reload opens your house rather than crashing again.

## Storage & backup

**Manage → Storage & backup** shows what this browser holds for the editor.

![The Storage & backup card: a usage bar, a size per part, saved layouts with delete buttons, and the Backup buttons](images/storage-backup.png)

- The bar and the list show how much is used, split into the open house, saved layouts, restore points, kept versions, recovery copies, received houses, custom sets, settings and other sites on this address. GitHub Pages serves many projects from one address, and they share the storage. A warning appears when it's nearly full. The meter updates as soon as you save or delete a layout, and once after a backup restore.
- **Saved layouts** lists each one with its size and a delete button.
- **Delete all restore points** frees their space, after asking. Saved layouts and the open house are kept.
- **Anonymous usage count**, under the Backup buttons, turns the live site's anonymous visit count on or off for this browser. [[FAQ and troubleshooting|FAQ-and-troubleshooting]] says exactly what it counts and what it never sends.

### Kept by the browser, and the last backup

Above the Backup buttons, two lines say how safe your houses are in this browser:

![Storage & backup with "Kept by the browser" and "Last backup 3 days ago" above the Back up all and Restore buttons](images/storage-care.png)

- **Kept by the browser** means the browser has agreed to keep the site's storage. **May be cleared by the browser** means it hasn't: a browser can clear a site's data when the disk runs low, and Safari clears it after weeks without a visit. The editor asks the browser to keep it after your first real edit of a visit (not when you just open a link or a template). Chrome and Safari decide quietly; Firefox shows a prompt, and after a no it isn't asked again for a week.
- **Last backup** says how long ago you last used **Back up all** in this browser, or **No backup yet**. Hover over it for the date and time.

Either way, a backup file is the copy that survives anything the browser does.

### Back up everything to one file

**⬇ Back up all** downloads `house-builder-backup-<date>.json`: the house, saved layouts, restore points, kept versions, recovery copies, received houses, custom sets and settings, and since 2.1.0 your [[architect career|Architect-career]] and the other mode's house (the one Game or Home builder keeps while you're in the other). A saved layout that can't be read stays in the browser, and a notice says so. Keep this file somewhere safe: it's the only copy that survives clearing the browser's site data.

Traced floor plans are in the file too, every storey's, as pictures, even where this browser keeps them apart from the houses (see [Floor-plan images](#floor-plan-images) below), so the file stands alone. If one of them couldn't be read just then, the notice says so, and the backup isn't counted as done: reload and back up again.

### The backup reminder

Since 1.39.0 the editor reminds you to back up, quietly and at most once a week. A notice at the top says, for example, "Your houses are only in this browser. A backup file keeps a copy if it clears its data.", with a **Back up** button that downloads the same file as **Back up all**.

![The backup reminder: "Your houses are only in this browser. A backup file keeps a copy if it clears its data." with a Back up button](images/backup-reminder.png)

- **When**: if you've never backed up, after you've edited on three separate days; once you have, when the last backup is more than two weeks old and you've edited since. It looks a few seconds after an edit, once you pause, and never while you're in EXPLORE, in photo mode, with the side panels open or with a question on screen; it waits until they've gone. Opening a house, a template or a shared link isn't an edit, and a shared-house tour never reminds you.
- **After a backup** the count starts again, so the next reminder is at least two weeks away.
- **Turning it off**: untick **Remind me to back up** in **Manage → Storage & backup**, beside the Backup buttons. Tick it again to have it back. The setting belongs to this browser.
- **On an iPhone or iPad**, the reminder also suggests **Add to Home Screen**: Safari clears a site's storage after seven days without a visit, but not for a site opened from the home screen. In Safari press **Share**, then **Add to Home Screen**, and open the builder from its icon from then on (see [[Getting started|Getting-started]]). Once you do, the suggestion goes.

### Floor-plan images

A traced floor plan (see [[Tracing a floor plan|Tracing-a-floor-plan]]), one per storey since 2.1.0, can be a few megabytes, and the browser's storage for houses is only about 5 MB. Since 1.39.0 the builder also keeps each floor-plan image in the browser's larger database (IndexedDB), and a save can then name the image instead of holding a copy of it:

- **Where the browser keeps the site's storage** (Storage & backup says **Kept by the browser**), saves and saved layouts name the image, and copies of a house share the one stored image.
- **Where it may be cleared**, saves still hold the image itself, as before, because a browser that clears the database but not the houses would lose the plan. Only when the house wouldn't fit any other way does the save name the image: better than not saving at all.
- **Restore points** never hold the image, as before, but they now name it once it's stored, so restoring one brings its own plan back rather than only the current one.
- **The house on screen always has the picture**, and so does everything that leaves the browser: JSON exports, the backup file, and a recovered copy's **Download** in History. Share links never carry it.
- If the image can't be read back when a house opens, the house opens anyway and **Build → Room Settings** says why: either it couldn't be read just now (reload to try again; the save still names it), or the browser has cleared it (restore a backup that has it, or upload the image again). **Remove Floor Plan** there clears the note.

Nothing is ever deleted from the image store by the builder, not even an image no house seems to name any more, so an older copy of a house in the library or in History, another tab, or an older version of the app still finds its image. Clearing the site's data in the browser is the only thing that removes them.

### Restoring adds, and never replaces

**⬆ Restore…** reads a backup file, tells you what it holds and asks before going on. Dropping a backup file on the page does the same. A restore adds what this browser lacks. It never replaces or deletes your houses, sets or settings, and the open house stays as it is:

- A saved layout whose name is taken by a different house comes back as "name (backup)". A house that's already here isn't added twice.
- The backed-up open house goes to **Saved Layouts**, unless it's untouched or already here.
- Kept versions come back as kept, up to the five-version limit.
- Received houses, custom sets and restore points only fill the room left beside your own. Older restore points may give way to make room.
- A setting is only written where none is stored.
- The career: a browser with none takes the backup's; otherwise the finished houses this browser lacks are added, with their pay and reputation. Restoring the same file twice adds nothing the second time.
- A Game or Home builder house goes back into that mode's place when that mode isn't the one on screen and has no house here yet. Otherwise it's added to **Saved Layouts** (unless it's already here), and the notice gives its name: "Your game house from the backup was added to Saved layouts as “…”."

The notice afterwards says what was added and names whatever didn't fit, for example "Added 1 saved layout, 1 restore point. Nothing here was replaced or deleted." To open a single house rather than a backup, use **Import** in Layout actions, or drop the house file on the page.

### Replacing from a backup, and Undo replace

Since 2.1.0, **⬆ Replace…**, beside **Restore…**, makes this browser match a backup instead of adding to it: "Make this browser's saved layouts, received houses, sets and settings match a backup file". Use it when this browser should hold exactly what the file holds, for example to go back to a known state, where a restore would only add and leave the extra houses behind.

1. Pick the backup file. The question, "Replace with “…”?", lists what will change, for example "2 saved layouts added, 1 saved layout overwritten, 3 saved layouts deleted, custom sets: 4 → 2". Press **Replace**. If this browser already matches the file, it says so and changes nothing.
2. Before anything changes, a **safety copy** of everything the Replace will overwrite or delete is written to the browser's database (IndexedDB) and read back. If it can't be kept, nothing is replaced: "Nothing was replaced: this browser couldn't keep a safety copy first. Use Restore to add what's missing instead."
3. The saved layouts, received houses, custom sets and settings are made to match the file. If the browser refuses a write part-way, everything written is put back as it was.

What a Replace leaves alone:

- **The open house** stays as it is; it keeps saving as usual.
- **Restore points, kept versions and recovery copies** are kept. A Replace never drops restore points to make room: if the file doesn't fit beside them, nothing is replaced, and the notice says to delete some in Storage & backup or use Restore. It's also refused if it would leave no room for the autosave.
- **The mode, your career and the other mode's house** stay this browser's own: the mode follows the house on screen, and the career and the parked house are never in a Replace's reach. The question and the notice say when the file holds them and leaves them out ("your architect career: a Replace keeps this browser's").

Afterwards the notice says what changed, and **↩ Undo replace (…)**, with how long ago, appears in **Storage & backup**: it puts back everything the safety copy holds, after asking "Undo the Replace made 2 min ago?". Undoing takes a safety copy of what's there first too, so the button then reads **↩ Undo put-back** and can undo the undo. The three newest safety copies are kept.

## Working in two tabs

Each tab autosaves the house it shows. If another tab saves over this one, the header says **Changed in another tab** with **Load** (take the other tab's version; Undo reverses it) and **✕** (keep this tab's version, which wins at the next save).

## Languages and your saves

A house doesn't depend on the language you build it in. The autosave, the library, exported JSON files, share links, restore points and backups are the same in every language: the names the editor gives things are stored in English, and a house saved in German opens unchanged in Japanese, or on a friend's browser set to French.

- **Default names show translated.** "Ground Floor", "First Floor" and the other floor names the editor makes up, "Untitled Home", the catalogue's item names ("Sofa", "Barn Door") and colour names ("Sage") are stored in English and shown in the language you've chosen. Switch the language and they follow at once.
- **Names you type stay as you typed them.** A house called "Sommerhaus", a floor called "屋根裏" or an item you renamed is stored and shown exactly as written, in every language.
- **The language isn't in the house.** It's a setting of the browser (see [[Getting started|Getting-started]]), so a share link opens in the visitor's own language, and loading a house never changes yours.

## Moving houses between browsers

Local storage belongs to one browser on one computer. To move a house, send yourself a share link, or export a JSON file and import it (or drop it on the page) on the other side. See [[Export and print|Export-and-print]]. To move everything, use **Back up all** and **Restore…**, or **Replace…** to make the other browser match the file exactly (see Storage & backup above). Your architect career travels in the backup too.
