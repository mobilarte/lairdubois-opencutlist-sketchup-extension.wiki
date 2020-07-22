We assume that you have opened a blank SketchUp drawing and that you are using Fractional Inches as Model Units.

## Our First Component

Let us create a simple square, 12" x 12" with a thickness of 3/4" cut out of some MDF. The axes of this component are **red** indicating the length, **green** indicating the width and **blue** for the thickness. If the axes do not match your intention, **OCL** may not be able to interpret the dimensions of this component. You can always move or reorient the drawing axis local to the component in SketchUp. **Note**: **OCL** will always use the blue bounding box of the component to figure out its dimensions. If the part has an irregular shape, only the enclosing bounding box will be considered.

[[/images/square.png|Square Axis]]

The entity info shows the *Instance* and *Definition* identifiers for this component.

[[/images/square_info.png|Square Info]]

If you select *Parts List* from the **OCL** menu, a warning will be displayed, telling you that no material was configured for this part.

[[/images/square_no_mat.png|Square Not Material]]

## Adding Material

**OCL** needs to know the type of material you want to use for the components. We could have used keywords in the name of the parts, but that would be cumbersome and error prone. Instead **OCL** uses the native SketchUp material and adds a few attributes to better describe it.

Under *Materials*, select *New Material*

[[/images/new_material.png|New Material]]

Sized to be entered are **real** sizes **NOT** nominal sizes. Therefore a MDF 24" x 48" (or 2' x 4') as sold by your local store may only be 23.75" x 47.75".

MDF does not have a grain direction, but for some sheet goods you may want to select grain direction. The grain always runs along the length of the sheet. If you want it to run across the width, swap length/width of your sheet.

## Assigning Material to Parts

There are two ways to assign this material to your component.

* by painting it in SketchUp.
* by editing the part in **OCL** and select *md*f from the Material Selection.

[[/images/edit_part.png|Edit Part]]

The Properties of Part 'square'

[[/images/parts_properties.png|Parts Properties]]

## Parts List

If you regenerate the *Parts List*, you will now see that **OCL** has connected the part with the material.

[[/images/parts_list.png|Parts List]]

## Highlight the Part

By selecting the magnifier,

[[/images/highlight.png|Highlight]]

**OCL** will highlight the part in your model and give its dimensions and direction of the length axis. The part may be hidden behind other parts, therefore you can enable transparency.

[[/images/highlight_2.png|Highlight]]

By clicking anywhere outside of the part, you will get back to the *Parts List*.

## Making Multiple parts

**OCL** uses the selection or all parts in the current scene to make the *Parts List*. If you want multiple squares in the list, you must copy the component multiple times. This ensures that the *Parts List* is always up-to-date with your model. You can name each instance of the square in the *Entity Info* tray, *left side*, *right side* for drawer sides for example.
