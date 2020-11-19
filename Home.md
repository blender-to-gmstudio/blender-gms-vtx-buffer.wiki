Welcome to the Blender to GM:Studio wiki!\
\
This wiki documents the use of the Blender to GM:Studio Vertex Buffer Exporter.

* Download and Installation
* Exporting
  * Passthrough format
  * Dynamic batch
  * Morph animations
* Custom vertex formats

## Download and Installation
### Download
Download the [latest release](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/releases/latest) from the [Releases](https://github.com/blender-to-gmstudio/blender-gms-vtx-buffer/releases) page.\
\
The file `blender-gms-vtx-buffer.zip` contains all required files for the add-on.\
Additionally, you can download a couple of common and useful export presets in `presets.zip`\
\
If you already have a version of the add-on installed in Blender then you first need to remove that entirely.
### Installation
#### Installing the addon
* In Blender, go to `Edit` > `Preferences`
* Go to tab `Add-ons` and select `Install...`
* Select the zip file `blender-gms-vtx-buffer.zip` and confirm
* Tick the checkbox next to `Import-Export: Export GameMaker:Studio Vertex Buffer` to enable the add-on
* Click `Save User Settings`
* The plugin is now ready to be used

#### Installing the presets
Preset files are Python files (.py) that contain an operator preset's code.\
These files need to placed in the right directory for the operator to detect them.\
The package `presets.zip` contains the most common presets.\
To install the presets package: 
* Navigate to `%USERPROFILE%\AppData\Roaming\Blender Foundation\Blender\2.82\scripts\presets\operator`
* Create a new directory with the name `export_scene.gms_vtx_buffer`. This is the bl_idname of the operator.
* Move `presets.zip` to this directory and unzip the files there.
* Delete the zip file