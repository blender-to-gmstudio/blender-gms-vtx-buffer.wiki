This page will attempt to give a quick overview of how to export models using the exporter.

## Determining the selection to export

Select all objects that you want to export: 

[[images/making_selection.png]]

All objects can be selected, though only mesh-like objects will be exported. Mesh-like objects are: 

* Meshes
* Curves
* Surfaces
* Font
* Metaballs

## Export Panel

[[images/export_settings_default.png]]

## Defining Vertex Formats

Checking the `Export Mesh Data` checkbox enables the export of binary data according to a given vertex format. The image below shows how the list of attributes looks for the passthrough format: 

[[images/vertex_format_default.png]]

> __IMPORTANT__ Not every line that you define in this list has to correspond one-on-one to a vertex attribute that you define in the shader. Let's say that you add two lines here, one that gets the R, G and B components of a color and another that gets an entirely different property that is a single value (i.e. a single component). You can map these two to a single vec4 attribute in the vertex shader.

The `Add` button adds a new property to export as part of the vertex format.

Every line contains six different columns: 

* The leftmost dropdowns next to `Source` allow you to select the source for the data and the property to look up. The source can be the vertex, the face, the material, the uv or another property in the list, the property can be any exportable property of the source, e.g. the vertex's location, the material's diffuse color, the principled BSDF shader's (default) base color, etc.
* The fields next to `Output` define the pre-processing function that is executed on the value of the property. After that, the returned value is formatted according to the format string. The full list of characters can be found under [Format Characters](https://docs.python.org/3/library/struct.html#format-characters) in the Python docs. The add-on automatically tries to determine a format, based on the metadata of the property in Blender. When one or more asterisks `*` are shown it means the add-on doesn't know what type to make of it. You can override this string yourself, in which case the following format characters might be useful: 
  * `f`: a single 32 bit float
  * `i`: a single signed int (32 bit)
  * `B`: an unsigned byte (for e.g. color components)
* The `Args` field allows you to pass in a mapping of input value to output value and access that in the pre-processing function. So this allows you to arbitrarily map values to other values.
* The `Frame` input can be changed from 0 to 1 and is the number of frames to go back when exporting multiple frames. It basically means "take the value of this property at index [frame-i]" and allows for interpolation of properties for e.g. morph animations or batched morph animations.
* The [-] button on the right removes the line from the vertex format.

> __NOTE__ The exporter has basic support for getting material properties of ' [Shader Nodes](https://docs.blender.org/manual/en/latest/render/shader_nodes/index.html).

### Pre-processing function and format example

The exporter comes with a couple of built-in pre-processing functions. All of these are defined in a file `conversions.py` in the directory: 

> %APPDATA%\Blender Foundation\Blender\3.4\scripts\presets\operator\export_scene.gms_vtx_buffer\

You can add your own functions in this file. After restarting Blender they can be selected in the dropdown.

### Shader Node Properties

[[images/shader_nodes_setup.png]]


## Export Object Data

This provides a very rudimentary option to export the properties of the selected objects in the scene as a JSON file. Ideally this will be superseded by a proper glTF export.

## Transform Properties

### Apply Transforms

When this option is checked the [transforms](https://docs.blender.org/manual/en/latest/scene_layout/object/properties/transforms.html) of objects will be applied to the exported geometry.

### Reverse Loop

Check this option to reverse the winding order of the vertices, i.e. the order in which the three vertices of a triangle are written. So this toggles between clockwise CW and counter-clockwise CCW.

> __SEE ALSO__ If you toggle this option when you have backface culling enabled you'll also need to change the cullmode using [`gpu_set_cullmode`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/GPU_Control/gpu_set_cullmode.htm).

## Extras

Exporting images currently isn't supported anymore. This used to work in Blender versions before 2.79 where texture images where linked directly to materials. More recent versions of Blender use Shader Nodes for the materials, where texture images are an input node in the shader node tree. So as it stands now, this option is best left unchecked (the [Blender to SMF exporter](https://github.com/blender-to-gmstudio/blender-to-smf) does, however, properly export texture images that are linked via shaders).