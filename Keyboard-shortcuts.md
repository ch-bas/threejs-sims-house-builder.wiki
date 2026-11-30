# Keyboard shortcuts

The editor has one table of keys: the shortcuts, the walkthrough, the **?** overlay and the **Shortcuts** card at the bottom of the Manage tab all read it, and so do the tooltips that name a key ("Show the 2D plan (2)"). The three tables below are that table, row for row, in the card's words.

## The ? overlay

Press **?** in the editor (Shift and the key with **/** on most keyboards) to see every shortcut over the scene, in three columns: Editing, Drawing walls and Walking through. **View options → Help → Keys** opens it too. Press **?** again, **Esc**, the **✕** or a click outside it to close it. While it's open, no key reaches the house behind it, so nothing changes by accident. It works in EXPLORE and in a shared-house tour too, but not while you walk through the house, in photo mode or while you type in a field. **Keys** isn't offered on a phone.

![The keyboard shortcuts overlay over the editor, in the Mac's key names](images/shortcut-overlay.png)

On a Mac the overlay, the card and the tooltips write the keys the Mac way: **⌘** for Ctrl, **⇧** for Shift, **⌥** for Alt, **Return** for Enter and **⌫** for Backspace. The editor itself takes Ctrl or ⌘ either way. Letter keys work with Caps Lock on, and shortcuts are ignored while you type in a text field.

## Other keyboards and languages

Since 2.0.0 the shortcuts fit the keyboard you type on, not only a US one:

- **Letter shortcuts go by the letter on the key.** **Ctrl+Z** is the key marked Z, wherever your layout puts it: on a German **QWERTZ** keyboard, a Turkish **Q** or **F** keyboard and a French **AZERTY** keyboard alike. The same goes for R, U, F, M, G, W, P, D, C, V and Y.
- **Walking goes by the key's place.** The four walk keys are the ones where W, A, S and D sit on a US keyboard, whatever is printed on them: on AZERTY that's **Z Q S D**, which the French sheet names as "ZQSD/WASD". In Chrome and Edge the hints read your keyboard and name the keys as they're printed on it.
- **The clock keys are the two keys to the right of P**: **[** and **]** on a US keyboard, **Ü** and **+** on a German one, **Ğ** and **Ü** on a Turkish Q. Typing **[** or **]** however your layout makes them (AltGr+8 and AltGr+9 on Windows QWERTZ, ⌥5 and ⌥6 on a German Mac) works too.
- **2** for the plan is the character 2 or the key marked 2, so on AZERTY the unshifted key (which types é) works. **?** is wherever your layout puts it: Shift+, on AZERTY.
- **Input methods are left alone.** While a Chinese, Japanese or other input method is composing text, the keys it uses (Space, Enter, letters, the arrows) go to it and never to the editor, the placement preview or the walkthrough, and Enter that ends a composition in a name field doesn't also save or submit it.

Key names follow the language you've chosen (see [[Getting started|Getting-started]]): in German the overlay and tooltips say **Strg**, **Umschalt** and **Entf**, in French **Maj** for Shift. A Mac keeps ⌘, ⇧ and ⌥ in every language. The tables below use the English names.

![The Shortcuts card in the Manage tab, with its Editing section in the Mac's key names](images/shortcut-sheet.png)

## Editing

| Action | Windows and Linux | Mac |
| --- | --- | --- |
| Undo | Ctrl+Z | ⌘Z |
| Redo | Ctrl+Shift+Z / Ctrl+Y | ⇧⌘Z / ⌘Y |
| Delete item or wall | Del / Backspace | Del / ⌫ |
| Duplicate | Ctrl+D | ⌘D |
| Copy | Ctrl+C | ⌘C |
| Paste | Ctrl+V | ⌘V |
| Rotate (Shift: 15°) | R / Shift+R | R / ⇧R |
| Nudge 0.1 m (Shift: 1 m) | Arrows / Shift+Arrows | Arrows / ⇧+Arrows |
| Lock / unlock | U | U |
| Focus on item | F | F |
| Next / previous item (scene focused) | Tab / Shift+Tab | Tab / ⇧+Tab |
| Open the item's editor (scene focused) | Enter | Return |
| Multi-select | Ctrl+click | ⌘+click |
| Close the top menu, cancel, then deselect | Esc | Esc |
| Select one item of a group | Alt+click | ⌥+click |
| Confirm a keyboard placement | Enter | Return |
| Put down the item on the pointer | Enter / Space | Return / Space |
| Put it down and keep placing | Shift+Enter / Shift+Space | ⇧+Return / ⇧+Space |
| Turn the item on the pointer (Shift: the other way) | R / Shift+R | R / ⇧R |
| Leave photo mode | Esc | Esc |
| 2D plan / 3D view | 2 | 2 |
| Dimension labels | M | M |
| Snap to grid | G | G |
| Signals / coverage | W | W |
| Time of day | [ / ] | [ / ] |
| Switch floor | PgUp / PgDn | PgUp / PgDn |
| Show / hide panels | P | P |
| Show / hide these shortcuts | ? | ? |

## Drawing walls

| Action | Windows and Linux | Mac |
| --- | --- | --- |
| Draw free of the angle steps and grid | Shift | ⇧ |
| Type a wall length | 0–9 | 0–9 |

## Walking through

| Action | Windows and Linux | Mac |
| --- | --- | --- |
| Walk | WASD / Arrows | WASD / Arrows |
| Sprint | Shift | ⇧ |
| Sit down / stand up | E | E |
| Free the mouse, again to leave | Esc | Esc |

**E** does what the prompt in the middle of the walk says: sit down or stand up, switch a lamp off or on at night, or switch a TV on or off at any hour. See [[Walkthrough|Walkthrough]].

## More about the editing keys

Deleting a selected interior wall removes it; deleting a selected outside wall hides it (bring it back from Wall visibility in the Paint panel). Nudging, rotating and resizing need the item unlocked: an arrow key or **R** on a locked item changes nothing, and a notice says how to unlock it. On a placed door or window, **R** turns it round on its wall, and **Shift+R** is refused with a reason, since it only faces along the wall. **U** works on the whole selection and can't be held down to flip back and forth. The nudge steps are metric whichever unit you've chosen; with feet and inches on, the card writes them as 4" and 3' 3". **Esc** closes the top menu or question first, then cancels what you're doing, then clears the selection. **W** only acts when the active floor has a Wi-Fi AP or an older CCTV Camera; the 3D camera cones have no key (use the camera-cones button in the mode panel). See [[Furnishing|Furnishing]], [[Views and tools|Views-and-tools]] and [[Wi-Fi and security planning|Wi-Fi-and-security-planning]].

A screen reader hears what a keyboard edit did: what Undo or Redo took back, where a nudged or turned item now stands, and that an item was locked or unlocked. See [[Accessibility|Accessibility]].

## Measuring

With the **Distance tool** on (View options), a point snaps to the nearest corner, centre or edge; hold **Shift** as you click to place it exactly where the pointer is. **Esc** puts the tool away. See [[Views and tools|Views-and-tools]].

## A walker's card

**Esc** closes an open walker card, and nothing else: the selection and an item in hand stay. See [[Furnishing|Furnishing]].

## Selecting from the keyboard

The 3D view and the 2D plan each take keyboard focus: Tab to them, or click them and press Tab. A cyan ring inside the edge shows that the scene has focus (a click alone never shows it).

| Action | Keys |
| --- | --- |
| Select the next item on the floor | Tab |
| Select the previous item | Shift+Tab |
| Move into the selected item's editor | Enter |
| Close the editor and go back to the scene (this clears the selection) | Esc |

Tab walks the floor's items the way the plan reads: rows from the top (the street side) down, each from left to right. A screen reader hears the item's name and its place in the order, for example "Sofa selected, 4 of 12.", and whether it's locked. While you step, focus stays on the scene, so the arrow keys, **R**, **U** and **Delete** act on the item you've reached. Past the last item (or before the first) Tab leaves the scene as usual, so the keyboard is never trapped in it. While you're placing an item, Tab and Enter belong to the placement.

![Keyboard selection: the 3D view with its focus ring and a selected sofa](images/keyboard-select.png)

## Placing from the keyboard

| Action | Keys |
| --- | --- |
| Move to a catalogue tile | Tab |
| Place the item in the middle of the room | Enter |
| Position it | Arrow keys (Shift for 1 m), R to rotate |
| Confirm / cancel | Enter / Esc |

## With the placement preview

After you click a catalogue tile, a see-through copy follows the mouse (see [[Furnishing|Furnishing]]). A click puts it down, and Shift+click puts it down and keeps another in hand, as **Enter** or **Space** and **Shift+Enter** or **Shift+Space** do. **R** turns it 90°, **Shift+R** the other way, and **Esc** puts it back without placing.

## In a question

While the editor asks you something, these keys answer it and don't reach the house behind it:

| Action | Keys |
| --- | --- |
| Press the highlighted button | Enter |
| Cancel | Esc |
| Move between the buttons | Tab |

## Side panels

| Action | Keys |
| --- | --- |
| Show or hide the keyboard shortcuts | ? |
| Show or hide the side panels | P |
| Next / previous tab (Build, Buy, Style, Manage), with a tab focused | Right arrow / Left arrow |
| First / last tab | Home / End |
| Select a Placed Items row | Tab to it, then Enter or Space |
| Remove the focused Placed Items row | Delete or Backspace |
| Reach the item editor or a notice with a button while the panels are open | Tab |
| Close the item editor, then the panels | Esc, then Esc again |

The tabs are a single Tab stop: Tab lands on the open tab, the arrow keys move between tabs and open the one they reach, and they don't nudge the selection while a tab has focus. Deleting a focused row removes that row, whatever is selected, and focus moves to the next row. See [[Accessibility|Accessibility]].

## Moving between options

The walls pill's **Up**, **Cut** and **Down**, Paint's tabs, **Apply To** and **Side A / Side B / Both**, the Weather buttons, and in View options the **m | ft** switch and **Quality**, are each one Tab stop. Use the arrow keys to move between their options. Holding an arrow key moves one step, not several.

## Getting started and the start chooser

| Action | Key |
| --- | --- |
| Start empty from the start chooser | Enter (it starts focused), or Esc |
| Move through the chooser's buttons and templates | Tab / Shift+Tab |
| Press a Getting started step (Walls, Door, Furnish, Explore, Share) | Tab to it, then Enter or Space |

**Door** pressed from the keyboard places a door in the room, selected, so the arrow keys move it; Enter confirms and Esc cancels, as under Placing from the keyboard, and focus then comes back to the card. Holding Enter on a step presses it once. **View options → Help → Tips** brings the card back. See [[Getting started|Getting-started]].

## In a length field

With **ft** chosen in View options, length fields take `12'6"`, `12'-6"`, `6 1/2"`, `12.5 ft` or `3.5 m`, and a bare number is in feet. Enter or leaving the field applies the value. In Room Settings, **Up** and **Down** step the width and depth by 6 inches, one step per press. See [[Views and tools|Views-and-tools]].

## More drawing keys

| Action | Key |
| --- | --- |
| Place the typed wall length, the way the preview points | Enter |
| Close the length field and keep the wall you're drawing | Esc |
| End the current wall chain | Esc |
| Leave the wall tool | Esc again, or Walls |
| Put a room stamp back | Esc |
| Stop the distance tool (View options) | Esc |
| Stop drawing zones, which also takes the handles off a zone | Esc |
| Apply the length typed while calibrating a traced plan | Enter |
| Close the calibration's length field and pick the points again | Esc |

The length field takes digits and a point or a comma. With a wall started, digits go to the length field, so **2** types a 2 instead of switching to the plan. See [[Rooms and zones|Rooms-and-zones]].

## Photo mode

| Action | Keys |
| --- | --- |
| Move between Take photo, Save to album, Album and Done | Tab / Shift+Tab |
| Press the focused button | Enter or Space |
| Close the album, if it's open | Esc |
| Leave photo mode | Esc (again, if the album was open) |

Every other shortcut is off while photo mode is on, except the walking keys during a walkthrough. See [[Views and tools|Views-and-tools]].

## More walkthrough keys

Besides the Walking through table: look around by moving the mouse (after clicking the view), **E** also switches the lamp in reach off or on at night, **PgUp** and **PgDn** change floor and land you at the stairs, and **[** and **]** change the hour. The first **Esc** frees the mouse pointer and the second leaves the walkthrough.

While you walk, the other single-key shortcuts, and copy, paste and duplicate, are switched off so walking forward doesn't toggle anything. Undo and redo still work. See [[Walkthrough|Walkthrough]].

## While dragging

Shortcuts that change the house (undo, delete, rotate, nudge, duplicate, paste, switching floor or view) wait until you drop the item or the wall. View keys such as snapping, labels and time of day work during a drag.

| Action | Key |
| --- | --- |
| Move a wall free of the 15° steps and the 0.1 m grid | Hold Shift |
| Put a dragged wall back | Esc |
