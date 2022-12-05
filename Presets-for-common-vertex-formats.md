## Passthrough
This is the default vertex format used by GameMaker and is described in the manual under [Guide To Primitives And Vertex Building](https://manual.yoyogames.com/Additional_Information/Guide_To_Primitives_And_Vertex_Building.htm).

This vertex format is used: 

* For sprites
* For particles
* For text
* ...

The value that is written as the z coordinate of the position is equal to: 

* The depth value of the layer a room instance is on
* The depth set through a call to [layer_force_draw_depth](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Asset_Management/Rooms/General_Layer_Functions/layer_force_draw_depth.htm) when z depth forcing has been enabled.

The preset file for this format can be found under [`presets/passthrough.py`](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/blob/master/presets/passthrough.py)

## Passthrough with normals
__TODO__

## Tiny format
__TODO__

## BBMOD_Mesh
__TODO__ See if this is possible.

## SMF (basic meshes, e.g. mBuff)
__TODO__ See if this is possible.