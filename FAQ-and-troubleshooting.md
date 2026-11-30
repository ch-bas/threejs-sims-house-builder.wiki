# FAQ and troubleshooting

## General

**Do I need an account? Is my house uploaded anywhere?**
No. The app is a static web page. Your house is stored in your browser's local storage, and a share link carries the house inside the link itself. Your house is never sent to a server, and the site's Content-Security-Policy stops the page from loading anything from other sites. Since 2.0.0 the live site sends one thing: an anonymous visit count, with nothing of the house in it, which you can turn off (see below).

**Which browsers work?**
Current desktop versions of Chrome, Edge, Firefox and Safari, and their mobile versions, with WebGL and hardware acceleration enabled. If the 3D view can't start, you'll see "WebGL Not Available" with suggestions: enable hardware acceleration, update your graphics drivers, or try another browser.

**Can I install it as an app?**
Yes. In Chrome or Edge on a computer, use the install button in the address bar; on Android, the browser menu's **Install app** or **Add to Home screen**; on an iPhone or iPad, Safari's **Share → Add to Home Screen**. It then opens in its own window with its own icon. It's the same site underneath: it keeps its houses in the browser you installed it from. On a computer it can also open .json house files. See [[Getting started|Getting-started]].

**Does it work offline?**
Yes, once you've opened it online in that browser (installed or not): it keeps a copy of its own files and opens from it without a connection. Your houses were always kept in the browser, so they're there too. A new version arrives the next time you reload while online. See [[Getting started|Getting-started]].

**Is the offline copy a backup of my houses?**
No. It holds only the app's own files. Your houses live in the browser's site storage, and clearing the site's data removes both. Use **Manage → Storage & backup → Back up all** to keep a copy that survives.

**Where's my house if I switch computer or browser?**
Local storage belongs to one browser profile on one machine. Send yourself a share link, or export a JSON file and import it there (or drop it on the page). To move everything at once, use **Manage → Storage & backup → Back up all** and **Restore…**. See [[Saving, sharing and history|Saving-sharing-and-history]].

**Does clearing my browsing data delete my houses?**
Yes, if you clear the site's data or cookies. Keep what matters with **Manage → Storage & backup → Back up all** first, or export a house as JSON. Private or incognito windows forget everything when they close. Clearing the site's data also empties the photo albums, which the backup doesn't hold: download the photos you want to keep first.

**Why don't the neighbours, the roof or the slope show on the plan?**
They're 3D only. The 2D plan and the plan exports draw floors: walls, openings, items, stairs, zones and coverage. See [[Site and neighbours|Site-and-neighbours]] and [[Roof and dormers|Roof-and-dormers]].

**How do I walk upstairs or out into the garden?**
In EXPLORE, walk onto the stairs to climb them, or press PgUp and PgDn (on a touch screen, the floor buttons beside the thumb stick). Walk through any outside door to go out onto the lot. See [[Walkthrough|Walkthrough]].

**Can I work in feet and inches?**
Yes. Open **View options** (the eye) and switch **m | ft** to **ft**. Every length and area on screen, and the SVG, print and blueprint, then use feet and inches, and length fields take `12'6"`, `12'-6"`, `6 1/2"` or `12.5 ft`. The choice is remembered in this browser, not in the house. The DXF stays in metres. See [[Views and tools|Views-and-tools]].

**The start chooser or the Getting started card is gone. How do I get it back?**
Both appear by themselves once, on a first visit. The chooser's templates are also in **Manage → Templates**. The card comes back from **View options → Getting started**, with the steps you've already done ticked. See [[Getting started|Getting-started]].

**How do I open a house file someone sent me?**
Drag it onto the page from your desktop or downloads, or use **Import** in **Manage → Layout actions**. A backup file dropped on the page restores like **Restore…**: it only adds what this browser lacks. See [[Saving, sharing and history|Saving-sharing-and-history]].

**My achievements are gone.**
Achievements are kept in the browser, not in the house, so a different browser or cleared site data starts them again. See [[Achievements and statistics|Achievements-and-statistics]].

**Can I import my own 3D models?**
No. The catalogue's items are built by the app. You can export the whole building as a GLB to use elsewhere.

