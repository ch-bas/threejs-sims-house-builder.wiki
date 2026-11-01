# Tracing a floor plan

If you have a drawing of the house (a plan from a property listing, a scan, a photo of a sketch), you can lay it on the ground floor and build over it: draw the walls on its lines, drop the doors and windows where it shows them, and furnish to scale.

![A traced plan on the ground floor in 3D, with the walls down](images/floor-plan-3d.png)

## Adding the image

1. Open the side panels (**P**) and go to **Build → Room Settings**.
2. First set **Width** and **Depth** to the house's real size, so the drawing is stretched over the right area.
3. Under **Floor Plan Image**, press **📤 Upload Floor Plan** and pick an image file (PNG, JPG and so on).

The panel then says "✓ Floor plan uploaded" and shows the controls below. The image lies on the **ground floor** only, under everything you place.

Large images are scaled down on upload so their longest side is at most 1500 pixels, and saved as JPEG (a transparent background becomes white). That keeps the house small enough for the browser's storage.

## The controls

![The Floor Plan Image controls in Room Settings, with the 3D displacement effect on](images/floor-plan-panel.png)

- **Opacity**: 0–100 % in 5 % steps, 50 % to start. Lower values let the floor colour show through, which helps when you're placing furniture; higher values make the drawing easier to trace.
- **Fit Mode** decides how the image fills the floor, with a hint under the list:
  - **Stretch (Fill Room)**: stretches the image to the whole floor, ignoring its proportions. Best when the drawing is cropped exactly to the outside walls.
  - **Cover (No Gaps)**: keeps the proportions and fills the floor, cropping whatever sticks out.
  - **Contain (Show All)**: keeps the proportions and shows the whole image, leaving gaps at the sides.
- **Enable 3D Displacement Effect**: raises the floor in 3D according to the image's brightness, so the dark lines of a plan stand out in relief. This is a view setting: it's not saved, and it's off each time you open the editor.
- **Remove Floor Plan**: takes the image off. Undo puts it back.

## Tracing

1. Set the walls pill to **Down** (or press **2** for the 2D plan) so nothing is in the way.
2. In DESIGN mode, press **Walls** and click along the drawing's internal walls. See [[Rooms and zones|Rooms-and-zones]].
3. Press **Openings** and drag doors and windows onto the walls where the drawing has them.
4. Lower the opacity once the shell is done, and furnish.

On the 2D plan the drawing is shown at the same opacity and fit, which is often the easiest place to trace from: the wall tool works there too, and shows each wall's length as you draw.

![The same drawing on the 2D plan](images/floor-plan-2d.png)

## Where the image goes

- It shows in 3D, on the 2D plan, in the minimap and on the printed blueprint, always on the ground floor.
- It's saved with the house and kept in **JSON** exports.
- It's left out of **share links** (it would make them far too long; the message says so) and out of **restore points**. Restoring a point puts the image back only if it's the same image the point was taken with.
- It's the most common reason the browser's storage fills up. If the header says "Storage full", removing or replacing the image is the first thing to try. See [[Saving, sharing and history|Saving-sharing-and-history]].
