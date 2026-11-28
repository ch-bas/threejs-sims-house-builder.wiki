# Accessibility

The editor follows a few of your system settings and works with the keyboard and a screen reader as well as the mouse. This page covers what that means in practice.

Questions open in a dialog inside the editor. Focus moves into it and stays there, **Enter** presses the highlighted button, **Esc** cancels, and keys you press don't reach the house behind it. For anything destructive the safe answer starts highlighted.

The **start chooser** on a first visit is a dialog too: focus starts on **Start empty**, Tab stays inside it, and **Esc** starts empty. The templates are a list of buttons, each named after its template.

## Reduced motion

Turn on your system's "reduce motion" setting (on a Mac: System Settings → Accessibility → Display → Reduce motion; on Windows: Settings → Accessibility → Visual effects → Animation effects off) and the scene stops its ambient movement:

- **Rain and snow** hang still in the air instead of falling.
- **Walkers** stand where they appear instead of wandering about, so they don't go out into the garden or to the table either.
- **Camera cones** stop sweeping. They still turn red when a person is in view.
- **The camera** stops as soon as you let go instead of gliding to a stop, and the camera presets, **Fit**, **F** (Focus) and switching floors cut straight to the new view instead of gliding there.
- In the [[Walkthrough|Walkthrough]], sitting down and standing up happen in one step, without the ease.
- The achievement notice and the saving icon don't pulse.
- On an Android touch screen, nothing vibrates (see [[Phones and tablets|Phones-and-tablets]]).

The editor follows the setting live: you don't need to reload. Everything else, including the weather, walkers and cones themselves, stays as you set it; see [[Lighting, weather and time of day|Lighting-weather-and-time]] and [[Views and tools|Views-and-tools]].

## High-contrast mode

In Windows' high-contrast (Contrast themes) mode, the system replaces the app's colours with its own, which used to make the chosen option look like all the others. Now the selected walls mode (**Up**, **Cut**, **Down**), the current mode and tool, the open side-panel tab, the chosen options in a group and every switch that's on are drawn in the theme's highlight colours with an outline, and a switch draws its knob on the side that matches its state. Keyboard focus rings use the highlight colour too. None of this changes anything outside high-contrast mode.

## Readable panels

The glass panels are dark enough that their text stays readable over the grass, the sky and white walls: labels, prices, highlighted and hovered tools, the Demolish button and the panels button all reach a contrast of at least 4.5:1. The warning and over-budget chips in the header show their labels at full strength. Disabled buttons turn neutral and outlined, so they don't look like the main action, while a selected option keeps a tint. Locked achievements stay readable, marked by the lock and a dashed border.

## The keyboard

- **The side-panel tabs** (Build, Buy, Style, Manage) are one Tab stop. Once a tab has focus, the **left** and **right arrow** keys move to the previous or next tab and open it, and **Home** and **End** go to the first and last. The next Tab moves on to the panel's controls.
- **The Placed Items list** (Buy tab): every row can be reached with **Tab**; press **Enter** or **Space** to select its item, or **Delete** to remove that row, after which focus moves to the next row. The rotate and remove buttons beside it follow.
- **Option groups**: the walls pill's **Up**, **Cut** and **Down**, Paint's tabs, **Apply To** and the wall-side buttons, the Weather buttons, the **m | ft** switch (a radio group named "Length units") and the **Quality** choice in View options (a radio group named "Render quality") are one Tab stop each, and the arrow keys move between their options. Holding an arrow moves one step.
- **With the panels open**, **Tab** reaches the item editor and notices with a button, and **Esc** closes the item editor before the panels.
- **Focus** stays in a sensible place: it no longer drops to the top of the page after placing an item, Esc, Demolish, removing a row, closing the panels or pressing Undo on a notice. Closing a notice from the keyboard puts it back where it was.
- The custom colour well and the set and zone name fields show a focus ring.
- **Items in the scene** can be selected from the keyboard. Tab to the 3D view or the 2D plan (or click it and press Tab), and a cyan ring shows it has focus. **Tab** and **Shift+Tab** then step through the floor's items, row by row as the plan reads, and the arrow keys, **R**, **U** and **Delete** act on the one you reach. **Enter** moves into its editor. Past either end, Tab moves on out of the scene, so the keyboard is never trapped.
- **Catalogue tiles** can be placed from the keyboard: Tab to a tile, Enter to place the item in the middle of the room, the arrow keys to position it. See [[Keyboard shortcuts|Keyboard-shortcuts]].
- **The Getting started card**: each step's button arms its tool. From the keyboard, **Door** places a door in the room, selected and ready to move with the arrow keys, and focus comes back to the card afterwards. Holding Enter presses a step once, so it never places a second door. Dismissing the card with **✕** moves focus to the current mode's button in the mode panel.
- **The shared-house tour**: the bar's buttons (**Walk through**, **Keep a copy**, **Build your own**) are ordinary buttons, and holding Enter presses each once. So does the header's **Share** button.
- **P** opens and closes the side panels, and **2** switches between 3D and the [[2D plan|The-2D-plan]].
- **?** opens an overlay of every keyboard shortcut (also **View options → Help → Keys**). It's a dialog: focus moves into it and stays there, its title is read first, and **Esc**, **?** or the close button shut it and put focus back where it was. No other key reaches the editor while it's open.
- **The Shortcuts card** at the bottom of the Manage tab lists every key from the same table the editor uses, with ⌘, ⇧ and ⌥ on a Mac, and tooltips name their key from it too, for example "Show the 2D plan (2)".
- **The Android back gesture** closes what's open, in the order **Esc** would: a question or dialog, then the side panels, then the item sheet (see [[Phones and tablets|Phones-and-tablets]]).