**What third-party code and assets does the app use, and under which licences?**
The app is MIT-licensed. The site publishes [third-party-licenses.txt](https://ch-bas.github.io/threejs-sims-house-builder/third-party-licenses.txt), written with every build: the licence of each package that reaches your browser, of the fonts (Sora and Nunito) and of the people model.

**Why don't I see What's new after an update?**
The card greets a returning visit only: a browser with a house you've built, opened after a version that added something. It doesn't show on a first visit (the start chooser does), when you open a shared link, or after a version that only fixed things, and it shows once per version: once closed, it waits for the next one. In EXPLORE or photo mode it waits until you're back in the editor. A tab still on the old version shows it only after it reloads into the new one. **View options → Help → New** opens it whenever you like. See [[Getting started|Getting-started]].

**Which languages is the editor in?**
Nine: English, German, Turkish, French, Simplified Chinese and Japanese since 2.0.0, and Indonesian, Spanish and Brazilian Portuguese since 2.1.0. A first visit opens in your browser's language if it's one of these, and in English otherwise. To change it, pick it from the **Language** list in the **House menu** (the **🌐** button beside the house's name), or open **View options** (the eye at the end of the mode panel's lower row) and press **EN**, **DE**, **TR**, **FR**, **中文**, **JA**, **ID**, **ES** or **PT**; on a phone, View options is in the **⋯** tray. The choice is kept in this browser. See [[Getting started|Getting-started]].

**Will switching language change my house?**
No. Saves, share links, house files and backups are the same in every language: the names the editor makes up ("Ground Floor", "Sofa", "Untitled Home") are stored in English and shown translated, and names you typed stay as you typed them. A house built in German opens unchanged in Japanese, and a share link opens in the visitor's own language. See [Languages and your saves](Saving-sharing-and-history#languages-and-your-saves).

**Why is my DXF (or CSV) still in English?**
On purpose. The SVG, the blueprint and the print to scale follow the editor's language, but the DXF stays English so it reads the same in every CAD program, and the CSV files, the JSON, the GLB and the USDZ are language-neutral like the saves. See [[Export and print|Export-and-print]].

**Why is the wiki only in English?**
The editor is translated, but this wiki describes every feature in detail and changes with every release, so it's kept in one language, where it can stay complete and correct. The editor's own help (the tips on the Getting started card, the What's new card, the **?** shortcut list and every notice) is in your language. Screenshots on these pages are in English, apart from the ones that show another language on purpose.

**My keyboard isn't a US one. Do the shortcuts work?**
Yes. Letter shortcuts go by the letter printed on the key (Ctrl+Z is the key marked Z on QWERTZ, Turkish and AZERTY keyboards alike), the walk keys by their place (Z Q S D on AZERTY), and the clock keys are the two keys right of P. A Chinese or Japanese input method keeps the keys it's composing with. See [[Keyboard shortcuts|Keyboard-shortcuts]].

**What does the anonymous visit count count?**
Since 2.0.0 the live site at ch-bas.github.io counts visits with [GoatCounter](https://www.goatcounter.com/). The app sends the count itself, with no GoatCounter script on the page, no cookie set or sent, and nothing stored to recognise you. Exactly this is sent:

- **One page view per visit**, as the path `/` for the editor or `/tour` for a share link, with the page title "House builder" or "Shared house tour".
- **The site you came from**, if you followed a link from another site: its address only (such as `https://example.org`), never the page on it.
- **Your screen's width** in pixels, as GoatCounter's own script would send it.
- **A few actions, each at most once per visit**, by a fixed name: starting EXPLORE, taking a photo, opening AR or saving a USDZ, saving a backup, making a share link, and loading a template.

Never sent: your house, its name or anything in it, the page address or its `#` part (a share link carries the whole house there, which is why a shared visit counts only as `/tour`), your achievements or settings, or any id. Like any web request, it reaches GoatCounter's server with your IP address and your browser's user agent; GoatCounter's own privacy policy covers what it does with them.

Nothing at all is sent when your browser sends **Do Not Track** or **Global Privacy Control**, while you're offline (nothing is queued for later, and a failed send isn't retried), from an automated browser, when the app runs anywhere but the live site (a local copy, for instance), or when you've turned it off.

**How do I turn the visit count off?**
Untick **Anonymous usage count** in **Manage → Storage & backup**, under the Backup buttons. It stops at once, even if the browser can't store the choice, and stays off in this browser. Turned off during a shared-house tour, the choice is stored when the tour ends, since a tour writes nothing to your storage before then. Setting Do Not Track or Global Privacy Control in your browser has the same effect everywhere.

![The Storage & backup card, with the Anonymous usage count switch under the Backup buttons: "Counts visits and a few actions, anonymously: no cookies, no house data."](images/usage-count-switch.png)

**Is there a list of the keyboard shortcuts?**
Press **?** (or **View options → Help → Keys**) for an overlay of all of them, with ⌘ and ⇧ on a Mac. See [[Keyboard shortcuts|Keyboard-shortcuts]].

**Can I see the house in AR?**
On an iPhone or iPad, yes: **Manage → Export / share → 📱 View in AR**, then **Open in AR**, shows the house at table size in AR Quick Look. AR Quick Look is Apple's and is only on iPhone and iPad. On a computer, **📦 Download USDZ** saves the same model to send to one; Android phones get neither button. See [[Export and print|Export-and-print]].

**"A new version is ready": is my house safe if I press Reload?**
Yes. **Reload** saves your latest change first and only then reloads; if the save fails it says so and doesn't reload. "This tab is on an older version" means another tab has already updated: reload this one too. See [[Getting started|Getting-started]].

## The game

**How do I switch between the game and the free builder?**
Press the **🌐** button beside the house's name to open the **House menu**, and choose **Game** or **Home builder**. Each mode keeps its own house, so switching back brings yours back. Not in EXPLORE. See [[Architect career|Architect-career]].

**Where did the plan exports, dimensions and Wi-Fi go?**
The game hides the professional planning tools. Switch **Show every tool** on in the House menu, or play in **Home builder**, which always has them.

**A catalogue tile is greyed out with "Lv 3".**
Your architect level hasn't opened it yet. Hand over houses to earn reputation; the career screen in **Manage** says what the next level opens. Home builder has every item.

**I handed over a house and was paid nothing.**
The clients refused it: a house with no toilet, no way in from outside, a storey no stairs reach, nothing to cook or eat with, or nowhere to wash can't be lived in. A house already handed over, a copy of it, and a daily brief played again don't pay either.

**Will a backup keep my career?**
Yes. **Back up all** carries the career and both modes' houses; restoring it adds the finished houses this browser lacks. See [[Saving, sharing and history|Saving-sharing-and-history]].

## Editing

**Why can't I put a pocket door in an outside wall?**
A pocket door slides into a cavity inside the wall, and the outer walls have none: put it in an interior wall. Both pocket and barn doors also need a door's width of clear wall beside the opening for their pocket or rail; the refusal says what's in the way (the end of the wall, another wall, the porch, or another door or window). Mirror sends the track to the other side. See [[Building the house|Building-the-house]].

**Why don't the walkers use the bunk bed or the cot?**
Walkers sleep sitting up, so the lower bunk has no headroom for them, and the cot is a baby's: both are there to furnish a room. They do use the single bed, the day bed, the loveseat, the recliner, the dining bench, the sun lounger, the hammock and more; see [[Furnishing|Furnishing]].

**I can't click the counter under a wall cupboard on the plan, or the cupboard over it.**
On the plan, a click selects the unit standing on the floor first. Click it again, once it's selected, to select the wall cupboard, cooker hood, boiler or mirror cabinet over it, and again to go back. In 3D you can click either directly.

**An item won't move, turn or resize.**
It's locked. Items lock themselves when placed and after every drag. Select it and press **U** or **Unlock** in the item editor. See [[Furnishing|Furnishing]].

**An item has turned red and see-through.**
It overlaps another item, a wall, a stairwell opening, the porch or the cut corner of an L-shaped house ("Part of it is outside the room."), or (for a garden item) part of it is inside the house. Move it until the tint goes. The item editor (in a red box at the top) and the Style tab say which, and the Placed Items list marks every colliding item with ⚠.

**Can I draw walls on the 2D plan?**
Yes. Press **Walls** in DESIGN mode and click or tap on the plan. Click an interior wall to select it, then use **Demolish wall** in the Paint panel or **Delete**. See [[Rooms and zones|Rooms-and-zones]].

**How do I move a wall I've already drawn?**
Select it and drag it, or drag the round handle on either end. Joined walls, doors, windows and hung decor come along, and one Undo takes it all back. In 3D the first press only selects the wall; on the 2D plan in DESIGN mode you can drag it straight away, with the mouse or one finger. See [[Rooms and zones|Rooms-and-zones]].

**A wall won't move: "Painting would end up over Door".**
The move would leave a picture, mirror, shelf or clock hanging over a door or window. Move the decor or the opening first, then move the wall again.

**The 2D plan is too small to tap on my phone.**
Pinch to zoom in on the plan, drag empty floor to pan, and double-tap empty floor to fit it again. With a mouse, use the wheel. See [[The 2D plan|The-2D-plan]].

**How do I turn an item on a touch screen?**
Twist two fingers on it in 3D: it turns in 15° steps. Or press **Rotate** in the item sheet. A locked item has to be unlocked first.

**Can I pick items without a mouse?**
Yes. Tab to the 3D view or the plan, then **Tab** and **Shift+Tab** step through the floor's items and **Enter** opens the selected one's editor. See [[Keyboard shortcuts|Keyboard-shortcuts]].

**How do I turn the vibration off?**
On an Android phone or tablet, the vibration switch is beside the sound switch (in the **⋯** tray on a phone). iPhones and iPads never vibrate. See [[Phones and tablets|Phones-and-tablets]].

**What happens if I switch windows in the middle of a drag?**
The drag is cancelled and the item goes back to where it was, so it's never left stuck to the pointer.

**How do I make a wall an exact length?**
With the wall started, type the length and press Enter, or press **Type length** on the chip. With feet and inches chosen, type it as `12'6"` or `12.5 ft`. See [[Rooms and zones|Rooms-and-zones]].

**My wall won't go where I point it.**
It turns in 15° steps and lands on a 0.1 m grid. Hold **Shift** to draw it free.

**Can each side of a wall have its own colour?**
Yes. On an interior wall, select it and choose **Side A** or **Side B** in the Paint panel; each side takes its own pattern too, such as Tile on the bathroom side. For the outside walls, the Paint panel's **In / Out** switch paints the rooms' side or the facade. See [[Building the house|Building-the-house]].

**I painted the outside brick, but I only see the plaster.**
The walls pill's **Cut** and **Down** show the walls from the room side. Choose **Up** to see the facade, or switch **In / Out** back to **In** if you meant to paint the inside. **Match inside** (the undo-arrow beside the switch, with **Out** on) gives the facade the inside finish again.

**How do I put in a double door, a sliding door or an archway?**
Pick it from **Openings** in DESIGN mode, or select a door you've placed and choose another **Type** in its editor. Windows come as **Panes**, **Tall** or **Fixed** in the same way. See [[Building the house|Building-the-house]].

**Can a door open outwards?**
Yes: select it and choose **Opens → Outward**. Sliding doors and archways don't swing, so they have no such row.

**A door's swing is amber on the plan.**
Something stands where the door swings open. The door's editor names it. It's only a warning: move the item, turn or mirror the door, or set it to open the other way if you'd like it clear.

**How do I fence the garden?**
Pick up a **Fence Section** (FURNISH → Outdoor) and drag along the line you want: one drag lays the whole run. Start the next run at the end of the last one to turn the corner. Hedges and stepping stones work the same way. See [[Furnishing|Furnishing]].

**My fence run wasn't laid: "The run would stand in the…".**
A section would stand in something already in the garden. Draw the run clear of it, or move the item first. Sections that would stand in the house or the porch are simply left out, so a run drawn across the house goes round it.

**Why won't the furniture snap flush against my partition?**
**Snap to walls** (View options) pulls furniture against partitions that run straight north–south or east–west, not against angled ones, and not when the item stands in a doorway of that partition.

**Can one room have a different floor?**
Yes. Name the room as a zone, then set a pattern and colour on its row in **Build → Zones**. See [[Rooms and zones|Rooms-and-zones]].

**How do I make an L-shaped house?**
**Build → Room Settings → House shape**. Since 2.1.0 it takes any roof, flat, gable or hipped, but no dormers, so remove any dormers first. See [[Building the house|Building-the-house]].

**I can't add a dormer.**
Dormers need a gable or hipped roof on a rectangular house. On an L-shaped house **Add dormer** is greyed out: set **House shape** back to **Rectangle** first. A roof takes six dormers at most.

**How do I make the roof steeper, or turn the ridge?**
**Build → Roof**: the **Pitch** slider (with its angle in degrees) for a gable or hipped roof, and **Ridge** for a gable. Dormers move to the turned slopes and come back when you turn it back. See [[Roof and dormers|Roof-and-dormers]].

**I can't turn the ridge north–south.**
The house has a **West** or **East** neighbour in **Build → Site**. A terrace keeps its ridge along the street, so its eaves don't run into the attached houses. Switch those neighbours off to turn it.

**A dormer disappeared when I changed the pitch.**
It doesn't fit on a slope that shallow. It's still in the list, and comes back when you raise the pitch or make the dormer lower.

**A zone has no handles.**
It was made from a closed room and follows its walls. Move the walls to change it. See [[Rooms and zones|Rooms-and-zones]].

**A closed room isn't listed.**
Check the walls really meet: a gap leaves the space open. A room a zone already stands on has its name, and a floor with over 120 walls isn't searched for rooms. See [[Rooms and zones|Rooms-and-zones]].

**How do I change a zone without redrawing it?**
Press **Draw zone**, click the zone, and drag its handles or its middle. A zone that follows its walls changes when you move the walls. See [[Rooms and zones|Rooms-and-zones]].

**A zone's area is smaller than its width times its depth.**
It crosses a recessed porch. The porch is outside the house, so its area is left out.

**There's a rail round the stairwell upstairs. Can I remove it?**
No: it comes with every stairwell, as a guard against the drop. It's left open where the stairs arrive and along walls, and it hides with the walls on **Down**. See [[Floors and stairs|Floors-and-stairs]].

**A stair says it's short of headroom.**
The flight has less than 2 m of clear height, usually because the storey is low or the stairwell is short. It's a warning, not a refusal. See [[Floors and stairs|Floors-and-stairs]].

**A stair says "This flight leads nowhere".**
It stands on the top storey, so there's no floor for it to reach. Add a floor above, or move the stair down a floor. Until then it stops just under the roof.

**A garden item floats above my sloped lot, or sinks into it.**
Garden items (FURNISH → Outdoor) on the ground floor stand on the slope. Other furniture placed outside the house stands at the ground floor's level, so put garden furniture from the Outdoor category out there. See [[Site and neighbours|Site-and-neighbours]].

**I can't place a tree (or a fence, or a pool) upstairs.**
Garden items only go on the ground floor. Their tiles say so on upper floors.

**I removed something by mistake.**
Press **Undo** on the "Removed…" notice, or Ctrl+Z. See [[Furnishing|Furnishing]].

**I can't change anything: controls say "Not while exploring".**
EXPLORE never edits the house. Press **DESIGN** or **FURNISH** to go back to editing. See [[Walkthrough|Walkthrough]].

**Dragging an item in EXPLORE doesn't move it.**
That's on purpose: in EXPLORE, in 3D as on the plan, a click or a drag on an item only selects it. Switch to DESIGN or FURNISH to move it.

**I can't sit on a seat I can see.**
It's behind a wall or a partition, or you're outside looking in through a window. Walk round to its side of the wall. See [[Walkthrough|Walkthrough]].

**Arrange put things where I didn't expect.**
On a floor with zones, Arrange keeps each room's furniture in its zone and packs the rest into the space left over. Lock anything you want left alone. See [[Furnishing|Furnishing]].

**A purchase asks whether to go over budget.**
The house has its own funds, $25,000 unless you've set them (see [[Budget|Budget]]). You can go over them; the app just checks first.

**Some catalogue tiles are greyed out and say "Over budget".**
The [[hard budget|Budget]] is on for this house, and those items cost more than you have left. Clicking one shows the reason. Demolish something to get 80 % of its price back, or switch the hard budget off under the money readout in the mode panel.

**How do I give a house more (or less) money?**
Switch on the **Hard budget** in the mode panel; a **Funds** field appears beside it. Type the amount, from $100 to $100,000,000, and press Enter. The funds belong to the house and stay set when you switch the hard budget off again. See [[Budget|Budget]].

**How do I choose a colour before placing a sofa?**
Click one of the small dots in the corner of its catalogue tile (on a touch screen, tap the round colour button until it shows the colour you want), then place it as usual. Only some items have colours; you can still recolour any item after placing it. See [[Furnishing|Furnishing]].

**Why does Statistics give my kitchen only three stars?**
Room scores check five things: enough decor for the room's size, a window on its walls, a lamp, no collisions, and furniture covering under 70 % of the floor. The line under the room says which it's missing. A zone gets scored only once its furniture makes a room, such as a fridge, a stove and a counter for a kitchen. With **Draw zone** on, click the zone on the plan and the chip at the top says what would earn more stars. See [[Achievements and statistics|Achievements-and-statistics]].

**My kitchen doesn't count for a challenge or an achievement.**
Rooms are scored by zone, so a furnished room with no zone over it counts for nothing. Draw a zone round it, or press **Name this room** in **Build → Zones**. The plan then writes its type and stars under its name. See [[Rooms and zones|Rooms-and-zones]].

**I met every goal of a challenge, but there's no badge.**
The checklist says why: "Outside the brief's terms", then what broke them. A badge needs the hard budget on, funds no higher than the brief's, no more spent than those funds, and the lot at the brief's size. Put it right and the badge is earned on your next edit. A badge isn't earned by loading a finished house, either. See [[Templates, themes and sets|Templates-themes-and-sets]].

**A room lost a star after the update.**
Since 1.38.0 the room-to-move star also asks for the furniture to be clear of door swings. The chip and Statistics say "furniture clear of door swings" when that's the missing part, and the 2D plan washes the blocked swing amber. Move the chair or table out of the door's way, flip the door to swing the other way, or set it to open outward. See [Room scores](Achievements-and-statistics#room-scores).

**Why don't the walkers go into the garden?**
They go out only from the ground floor, through an outside door (a sliding door counts), between 06:00 and 19:30 and in dry weather; at dusk or in rain or snow they come back in. Something must draw them: a garden bench to rest on, or the barbecue, the pool or the picnic table for fun, and a door more than a step above the ground doesn't count as a way out. A fence or hedge with no gap shuts the garden off. See [[Furnishing|Furnishing]].

**I can't pin a measurement.**
**Pin** is offered on the 2D plan only, once both points are placed; in 3D, measure on the plan to pin it. A storey keeps at most 100 pins. See [[Views and tools|Views-and-tools]].

**Select room says "There is no closed room there."**
A room moves with its walls, so the zone has to sit inside walls that close it, with doors in the gaps rather than open doorways. Close the room with walls, or draw the zone inside one room only. See [Moving, mirroring and copying a room](Rooms-and-zones#moving-mirroring-and-copying-a-room).

**How do I start a challenge, and how do I stop one?**
**Manage → Templates → Challenges** starts one on an empty lot, with its own funds and the hard budget on; Undo brings your house back. A challenge ends when another house replaces it, such as a template or a saved layout. See [[Templates, themes and sets|Templates-themes-and-sets]].

**My traced plan is the wrong size.**
In **Build → Room Settings**, press **Calibrate scale**, click the two ends of a length you know on the drawing, type that length, then drag the drawing into place. See [[Tracing a floor plan|Tracing-a-floor-plan]].

**How do I take a picture without the panels?**
Open **View options** (the eye) and press **Photo mode**, frame the shot, then press **Take photo**. It saves a PNG at twice the screen's resolution. **Save to album** keeps a copy in the house's album instead, which **Album** opens. See [[Views and tools|Views-and-tools]].

**Where are my album photos? Are they in my backup?**
In this browser only, in its IndexedDB storage, 30 per house at most. They aren't in the backup file, JSON exports, share links or restore points, so use **Download** on any photo you want to keep. In a private window they last until the tab closes. See [[Data safety|Data-safety]].

**The walkers keep going to the fridge.**
They're hungry, or it's a mealtime: around 08:00, 13:00 and 19:00 hunger presses sooner. Walkers get hungry, tired, bored and in need of a wash over time and go to the fridge or stove, the sofa or bed, the TV, computer or bookshelf, or the bathroom to put it right, then wander again. See [[Furnishing|Furnishing]].

**All the walkers have gone to bed.**
It's night. From 23:00 to 07:00 they head for a bed or the sofa and sleep for a minute or so before getting up again. Move the clock past 07:00 (**]**, or the slider in **Style → Time of Day**) and they're up. **Manage → Statistics → Household** says whether each floor has somewhere to eat, rest and wash. See [[Lighting, weather and time of day|Lighting-weather-and-time]].

**E won't switch a lamp off.**
Lamps switch only while they're lit, from 17:00 to 07:00, in EXPLORE. Stand close, on the same side of the wall, and face the lamp: a seat in front of you takes **E** first. See [[Walkthrough|Walkthrough]].

**I hear no rain or footsteps.**
They're the sound tile's third setting: press it until its tooltip reads "Mute sounds and ambience". Then they play in EXPLORE only, the rain only when the weather is rain. See [[Views and tools|Views-and-tools]].

**A walker is in my way in EXPLORE.**
Walkers are solid, so you can't walk through them, but they don't walk into you either: they stop and then go round you. Step aside, or wait a moment. See [[Walkthrough|Walkthrough]].

**I loaded a template but got no achievements.**
That's on purpose: loading a house, whether a template, a saved or shared house, a restore point or an import, unlocks nothing. Achievements come from what you build. See [[Achievements and statistics|Achievements-and-statistics]].

**A furniture set says "No free spot".**
The room is too full for the set anywhere. Move or remove some furniture and try again.

**Loading a template asked me to confirm.**
Anything that replaces the whole house asks first when the house on screen has work in it. Undo brings your house back either way, and a restore point is taken before the change.

**A template was refused as over budget.**
With the hard budget on, a template is a purchase. Your house sells back at 80 % first, and the message says what the template costs and what would then be left. See [[Budget|Budget]].

**A friend's link opened their house, but I can't change anything.**
A shared link opens as a read-only tour, so you can look around without touching your own house. Press **Keep a copy** to make it yours and edit it; your own house is kept first as a recovered copy in **Manage → Saved Layouts → History**. **Build your own** goes back to your house. To keep their house beside yours instead, paste the link into the **Paste-board**. See [[Saving, sharing and history|Saving-sharing-and-history]].

**Keep a copy says "No room to keep a copy of your own house first".**
The browser's storage is too full to set your house aside, so nothing was changed: your house is safe and the tour stays open. Press **Build your own**, free some space in **Manage → Storage & backup**, then open the link again.

**Where's the Share button?**
At the right end of the header stats, beside the save status: the link icon. On phones and tablets narrower than 1101 px the header stats are hidden, so use **Manage → Export / share → Link**.

**A share link won't open.**
A notice says why: it was cut off when it was copied (ask for it again, or copy all of it), it's far too large, or it came from a newer version of the app (reload the page). Your own house opens instead, as it was.

**Sharing says "This layout is too large to fit in a share link".**
The house has too much in it for a link. Export it as JSON and send the file; see [[Export and print|Export-and-print]].

**How do I get to the 2D plan on a tablet?**
Tap the **2D** switch at the head of the walls pill (top right); tap it again to go back to 3D. On a phone the switch is in the ⋯ tray.

## Saving

**The header says "Storage full — changes not saved".**
The browser's storage for the site is full (it's usually about 5 MB). The likeliest culprit is a large floor-plan image. **Manage → Storage & backup** shows what's using the room. In order of preference:

1. Remove or replace the floor-plan image (Build → Room Settings).
2. Delete saved layouts or received houses you don't need (Manage → Saved Layouts).
3. Delete recovered copies in History, after downloading any you want.
4. Export the house as JSON so it's safe whatever happens.

Restore points are already given up automatically before your house is, so deleting them won't help.

**A saved copy was refused: "it would leave no room for autosave".**
The copy would fit, but the house you're editing would then stop saving. Delete some saved layouts or remove the floor-plan image and try again.

**The header says "Saving is blocked in this browser".**
The browser refuses to let the site store anything: usually a private window, blocked cookies or a strict privacy setting. Export a JSON file to keep your work, or allow site data for the page.

**"Changed in another tab" appeared.**
The same house is open in another tab, and that tab saved last. **Load** takes its version (Undo reverses this); **✕** keeps yours, which will be saved over it.

**It asks "This house was last saved by version …, newer than this one", or the header says "Not saved — a newer version saved this house".**
This tab is running an older version of the app (usually a tab left open, or one opened offline) and a newer version has saved the house since. Saving from the older one could drop details it doesn't know about, so it asks first. Reload the page to get the newer version, which is the safe answer. If you'd rather carry on here, press **Save here anyway**: it saves in this version for the rest of the visit. **Not now** leaves the saved house alone; the header keeps a **Save here anyway** button for later. See [[Saving, sharing and history|Saving-sharing-and-history]].

**How do I keep a version for good?**
In **Manage → Saved Layouts → History**, press **📌 Keep** on a restore point, or **📌 Keep this version** to keep the house as it is now. Kept versions stay at the top of History until you **Unpin** them, aren't cleared as new restore points come in, and go into backups. Up to five can be kept. **✏️ Rename** gives one a name.

**A notice says a kept version "was removed so your house could be saved".**
The browser's storage was so full that the house on screen couldn't be saved even after every restore point had gone, so the oldest kept version gave way: your house always comes first. The notice names the version. To stop it happening again, free space in **Manage → Storage & backup** (a large floor-plan image is the usual culprit, then saved layouts), and keep a backup with **Back up all**, which holds your kept versions.

**Storage & backup says "May be cleared by the browser".**
The browser hasn't agreed to keep the site's storage for sure, so it may clear it when the disk runs low, or after weeks without a visit. The editor asks for it after your first edit of a visit; browsers decide by how much you use the site, and Firefox asks you. Either way, **Back up all** now and then keeps you safe; the line under it says when you last did.

**How do I stop the backup reminder?**
Untick **Remind me to back up** in **Manage → Storage & backup**. It comes at most once a week anyway, and backing up with its **Back up** button (or **Back up all**) puts the next one at least two weeks away. On an iPhone or iPad, opening the builder from the home screen also takes away its Add to Home Screen line. See [The backup reminder](Saving-sharing-and-history#the-backup-reminder).

**Why does the reminder tell me to add the site to my home screen?**
On an iPhone or iPad, Safari clears a site's storage, houses included, after seven days without a visit, unless the site is opened from the home screen. In Safari press **Share**, then **Add to Home Screen**, and open the builder from that icon. Keep a backup either way.

**My floor plan says it couldn't be read.**
Since 1.39.0 a traced floor plan is also kept in the browser's IndexedDB, and saves may name it instead of holding it. **Build → Room Settings** says which of two things happened:
- "couldn't be read from this browser's storage just now": usually a passing problem, such as another tab holding the database during an update. Reload. The house still names the image, so nothing is lost.
- "is no longer in this browser's storage": the browser has cleared it. Restore a backup that has it (**Manage → Storage & backup → Restore…**; backups hold the picture itself), or upload the image again in Room Settings. **Remove Floor Plan** clears the note if you don't need the plan.

The rest of the house is unaffected either way. See [Floor-plan images](Saving-sharing-and-history#floor-plan-images).

**My backup says a floor-plan image couldn't be put in it.**
The file was downloaded, but one stored plan couldn't be read at that moment, so the file names it without holding it, and the backup isn't counted as done. Reload and back up again.

## When things go wrong

**The page says "JavaScript is off".**
The builder runs entirely in your browser, so it needs JavaScript. Your browser, an extension or a privacy setting is blocking scripts for the site: allow them for this page and reload. **About the project** opens the project's page on GitHub.

![The JavaScript-off notice: "This house builder runs in your browser and needs JavaScript"](images/noscript.png)

**A link opened a page saying "Nothing built here".**
The address doesn't exist on the site, often a typo or an old bookmark. Press **Back to the builder**; your saved house is still there.

**The page says "Couldn't load the app".**
Part of the app couldn't be downloaded, usually because a new version was being published as you loaded. The page reloads itself once automatically; if that doesn't help, it stops on this screen. Press **Reload**. Your saved house isn't touched.

**Offline, the page says "Couldn’t open offline".**
The copy of the app kept for offline use couldn't be used: it was incomplete, or it failed the check against the published version, so the app won't run from it. Your houses are safe in the browser. Connect to the internet and reload; the copy is fetched again.

**Offline, the browser shows its own "no internet" page.**
This browser hasn't opened the builder online yet (or its site data was cleared), so it has no offline copy. Open it once with a connection.

**The page says "Something went sideways".**
The editor hit an error. Press **Reload**; that usually fixes it. If it fails again straight after reloading, the saved house itself may be what fails to open, and the screen offers **Start fresh, keep a copy**: your house is moved aside as a recovered copy (restore or download it from History) and you get an empty lot. Starting fresh downloads a little code first; if that fails, nothing is changed: press **Download my house** to keep it safe, then reload or try again.

**Printing gives the wrong scale.**
Print at 100% with "fit to page" or "shrink to fit" turned off. If the sheet says "Not to scale", the chosen scale doesn't fit the paper; pick Auto, a smaller scale, or larger paper.

**Print does nothing.**
Printing opens a new window. Allow pop-ups for the site.

**The page reloaded when I clicked Print (or SVG, or DXF).**
A new version of the app was published while your tab was open, and the export's code had changed with it. The editor reloads once to fetch the new version. Your house was saved first: press the button again.

**"Loading the lot…" stays up for a moment.**
The browser is preparing the 3D scene's shaders. The message stays until the first picture is drawn, at most a few seconds, instead of showing a scene that freezes.

**The editor feels slow.**
Choose **Low** under **Quality** in View options. Turn off **Outdoor scenery** (View options), the walkers and the weather, stop **Speed up time**, and keep to the walls pill's Cut or Down. On a phone, **Auto** already draws as **Low**. See [[Views and tools|Views-and-tools]] and [[Lighting, weather and time of day|Lighting-weather-and-time]].

**How do I make it faster, or prettier?**
**View options → Quality**: **Low** is the fastest, **High** has the sharpest shadows and textures. **Auto** keeps the picture each device had before. The choice is remembered on that device. See [[Views and tools|Views-and-tools]].

**My phone looks simpler than my desktop.**
On a phone, **Auto** quality draws as **Low**: fewer pixels, coarser ground and no clouds, with the usual sun shadow. You can pick **Medium** or **High** in View options (in the **⋯** tray). Some detail stays off on a phone whatever you pick: the relief in wall and floor patterns, and the reveals that doors and windows sit in. See [[Phones and tablets|Phones-and-tablets]].

### The `?debug` overlay

Add `?debug` to the address, for example `https://ch-bas.github.io/threejs-sims-house-builder/?debug`, to see the renderer's counters: draw calls and triangles in the last frame, live geometries, textures and shader programs, and frames rendered. The frame count stands still while nothing changes, because the editor only draws when something moves. This is useful to include in a performance bug report.

## Known limitations

- The building is one footprint (2–20 m a side in Room Settings), a rectangle or an L with one corner cut out, with up to four floors. Rooms are made with interior walls inside it.
- An L-shaped house takes no dormers.
- Rooms aren't worked out on a floor with over 120 interior walls.
- On a desktop, the walkthrough needs a click on the view to start looking around (pointer lock). Neighbours' houses are scenery you walk round, not into.
- A large floor-plan image can fill the browser's storage on its own.
- On a sloped site only garden items from the Outdoor category stand on the slope; other furniture outside the house stays at the ground floor's level.
- Phones leave out the reveals round doors and windows and the relief in wall and floor patterns.
- The 2D plan and the exports show floors only: the roof, dormers, the slope of the site and the neighbours are 3D only.
- Undo history doesn't survive a page reload; restore points do.

Found something else? Please [open an issue](https://github.com/ch-bas/threejs-sims-house-builder/issues) with your browser, OS, and the steps to reproduce.
