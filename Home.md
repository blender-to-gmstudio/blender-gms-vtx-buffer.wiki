Welcome to the Blender to GameMaker exporter wiki!

This wiki documents the use of the Blender to GameMaker Vertex Buffer Exporter.

* [Download and Installation](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/wiki#download-and-installation)
* [Using the Add-on](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/wiki#using-the-add-on)
  * [Exporting Models](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/wiki/Exporting-Models)
  * [Importing in GameMaker](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/wiki/Importing-in-GameMaker)
* [Common Vertex Formats](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/wiki/Presets)
  * [Passthrough](Presets#Passthrough)
  * [Passthrough with normals](Presets#Passthrough-with-normals)
  * [Dynamic batch](Presets#Dynamic-batch)
  * [Morphs](Presets#Morphs)
  * [Batched morphs](Presets#Batched-morphs)
  * [Tiny vertex format](Presets#tiny-format)

## Download and Installation
### Download
Download the [latest release](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/releases/latest) from the [Releases](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/releases) page.\
\
The file `blender-gms-vtx-buffer-<version>.zip` contains all required files for the add-on.\
Additionally, you can download a couple of common and useful export presets in `presets.zip`\
> __IMPORTANT__ Installing from the `Source code (zip)` file that you find on the release page won't work so make sure to install from the above zip file.

If you already have a version of the add-on installed in Blender then you first need to remove that entirely.
### Installation
#### Installing the addon
* In Blender, go to `Edit` > `Preferences`
* Go to tab `Add-ons` and select `Install...`
* Select the zip file `blender-gms-vtx-buffer.zip` and confirm
* Tick the checkbox next to `Import-Export: Export GameMaker Vertex Buffer` to enable the add-on
* Click `Save User Settings`
* The plugin is now ready to be used

#### Installing the presets
Preset files are Python files (.py) that contain an operator preset's code. These files need to be placed in the right directory for the operator to detect them.

The exporter comes with a couple of common export presets. These can be installed from the add-on preferences by clicking the `Install Presets` button.

## Using the add-on
### From the file browser
Use like any other export add-on in Blender. For a detailed guide, see [Exporting Models](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/wiki/Exporting-Models).
### From Python Console or Script
```python
format = [
    {
        "name": "",
        "datapath": [
            {"name": "", "node": 'MeshVertex'},
            {"name": "", "node": 'co'}
        ],
        "fmt": "fff",
        "int": 0,
        "func": 'none',
        "args": ""
    }
]

bpy.ops.export_scene.gms_vtx_buffer(
    filepath="C:/Users/bart_/Desktop/test.vbx",
    selection_only=True,
    vertex_format=format,
    reverse_loop=True,
    export_mesh_data=True,
    export_json_data=False,
    export_images=False,
)
```
In the above code, note how the vertex format is defined using nested dicts/lists.

> __IMPORTANT__ While it can be an empty string, the keyword `name` is mandatory. The keyword `args` also must be passed to every item of the vertex format.

Every item in the `vertex_format` list corresponds to a single item in the Vertex Format panel in the export window. Which *usually* maps to a single vertex attribute but not always. The `datapath` contains the path to the data. In the example, the `co` member variable of the `MeshVertex` object is looked up and exported.

> __Note__  All vertex format sources are built-in Blender types as listed under [bpy.types](https://docs.blender.org/api/latest/bpy.types.html). Enable [Python Tooltips](https://docs.blender.org/manual/en/latest/editors/preferences/interface.html#prefs-interface-tooltips-python) to get these names when hovering over elements in the Blender UI.