The full list is on [[Keyboard shortcuts|Keyboard-shortcuts]]. The walkthrough's mouse look needs a mouse or a touch screen.

## Screen readers

- Every field in the side panels has a name: Paint's tab rows, the wall, floor and roof colours, the search and filter boxes, the layout and floor names, and the room-shape width and depth sliders, which read out their size in metres, or in feet and inches with **ft** chosen. The wall tool's length field is named "Wall length in metres" or "Wall length in feet and inches".
- The Getting started card is a section headed "Getting started"; a done step is read with "(done)" after it, and the **✕** is named "Dismiss getting started". On a phone the line reads its count as, for example, "1 of 5 done".
- In a tour, the house's name is a status line, and the bar is a group named "Shared house". The header's link icon is named "Share a link to this house".
- The 3D view is announced as "3D view of *house name*", and the 2D plan as "Floor plan of *house name*, *floor*", each with a description of the keys: "Tab and Shift+Tab step through the items on this floor. Enter opens the selected one." Both pass keys through to the editor rather than reading the page with them.
- Each item reached with Tab is announced in a status line, for example "Sofa selected, 4 of 12.", with "Locked." on a locked item.
- **Keyboard edits are spoken** in the same polite status line:
  - **Undo** and **Redo** say what they took back or put back, for example "Undone: move Sofa on Ground Floor.".
  - After a nudge with the arrow keys or a turn with **R**, the line says where the item now stands, measured to the nearest outer walls by compass side (north is the street, as on the plan), so it reads the same from any camera angle: "Sofa, 2.4 m from the west wall, 1.1 m from the north wall, turned 90°." A door or window is "in the north wall"; an item outside is "in the garden, 1.2 m from the east wall", and one in the recessed entrance "in the porch". If the item now collides, the reason follows. Holding an arrow key, or pressing it several times in a row, speaks once, when the item comes to rest. Turning a selection of several items says "3 items turned 90°", and how many locked ones stayed.
  - **U** says "Sofa locked." or "3 items unlocked.".
  - Pinning a measurement says "Pinned 2.70 m on the plan".
  - Notices such as a refusal or "Removed Sofa" are spoken as notices, not repeated here, and dragging with the mouse stays silent.
- The panels button says whether the panels are open, and the side-panel tabs are announced as tabs, with the one that's open marked as selected.
- The **2D** switch at the head of the walls pill is announced as "2D plan", pressed while the plan is showing.
- Catalogue tiles say the item's name as well as its price. **Sloped site** and **Recessed entrance** are switches named after their label, the drawer's **All** button says whether it's on, and the floor buttons say the floor's name. Selected item colours are announced as selected.
- Each achievement says Locked or Unlocked, and the bar reads as a progress bar; the Challenges section has its own heading and its own progress bar, "Challenges completed".
- A walker's card is a labelled region ("Ash, a walker") with its need bars, and **Esc** closes it without touching the selection. The room row's arrow buttons are named "Move the room west" and so on, and on a phone the mirror glyphs are named too.
- The photo presets say their hour and weather, for example "Golden hour, 17:00 · Clear", and the chosen one is marked as pressed.
- In the Placed Items list, the selected row is marked as current, the lock, mirror and collision icons are named, and the buttons say what they act on, for example "Rotate Sofa" and "Remove Sofa".

## Words and units

The app writes in British English ("colour", "catalogue", "metres") and always puts a space before a unit: "2.5 m", "10 m × 8 m". In feet and inches it writes the marks the usual way, as in 8' 2" or 19' 8" × 16' 5", and areas as "135 sq ft"; the choice is in View options (see [[Views and tools|Views-and-tools]]). Ages are spelled out, "3 min ago" or "2 h ago", so they can't be read as metres.
