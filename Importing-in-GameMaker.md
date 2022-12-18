## Example Project
__TODO__

## Importing
Below is a very simple script that defines a function `model_load` with which the files can be loaded into a vertex buffer, ready to be drawn: 

```gml
/// Script asset
///

/// Vertex format (this might have to be changed depending on the settings in the exporter)
vertex_format_begin();
vertex_format_add_position_3d();
vertex_format_add_color();
vertex_format_add_texcoord();
format = vertex_format_end();

/// @desc Load a 3D model from a buffer
///
function model_load(filepath, format = global.format) {
    var _buff = buffer_load(filepath);
    var _vb = vertex_create_buffer_from_buffer(_buff, format);
    vertex_freeze(_vb);
    buffer_delete(_buff);
    return _vb;
}
```

From here on, the exported models can be loaded using: 

```gml
/// @desc Create event
model = model_load("model.vbx");
```

And drawn using [`vertex_submit`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Drawing/Primitives/vertex_submit.htm): 

```gml
/// @desc Draw event
vertex_submit(model, pr_trianglelist, -1);
```