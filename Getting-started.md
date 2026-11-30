# Getting started

Open <https://ch-bas.github.io/threejs-sims-house-builder/> in a desktop browser (phones and tablets work too, see [[Phones and tablets|Phones-and-tablets]]). Everything you do is saved in your browser as you go.

## Your first visit

The first time, the editor asks **How would you like to start?**, with a **Language** list above the question:

![The start chooser: the language list, then Play the game and Just build a home](images/start-chooser-mode.png)

- **Play the game**: the architect career. Clients bring commissions with a budget, a lot and wishes, move in and rate the house. It starts with a quick first job. See [[Architect career|Architect-career]].
- **Just build a home**: the free builder, with every tool and item open. It goes on to the choices below; **Back** returns to the question.

You can switch between the two later in the **House menu** (the **🌐** button beside the house's name), and each keeps its own house. If you used the builder before 2.1.0, you're in Home builder and nothing changes.

**Just build a home** then offers:

![The start chooser's next step: Start empty, Surprise me with a template, and the seven templates with a small plan of each](images/start-chooser.png)

- **Start empty**: an empty 8 m × 8 m lot with one storey, a road along the front and a garden behind.
- **Surprise me with a template**: one of the seven templates, picked at random.
- **Or pick a template**: Bedroom, Living Room, Home Office, Kitchen, Bathroom, Studio Apartment or Two-Story Home, each with a small plan so you can see what you're choosing.

A template loads like any other: **Ctrl+Z** takes you back to the empty lot, and loading it earns no achievements. **Esc** or a click outside the box starts empty, in Home builder, at either step. Whatever you choose, the chooser doesn't come back. It doesn't appear when you open a shared link (that opens as a tour, see [[Saving, sharing and history|Saving-sharing-and-history]]), and it doesn't appear over a house you've already built.

### The Getting started card

In Home builder, once you've chosen, a **Getting started** card appears under the pills at the top right with five steps (in the game, the quick job's own hints take its place):

1. **Draw a room**: **Walls** switches to DESIGN and picks up the wall tool.
2. **Add a door**: **Door** picks up a door to put on a wall. From the keyboard it's placed in the room straight away, ready to move with the arrow keys.
3. **Furnish it**: **Furnish** switches to FURNISH.
4. **Walk through it**: **Explore** starts the walkthrough.
5. **Share it**: **Share** makes a share link.

![The Getting started card at the top right, with one of its five steps done](images/getting-started.png)

The next step shows a few tips that help with it. A step is ticked when you do it, however you do it: drawing walls or a zone, placing a door or a piece of furniture, walking through, sharing. Loading a template or a saved house doesn't tick anything, because those rooms aren't yours yet. The card remembers which steps are done, so a reload keeps the ticks. When all five are done it says "All done. Enjoy the house!" and doesn't appear again by itself. Press **✕** to put it away at any time.

### Bringing the card back

Open **View options** (the eye button at the end of the mode panel's lower row) and press **Tips**, at the right of the Quality heading. The card comes back with its tips and the steps you've already ticked, whether you dismissed it, finished it or never saw it. Its neighbours are **New**, for the What's new card below (hover over it to see which version of the app you're running), and **Keys**, for the list of keyboard shortcuts.

![View options open, with Tips, New and Keys at the right of the Quality row](images/view-options-help.png)

The card hides while you walk through the house and in photo mode. On a phone it's a single line above the dock with the next step and its button (see [[Phones and tablets|Phones-and-tablets]]).

![The editor on a desktop screen](images/editor-3d.png)

## Choosing your language

The editor speaks nine languages: **English**, **German** (Deutsch), **Turkish** (Türkçe), **French** (Français), **Simplified Chinese** (中文), **Japanese** (日本語), **Indonesian** (Bahasa Indonesia), **Spanish** (Español) and **Brazilian Portuguese** (Português). The first time you open it, it picks the first of these in your browser's language list (any Chinese setting opens in Simplified Chinese, any Portuguese one in Brazilian Portuguese), and English if none matches.

There are three places to change it:

- the **Language** list in the start chooser, on a first visit;
- the **Language** list at the top of the **House menu** (the **🌐** button beside the house's name, or the top of the side panels on the narrowest phones), with each language under its own name;
- **View options** (the eye button at the end of the mode panel's lower row), where the **Language** row has a button per language in two rows: **EN**, **DE**, **TR**, **FR**, **中文**, then **JA**, **ID**, **ES** and **PT**.

The whole editor switches at once, without a reload, and keeps that language on this browser from then on. Your houses don't change: see [Languages and your saves](Saving-sharing-and-history#languages-and-your-saves).

![View options, with the Language row's nine buttons from EN to PT under the Snapping switches](images/view-options-language.png)

What follows the language:

- Every label, button, notice, tip and achievement, the catalogue's item and colour names, and the names of the default floors ("Ground Floor") and of an untitled house.
- **Numbers, dates and ages**: "1.234,5" and "vor 3 Min." in German (Turkish, Indonesian, Spanish and Portuguese write numbers the same way), "1 234,5" in French, and a decimal comma in typed lengths in all six of these; in Chinese and Japanese a length typed with full-width digits is read too. Dates follow the language as well. Money stays in dollars, grouped the language's way ("$1.200" in German).
- The keys' names in the shortcut list and tooltips ("Strg" in German), and the walk keys on an AZERTY keyboard; see [[Keyboard shortcuts|Keyboard-shortcuts]].
- The **What's new** card, and the SVG and printed plans (see [[Export and print|Export-and-print]]). DXF files stay in English.

![The editor in Japanese, with the What's new card for 2.0.0 and the Seating tiles in the catalogue strip](images/editor-japanese.png)

The language is a setting of this browser, like metres or feet: it isn't part of the house and isn't sent in a share link, so a friend opening your link sees the editor in their own language. If you change it while touring a shared house, the change shows at once and is stored once the tour ends. This wiki is in English only.

## What's new after an update

When you come back after a new version has been published, a **What's new** card appears where the Getting started card sits, at the top right, with up to five lines on what the version added and its number. It shows once: close it with **✕**, and it doesn't come back by itself until the next version that adds something. **View options → Help → New** opens it again whenever you like.

![The What's new card for version 1.39.0, with five lines and "View options → Help brings this back."](images/whats-new.png)

It only greets someone who has been here before: a browser with a house you've built in it. A first visit gets the start chooser instead, and a shared link opens its tour without it. It waits while you're in EXPLORE or photo mode and shows when you come back to the editor. A version that only fixes things has no card. The card is in the language you've chosen. On a phone it opens as a sheet above the dock.

## The screen

| Where | What it is |
| --- | --- |
| Top left | The **lot badge**: the house name, how many floors it has and which one you're on. The button beside it opens the side panels (also **P**). |
| Top centre | **Stats**: items, floors, room size, cost against the house's funds ($25,000 to start), the save status ("Saved just now", or a warning if saving fails) and the **Share** button (the link icon), which copies a link to the house. |
| Top right | The **floor pill** (one button per floor, **+** to add one, **All** to show every floor) and the **walls pill**: the **2D** switch, then **Up**, **Cut** or **Down**. |
| Bottom left | **Build Tools**, called **Furniture** in FURNISH: the categories for the current mode (its header arrow folds it away), and the **Camera** pad. |
| Bottom centre | The **catalogue strip** for the chosen category, a page at a time. |
| Bottom right | The **mode panel**: the cost with the **Hard budget** switch under it, the three modes, and a row of buttons (Undo, Redo, speed up time, Surprise me, minimap, snap to grid, sounds, camera cones, walkers, View options). |

### Modes

- **DESIGN** shows the structure tools: **Openings** (doors, windows, stairs) and **Walls** (draw interior walls, paint, stamp room shapes). It opens the side panel's Build tab.
- **FURNISH** shows the furniture categories (Seating, Tables, Bedroom, Storage, Kitchen, Bathroom, Decor, Tech, Security, Outdoor, People). It opens the Buy tab.
- **EXPLORE** hides the build tools and walks you through the house in first person. Nothing in the house can be changed in EXPLORE: clicking or dragging an item only selects it. See [[Walkthrough|Walkthrough]].

Switching mode picks the matching side-panel tab; a tab you choose yourself afterwards stays until the next mode change.

### The side panels

The panels button (or **P**) opens a drawer with four tabs:

- **Build**: floors, Room Settings (name, width, depth, house shape, storey height, floor colour, floor-plan image), Walls & Floor patterns, Zones, Roof, Site.
- **Buy**: the full catalogue with search and category filters, Furniture Sets, and the Placed Items list.
- **Style**: Themes, Time of Day and weather, and the size panel for the selected item.
- **Manage**: Camera presets and Screenshot PNG, Layout actions (arrange, Surprise me, lock all, clear, export and share), Templates, Saved Layouts, Storage & backup, Statistics, Achievements and the Shortcuts card.

![The four side-panel tabs: Build, Buy, Style and Manage](images/drawer-tabs.png)

## Moving the camera

- **Mouse**: left-drag to orbit, right-drag to pan, wheel to zoom.
- **Camera pad** (bottom left): the up and down arrows tilt the camera, left and right orbit around the house, the slider zooms, and the centre button fits the room in view.
- **Presets**: Manage → Camera has Isometric, Top-down, Front, Corner and Fit to room. More on [[Views and tools|Views-and-tools]].
- **F** frames the selected item.

The walls pill decides what's in the way: **Up** shows every wall, **Cut** hides the walls facing the camera, **Down** lowers them all for a clear look at the floor. The **2D** button at the head of the pill switches to the top-down plan and back.

## Your first room

1. Open **Build → Room Settings** and give the house a name, a width and a depth (2–20 m each). Typed sizes apply when you press Enter or leave the field. Prefer feet? Switch **View options → m | ft** to **ft** and every length shows, and can be typed, in feet and inches (see [[Views and tools|Views-and-tools]]).
2. Press **FURNISH**, pick a category in the Furniture panel, and drag a tile from the catalogue strip onto the lot. It lands where you let go. Or click a tile to pick the item up: a see-through copy follows the mouse, and a second click on the lot places it.
3. Click the item to select it. A small editor opens beside it with Rotate, Mirror, Lock/Unlock, Copy and Centre, size sliders, a colour picker and **Demolish**.
4. New items are **locked** so you can't knock them by accident. Press **U** or **Unlock** in the editor, then drag the item or nudge it with the arrow keys. It locks again when you let go.
5. Made a mistake? **Ctrl+Z** undoes it (**Ctrl+Shift+Z** or **Ctrl+Y** redoes). Undo covers every change, including loading a template.

Prefer to start from something else later? **Manage → Templates** has Bedroom, Living Room, Home Office, Kitchen, Bathroom, Studio Apartment and a furnished Two-Story Home. Loading one over a house with work in it asks first, and Undo brings your house back.

## Install it as an app

The builder can be installed, so it opens in its own window without the browser's address bar and gets an icon of its own:

- **Chrome or Edge on a computer**: the install button at the right of the address bar, or the browser menu's install entry for this page.
- **Android**: the browser menu, then **Install app** or **Add to Home screen**.
- **iPhone and iPad**: Safari's **Share** button, then **Add to Home Screen**.

The installed app is the same site: it shares its saved houses with the browser you installed it from. Share links work as before: **Share** copies the link, so you don't need the address bar. On a computer with Chrome or Edge, the installed app can also open .json house files from your system's **Open with** menu (see [[Saving, sharing and history|Saving-sharing-and-history]]).

## Working offline

Once you've opened the builder online, it opens without a connection too, in the browser or as an installed app: it keeps a copy of its own files, checked against the published version before they're used. Your houses don't need the connection either, since they were always kept in your browser. Opening a share link offline works as long as the app has been opened online before.

### Updating

When a new version is published, a tab that's open while you're online fetches it in the background (a tab left open looks again about once an hour, when you come back to it). Once it's ready, a notice says **A new version is ready** with a **Reload** button. **Reload** saves your latest change first and then opens the new version; if the change couldn't be saved, it says so and doesn't reload. The notice waits for a quiet moment: never during a drag, while a question or dialog is open, while you type, in EXPLORE or in photo mode, or while you're drawing walls or placing an item. If you let it go, it comes back after half an hour, three times at most. You can always just reload the page yourself.

With several tabs of the builder open, updating one leaves the others on the version they started with. They then say **This tab is on an older version**, with the same **Reload** button. If an older tab tries to save over a house the newer version saved, it asks first (see [[Saving, sharing and history|Saving-sharing-and-history]]).

The copy of the app's files is not a copy of your houses: clearing it loses nothing, and clearing the site's data loses the houses as well. Keep a backup with **Manage → Storage & backup → Back up all**.

## Where to go next

- [[Building the house|Building-the-house]] for walls, doors, windows and paint, then [[Roof and dormers|Roof-and-dormers]] and [[Site and neighbours|Site-and-neighbours]] for the roof, the street and the neighbours.
- [[Rooms and zones|Rooms-and-zones]] to divide the house into rooms, and [[Tracing a floor plan|Tracing-a-floor-plan]] if you have a drawing to copy.
- [[Furnishing|Furnishing]] for everything about items, and the [[Catalogue|Catalogue]] for the full list.
- [[Templates, themes and sets|Templates-themes-and-sets]] for quick starts.
- [[Lighting, weather and time of day|Lighting-weather-and-time]] and [[Views and tools|Views-and-tools]] for how the house looks on screen.
- [[Keyboard shortcuts|Keyboard-shortcuts]] for the full list of keys.
