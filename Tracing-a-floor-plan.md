# Tracing a floor plan

If you have a drawing of the house (a plan from a property listing, a scan, a photo of a sketch), you can lay it on a storey and build over it: draw the walls on its lines, drop the doors and windows where it shows them, and furnish to scale. Since 2.1.0 each storey can have its own drawing, so the ground floor and the floor above can each be traced from their own plan.

![A traced plan on the ground floor in 3D, with the walls down](images/floor-plan-3d.png)

## Adding the image

1. Open the side panels (**P**) and go to **Build → Room Settings**.
2. Set **Width** and **Depth** to the house's real size. The drawing is then fitted over that area; if you know one real length on the drawing, you can scale it exactly instead (see [Scaling the plan from a known length](#scaling-the-plan-from-a-known-length)).
3. Under **Floor Plan Image**, press **📤 Upload Floor Plan** and pick an image file (PNG, JPG and so on).

The panel then says "✓ Floor plan uploaded" and shows the controls below. The image lies under everything you place, on the storey you're working on: under **Floor Plan Image** the panel says so, for example "Ground Floor: each storey traces its own image." To trace another storey, switch to it with the floor buttons at the top right and upload its plan there; every control below (opacity, the choice of floor or guide, fit, calibration, **Remove Floor Plan**) belongs to the storey on screen. Adding, moving or removing a storey takes each storey's plan with it.

In the [[Architect career|Architect-career]] game, floor-plan tracing is one of the tools that step aside: switch on **Show every tool** in the House menu to have it there too.

Large images are scaled down on upload so their longest side is at most 1500 pixels, and saved as JPEG (a transparent background becomes white). That keeps the house small enough for the browser's storage.

## The controls

![The Floor Plan Image controls in Room Settings, with the 3D displacement effect on](images/floor-plan-panel.png)

