# Aseprite

<details>
<summary>Sync</summary>

## Sync

``Location`` : Aseprite > File > Sync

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

Plugin settings. Available only when plugin is not connected.

* ``Server/Port`` Connection settings for advanced users.

***
</details>

# Blender

(WIP)

# Preferences

(WIP)