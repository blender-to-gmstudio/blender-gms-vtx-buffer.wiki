# Presets for common vertex formats

For different situations you'll need different vertex formats.

This exporter supports many possible vertex formats. What it cannot do however is include skeletal animation data in the vertex format as that isn't exported (for that you could use the [Blender to SMF](https://github.com/blender-to-gmstudio/blender-to-smf) exporter).

> __IMPORTANT__ All presets are configured such that the topdown view in the GameMaker Room Editor corresponds to the topdown (orthographic) view in Blender. Culling is assumed to be counter-clockwise so that drawing these models doesn't interfere with GM's drawing in e.g. the GUI layer.

## Passthrough

This is the default vertex format used by GameMaker and is described in the manual under [Guide To Primitives And Vertex Building](https://manual.yoyogames.com/Additional_Information/Guide_To_Primitives_And_Vertex_Building.htm).

This vertex format is used: 

* For sprites
* For particles
* For text
* ...

The value that GameMaker writes as the z coordinate of the position is equal to: 

* The depth value of the layer a room instance is on
* The depth set through a call to [`layer_force_draw_depth`](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Rooms/General_Layer_Functions/layer_force_draw_depth.htm) when z depth forcing has been enabled.

The preset file for this format can be found under [`presets/passthrough.py`](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/blob/master/presets/passthrough.py)

### Vertex format definition

#### GML

```gml
vertex_format_begin();
vertex_format_add_position_3d();
vertex_format_add_colour();
vertex_format_add_textcoord();
format = vertex_format_end();
```

#### GLSL

```glsl
attribute vec3 in_Position;
attribute vec4 in_Colour;
attribute vec2 in_TextureCoord;
```
#### Buffer Data

```gml
buffer_f32, buffer_f32, buffer_f32, buffer_u8, buffer_u8, buffer_u8, buffer_u8, buffer_f32, buffer_f32
```

## Passthrough with normals

This is identical to the passthrough format but includes a vertex attribute to store a value for the normal.

The preset file for this format can be found under [`presets/passthrough.py`](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/blob/master/presets/passthrough.py)

### Vertex format definition

#### GML

```gml
vertex_format_begin();
vertex_format_add_position_3d();
vertex_format_add_normal();
vertex_format_add_colour();
vertex_format_add_textcoord();
format = vertex_format_end();
```

#### GLSL

```glsl
attribute vec3 in_Position;
attribute vec3 in_Normal;
attribute vec4 in_Colour;
attribute vec2 in_TextureCoord;
```
#### Buffer Data

```gml
buffer_f32, buffer_f32, buffer_f32, buffer_f32, buffer_f32, buffer_f32, buffer_u8, buffer_u8, buffer_u8, buffer_u8, buffer_f32, buffer_f32
```

## Dynamic batch

In this format an additional vertex attribute is added (or an existing free component used) to serve as an index for the "instances", which is a collection of vertices.

__TODO__

## Morphs

This format includes a position and normal attribute with the values of the vertex at the next frame.

__TODO__

## Batched Morphs

This format includes a position and normal attribute with the values of the vertex at the next frame **and** an "instance" index.

__TODO__

## Tiny format
__TODO__

## BBMOD_Mesh
__TODO__ See if this is possible.

## SMF (basic meshes, e.g. mBuff)
__TODO__ See if this is possible.