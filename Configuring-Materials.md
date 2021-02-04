# Applying Material

To distinguish between different woods and types of material (**Solid Wood**, **Sheet Good** and **Dimensional**), material must be applied to the component. There is no need to add texture to the material, a plain color (even white) is sufficient.

# OpenCutList Material

OpenCutList material is just SketchUp material with some attributes added to it. OpenCutList defines the following types of material:

1. **Solid Wood**, this is rough lumber, usually available in selected thicknesses, but not in standardized lengths or widths. Because it may have defects (knots, cracks, color), the woodworker must carefully select the parts.
2. **Sheet Good**, this is lumber sold in sheets (like MDF, Plywood, ...) that is not meant to be planed, just cut. It is a homogeneous material where grain direction (Plywood) may be important or not (MDF).
3. **Dimensional**, this is lumber sold in standardized cross sections and standardized lengths that we just cut to length. Think of this as carpentry/construction lumber. If we were to use this wood for cheap furniture, we would make it **Solid Wood** since we would probably rip and/or plane it first.
4. **Fitting**, this is an accessory like a hinge or a drawer pull.

You can apply material to a component definition, by opening the component and applying material to all of its faces, or by just by applying material to the selected instance. In the latter case, components with the same definition may have different material applied to them.

This step is done in SketchUp, not in the extension:

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/wiki/images/more_menu.pngimg_5.png" alt="Applying Material" width="350">

# Configuring Material

The material will thereafter appear in the **Materials** tab of the extension with a question mark to remind you that it has not yet been configured. Click on the corresponding material tile to open a window with configuration options.

**Warning**: if you remove the material from this tab, it will also be removed in SketchUp!

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/blob/wiki-docs/docs/img/img_6.png" alt="Undefined Material" width="650">

Material can be applied to multiple parts by selecting them in the *Parts List* and configuring the common attributes.

Oversizes are available for length, width and thickness. These parameters can be adjusted to best fit your needs or working habits. As material usually comes in selected thicknesses, you may adjust the fourth parameter. Remember that this is an actual thickness, **NOT** a nominal thickness. For example, 2x4 dimensional lumber is 1 1/2 x 2 1/2, 27mm thick rough-sawn may be a little thinner after drying.

**Beware**: you can configure all dimensions without units, they will be considered in model unit. These dimensions may become meaningless when switching units in the model.

<img src="https://github.com/mobilarte/lairdubois-opencutlist-sketchup-extension/blob/wiki-docs/docs/img/img_7.png" alt="Configuring Material" width="350">

# Different Types of Material

The extension distinguishes between three types of materials:

* **Solid Wood**: for this type several available thicknesses can be configured corresponding to the thicknesses available in rough-sawn wood. **OpenCutList** will match the pieces to the smallest thickness that is larger than the thickness of the piece plus oversize.

* **Sheet Good**: this type corresponds roughly to plywood or mdf with a given thickness that will not be further
machined (thickness planer). Plexiglas or similar may also fall into this category.

* **Dimensional**: this type corresponds to material of a given cross section that will not be further machined except for cutting to length.

# Saving and Importing Material

You may save the configured material for use in future projects. The extension lets you export each material to its own file with extension **.skm**. You can reload this material, including all cutting parameters associated with it, into another model.

If you import material with the same name as an already present material, the import will be silently ignored (Sketchup does not notify when there is already a material with the same name).

# Removing Material

You may directly delete material from the extension. **Beware**: this will also delete the underlying Sketchup material and apply the default material to all pieces which had the deleted material.

# Purge Unused Material

You may also purge unused material similarly to `Window -> Model Info -> Statistics`. However since the extension relies on a Sketchup function, if an unused material is selected in the material tray, it will not be deleted.
