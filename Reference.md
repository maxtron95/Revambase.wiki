# Aseprite

<details>
<summary>Sync</summary>

## Sync

``Location`` : Aseprite > File > Sync

![Aseprite Sync Popup](https://github.com/maxtron95/Revambase/blob/main/wiki/aseprite-sync.png)

Connects Aseprite to Blender when the window appears, shows status message and some options.

* ``Animation`` When off, only the sprite's current frame is available to blender, via a texture with the same name as the sprite. Turning it on will create (and sync) a bunch of stuff:

    Spritesheet texture, named same as the sprite with *Sheet* suffix
    Actions (sets of keyframes) for each tag on the timeline named as "Sprite: Tag", and additional ones for current playback section, and current frame.

    Shown when connected, and the opened document has a corresponding texture in blender.

    Using animations in Blender scene takes additional setup. See ``How Do I Animate Textures in How To`` or mess around Item tab in Blender viewport with your object selected in object mode.

* ``Show UV`` Turning it on will show the UV map, similar to Blender's UV/Image editor.

* ``Stop`` Close the connection. Textures will stop updating in blender and functionality that relies on that will be disabled.

* ``Hide`` Hide the popup window without closing the connection. It can be brought back by chosing File > Sync again.

* ``Reconnect`` Retry connecting immediately. Normally, the connection happens as soon as blender addon is started. but sometimes it makes a pause after several unsuccessful attempts.

* ``Add To Blendfile`` (not in the image) Create a texture with the opened document in the blend file. Similar to using Sprite > New/Open in blender. Shown when connected, and the opened document doesn't have a corresponding texture in blender.
***
</details>

<details>
<summary>Sync Settings</summary>

## Sync Settings

``Location`` : Aseprite > Edit > Pribambase Settings...

![Sync Settings Window](https://github.com/maxtron95/Revambase/blob/main/wiki/aseprite-settings.png)

Plugin settings. Available only when plugin is not connected.

* ``Server/Port`` Connection settings for advanced users.

* ``Remember Window Position`` Remembers location of the window after closing.

***
</details>

# Blender

<details>
<summary>3D Viewport</summary>

## 3D Viewport

``Location`` : Blender > 3D Viewport > N-Panel > Pribambase

![3D Viewport Panel](https://github.com/maxtron95/Revambase/blob/main/wiki/blender-viewport.png)

The main panel of the addon. Used to start and monitor the plugin connection, and a utility menu with things that don't have better place to appear.
***
</details>

<details>
<summary>UV/Image Editor</summary>

## UV/Image Editor

``Location`` : Blender > UV Editor > N-Panel > Pribambase, same for Image Editor

![Image Editor Panel](https://github.com/maxtron95/Revambase/blob/main/wiki/blender-image.png)

Used to command Aseprite. Most of the items are disabled when the plugin is not connected.

***
</details>

# Preferences

``Location``: Blender > Edit > Preferences > Addons, Use search to find it quickly.

![Sync Settings Window](https://github.com/maxtron95/Revambase/blob/main/wiki/blender-preferences.png)

Addon settings, don't forget to press "Save User Settings" in hamburger icon to make these apply to new files. The first section is the same as any other Blender addon, including the Uninstall button... which uninstalls the addon.

<details>
<summary>Aseprite (Editor)</summary>

## Aseprite (Editor)
* ``Executable`` Path to Aseprite program. It will be launched by some Revambase operators. If not specified, auto-detected
path is used.

* ``Auto-detected`` An auto-detected standard distribution of Aseprite (if there's any). If there's no custom path specified, it will
be the one launched from Revambase operators.

* ``Install Aseprite Extension`` Installs an extension to Aseprite, that makes it possible to communicate with Blender.

***
</details>

<details>
<summary>UV Map</summary>

## UV Map
* ``Layer Name`` Name of the UVMap layer in Aseprite. Used by UV sync and Sprite > Send UV.

* ``Anti-Aliasing`` Makes UV's appear smoother at low zoom, but also harder to read when zoomed in.

* ``Sync Automatically`` Automatically update UV map in Aseprite, when enabled in the sprite. Try turning it off in case of performance or stability issues.

***
</details>

<details>
<summary>Connection (advanced users)</summary>

## Connection (advanced users)
* ``Only Local Connections`` The plugin parts use networking to communicate, and this setting prevents the connection from appearing on the local network. Restart the connection to apply the changes.

* ``Port`` This value must be the same as similar setting in Aseprite. Port for the websocket server used for communicating between plugin parts. Restart the connection to apply the changes.

* ``Debounce`` The time interval between sending sizeable data changes to Aseprite. Turn it higher if you work with big textures.

* ``Open/Close Connection`` Same as Start/Stop button on the tools panel, to make restarting for above settings easier.

***
</details>

<details>
<summary>Misc</summary>

## Misc

* ``Add Fake Users`` Turns on fake user for plugin-created data (images/actions/...) to protect it from disappearing after file reload. Changing this settin won't affect already existing data, only new. Needed if you plan to use the file without the plugin (exporters, etc). Otherwise, its internal referencing protects the data.

* ``Relative Paths`` The addon path handling is consistent with Blender behavior, which can be changed in Preferences > Save & Load. This line is just an indicator.

* ``Save After Sync`` Save/pack the image and reload it every time after syncing with Aseprite. **NOT RECOMMENDED due to potential heavy disk load** - Needed to work around Blender 3.1 image update bug.

* ``Round Fractional Frames`` When sprite's animation timings do not match the scene framerate, move keyframes to the nearest whole frame. Otherwise, use fractional frames to preserver timing.

***
</details>