- **Use the plan as** chooses what the image is for; see [The storey's floor or a guide](#the-storeys-floor-or-a-guide) below.
- **Opacity**: 0–100 % in 5 % steps, 50 % to start. Lower values let the floor colour show through, which helps when you're placing furniture; higher values make the drawing easier to trace.
- **Calibrate scale**: scales the drawing from a length you know. See the next section. Once the drawing is scaled, the line above the button says how many image pixels make a metre, and the button reads **Measure again**.
- **Fit Mode** decides how the image fills the floor, with a hint under the list. It's hidden while the drawing is scaled by calibration:
  - **Stretch (Fill Room)**: stretches the image to the whole floor, ignoring its proportions. Best when the drawing is cropped exactly to the outside walls.
  - **Cover (No Gaps)**: keeps the proportions and fills the floor, cropping whatever sticks out.
  - **Contain (Show All)**: keeps the proportions and shows the whole image, leaving gaps at the sides.
- **Enable 3D Displacement Effect**: raises the floor in 3D according to the image's brightness, so the dark lines of a plan stand out in relief. This is a view setting: it's not saved, and it's off each time you open the editor.
- **Remove Floor Plan**: takes the image off. Undo puts it back.

## The storey's floor or a guide

**Use the plan as** has two choices. On an upper storey the first one reads **This storey's floor** ("The image is this storey's floor in 3D, and the storey builds no outer walls."); on the ground floor it reads:

- **The ground floor** (the default, and how every traced house before 1.38.0 loads): "The image is the floor in 3D, and the ground floor builds no outer walls or foundation." The drawing lies on the 3D floor, so you see it as you build, and the ground floor is the drawing itself, without the shell walls, the foundation, the porch or the rooms' own floors over it.
- **A guide to trace walls over**: "Shown on the 2D plan only, under the walls. The house is built as usual and the printout leaves it out." The storey keeps its walls (and on the ground floor its foundation) and room floors in 3D, and the drawing is a tracing layer on the 2D plan, under the walls you draw. The printed blueprint and the GLB leave it out, and the **3D Displacement** switch is hidden, since the image no longer lies on the 3D floor. Opacity, fit and calibration work as before.

Switching is one undo step, and the choice is saved with the house. A guide is the better choice once you've traced the walls and want to see the house as it will stand.

## Scaling the plan from a known length

A fit mode only stretches the drawing over the house. When the drawing has a dimension on it, or a wall whose length you know, you can scale it to the real size instead, and then slide it into place:

1. In **Build → Room Settings**, under the floor plan's controls, press **📏 Calibrate scale**. The editor switches to the 2D plan of that storey, and a chip at the top says "Click two points a known distance apart (1 of 2)" ("Tap" on a touch screen).
2. Click the two ends of the known length on the drawing, for example the ends of a dimension line or the two corners of a wall. Each point gets a ringed marker, and a dashed line joins them. You can still pan and zoom the plan between clicks.
3. The chip asks for "Length between them, in metres". Type the real length (for example `6`) and press **Apply** or **Enter**.
4. The drawing is scaled so that those two points are that far apart, keeping its proportions. The chip says "Drag the plan into place": drag the drawing until its walls sit on the house's walls, then press **Done**. **Measure again** on the chip goes back to step 2.

While you calibrate, the drawing shows past the walls too, dimmed, so you can measure a dimension line printed in its margin and line up walls that fall outside the house. Once you press Done, it's clipped to the house again, as the floor is.

![Calibrating on the 2D plan: two points picked on the drawing's 6.00 m dimension line, the length typed into the chip, and the part of the drawing outside the house shown dimmed](images/plan-calibration.png)

Afterwards, Room Settings offers **Measure again**, **✋ Move** (back to dragging the plan into place) and **Fit to the house instead**, which drops the calibration and goes back to the fit mode. Each change is one undo step. The calibration is saved with the house, like the image, and the 3D floor, the 2D plan, the minimap and the printed blueprint all place the drawing the same way.

Two points on the same spot, an empty length or one that isn't a number, or a length that would make the scale absurd (less than 0.1 mm or more than 1 m per image pixel) is refused with a notice saying why, and nothing changes.

## Tracing

1. Set the walls pill to **Down** (or press **2** for the 2D plan) so nothing is in the way.
2. In DESIGN mode, press **Walls** and click along the drawing's internal walls. See [[Rooms and zones|Rooms-and-zones]].
3. Press **Openings** and drag doors and windows onto the walls where the drawing has them.
4. Lower the opacity once the shell is done, and furnish.

On the 2D plan the drawing is shown at the same opacity and fit, which is often the easiest place to trace from: the wall tool works there too, and shows each wall's length as you draw.

![The same drawing on the 2D plan](images/floor-plan-2d.png)

## Where the image goes

- It shows in 3D, on the 2D plan, in the minimap and on the printed blueprint, on its own storey. Used as a guide, it shows on the 2D plan and the minimap only.
- It's saved with the house, every storey's image, and kept in **JSON** exports and in the backup file.
- Since 1.39.0 it's also kept in the browser's larger database (IndexedDB). Where the browser keeps the site's storage (**Manage → Storage & backup** says **Kept by the browser**), saves and saved layouts then name the image instead of holding a copy of it, so a large plan no longer fills the 5 MB the houses share. Where the browser may clear the storage, saves keep holding the image, unless the house wouldn't fit otherwise. JSON exports and backups always contain the picture itself. See [Floor-plan images](Saving-sharing-and-history#floor-plan-images).
- It's left out of **share links** (it would make them far too long; the message says so). **Restore points** don't hold it either, but they name it once it's stored, so restoring a point brings back the plan it was taken with; from before 1.39.0, a point puts the image back only if it's the same image the point was taken with.
- If **Build → Room Settings** says the floor-plan image "couldn't be read from this browser's storage just now", reload to try again: the house still names it. If it says the image "is no longer in this browser's storage", the browser has cleared it: restore a backup that has it, or upload the image again. **Remove Floor Plan** clears the note.
- A version of the app older than 1.39.0 (an offline tab left open) can't read a plan that a save names, and shows the house without it; it asks before saving over that house.
- It's the most common reason the browser's storage fills up. If the header says "Storage full", removing or replacing the image is the first thing to try. See [[Saving, sharing and history|Saving-sharing-and-history]].
