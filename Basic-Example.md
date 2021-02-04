We assume that you have opened a blank SketchUp drawing and that you are using Fractional Inches as Model Units.

## Our First Component

Let us create a simple square, 12" x 12" with a thickness of 3/4" cut out of some MDF. The axes of this component are **red** indicating the length, **green** indicating the width and **blue** for the thickness.

If the axes do not match your intention, **OCL** may not be able to interpret the dimensions of this component. You can move or reorient the drawing axis local to the component in SketchUp to match the principal axis of your object. **Note**: **OCL** will always use the blue bounding box of the component to figure out its dimensions. If the part has an irregular shape, only the enclosing bounding box will be considered.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/square.png" alt="Square Box" width="450px">

The entity info shows the *Instance* and *Definition* identifiers for this component.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/square_info.png" alt="Square Info" width="650px">

First select **Parts** from the **OCL** menu, then **Generate**. A warning will be displayed, indicating that no material was defined for this part.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/square_no_mat.png" alt="No Material" width="550px">

## Adding Material

**OCL** needs to know the type of material you want to use for the components. We could have used keywords in the name of the parts, but that would be cumbersome and error prone. Instead **OCL** uses the native SketchUp material and adds a few attributes to better describe it.

Under **Materials**, select **New Material**

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/create_material.png" alt="Create Material" width="400px">

For this example, we will select the type **Sheet Good**

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/new_material.png" alt="New Material" width="400px">

Sized to be entered are **real** sizes **NOT** nominal sizes. Therefore a MDF 24" x 48" (or 2' x 4') as sold by your local store may only be 23.75" x 47.75".

MDF does not have a grain direction, but for some sheet goods you may want to select grain direction. The grain always runs along the length of the sheet, that is the first dimension. If you want it to run across the width, swap length/width of your sheet.

## Assigning Material to Parts

There are two ways to assign this material to your component:

* by selecting it in the Material Inspector and painting it with the SketchUp tool.
* by editing the part in **OCL** and selecting **mdf** from the Material selection.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/edit_part.png" alt="Edit Part Properties" width="450px">

The Properties of Part 'square'

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/parts_properties.png" alt="Part Properties" width="450px">

## Parts List

If you regenerate the **Parts List**, you will now see that **OCL** has connected the part with the material.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/parts_list.png" alt="Part List" width="350px">

## Highlight the Part in the Model

By selecting the magnifier,

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/highlight.png" alt="Highlight" width="550px">

**OCL** will highlight the part in your model and give its dimensions and direction of the length axis. The part may be hidden behind other parts, therefore you can enable transparency. When the arrow is dashed, as is the case here, that means that you are looking at the back face of the part. By convention, we select the face that has the smallest distance to the origin as the front face, the face that is further away as the back face.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/highlight.png" alt="Highlight" width="550px">

[[/images/highlight_2.png|Highlight]]

By clicking anywhere outside of the part, you will get back to the **Parts List**.

## Making Multiple parts

**OCL** uses the selection or all parts in the current scene to make the *Parts List*. If you want multiple squares in the list, you must instantiate the component multiple times. This ensures that the **Parts List** is always in sync with your model.

Each instance of the square in the *Entity Info* tray can have its own name.
