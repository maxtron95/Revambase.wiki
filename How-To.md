This doc focuses on providing minimal example to serve as starting point, rather than going into things. Revambase is supposed to be used as an extension of Blender's own functionality and workflow, but teaching that is beyond the project scope.

## How Do I...

<details>
<summary>Start Painting Textures With Aseprite</summary>

## Start Painting Textures With Aseprite

1. Open "Pribambase" tab on the right side of blender's viewport, and press "Launch Aseprite".
2. Open the image used in the blendfile with Aseprite.
3. ... or use Sprite > New (or Sprite > Open) in the UV Editor to create one.
4. ... or create a file in Aseprite and press "Add to blendfile" in the popup.
5. Draw in Aseprite, and see the changes appear in Blender.
***
</details>

<details>
<summary>Connect to a running Aseprite application</summary>

## Connect to a running Aseprite application

1. In Aseprite press `File > Sync.`
2. In Blender press "Connect" on the addon panel.
***
</details>

<details>
<summary>Get Textures Shown On The 3D Object</summary>

## Get Textures Shown On The 3D Object

For that, the object should be UV unwrapped, and have a material that uses the sprite image as texture. Pribambase has a shortcut to set up the material. To start with UV mapping, tutorials above are pretty good.

1. Select a mesh object. Open Material tab in properties (checkered ball icon). Use "-" button on right side of the list to remove materials, if there's any.
2. In the addon panel, press New Pixel Material and pick your image in the opened popup and press OK. Other options there are worth exploring.
***
</details>

<details>
<summary>Show UV Map In Aseprite</summary>

## Show UV Map In Aseprite

UV map shown in aseprite behaves simalar to blender's UV editor, you just need to turn it off.

1. Check "Show UV" in Aseprite's popup.
2. Select some faces in blender.
3. When you change the UV map, it will update in Aseprite, as long as the sprite is open.

If the UV map layer is empty, try changing "UV Style" in the addon popup.
***
</details>

<details>
<summary>Fix Texture Stretch On The Object</summary>

## Fix Texture Stretch On The Object

For a quick and dirty starting point, in the edit mode press `U > Smart UV Project` and tweak some settings there.
***
</details>

<details>
<summary>Animate Textures</summary>

## Animate Textures

1. In Aseprite's popup check Animation.
2. Add a Frame Animation rig via Animate button in animation section addon panel.. Pick your sprite, other defaults are OK. This creates an UVWarp modifier, controlled with object property for frame number, available from the panel.
3. Below in the same panel pick a Tag (*Loop*, if your sprite has no tags). This applies keyframes generated from ase file.
4. ... Or use Frame property on the panel and add keyframes manually.
5. If your object didn't have a material assigned, use Create Pixel Material button on the same panel. In the popup pick the same image and check Animated.
***
</details>

<details>
<summary>Add Animated Sprite As A Plane</summary>

## Add Animated Sprite As A Plane

There' are shortcuts to create a plane or a billboard (a plane that always faces camera) on addon panel. The first icon uses an existing image, the second one allow to open it from a file, and the last one creates an empty canvas. Aseprite and Blender need to be connected for this.
***
</details>

<details>
<summary>Only Play The Current Sprite's Animation In Blender</summary>

## Only Play The Current Sprite's Animation In Blender

Click on the stopwatch icon in animation section of addon panel while animated object selected. Click it again to turn back to the whole timeline.
***
</details>

<details>
<summary>Play Multiple Animations In The Same Scene</summary>

## Play Multiple Animations In The Same Scene

Pribambase generates actions from sprites and timeline tags, if the Animation is checked for that sprite in Aseprite. These actions can be used with Blender's Non-linear Animation.

Actions are updated realtime, just like textures. If the action strip has Length Sync turned on (default), its length will be refreshed automatically.
***
</details>

<details>
<summary>Set Up Grid In Blender</summary>

## Set Up Grid In Blender

Pribambase's default values assume one step in the viewport grid is one pixel. So it makes sense to use e.g. 10px/unit or 32, as opposed to the default 1. Every viewport has its own separate grid. There's a "Pixel Grid" shortcut in the addon panel that does it for every open viewport. It uses the same approach as Sprytile's util, or Mort's tutorial.
***
</details>

<details>
<summary>Make 2D Image Always Face The Camera</summary>

## Make 2D Image Always Face The Camera

This can be done by adding **Copy Rotation** (or **Track To**) object constraint - select the object, then it's in Tracking column in ``Properties Editor > Object Constraints > Add.`` Then choose camera as target, and guess the right values for the **Track Axis/Up** properties. When using Pribambase's sprite plane shortcuts, choosing **Facing** to be **Camera** or **Camera XY** does that automatically.
***
</details>

<details>
<summary>Assign Keyboard Shortcuts</summary>

## Assign Keyboard Shortcuts

1. Blender: alas, the usual right-click trick doesn't seem to work with addons. So, open Edit > Preferences > Keymap and type "pribambase" into the search field - that'll leave only the entries for this addon.
2. Aseprite: same as usual, "Edit > Keyboard Shortcuts" and type the menu item into the search box.
***
</details>

<details>
<summary>Render Pixelated Image</summary>

## Render Pixelated Image

Pribambase doesn't need to do anything about rendering. Use the compositor, or just render an image or image sequence and process with Aseprite/ImageMagick/...
***
</details>

<details>
<summary>Make Pipette Tool In Aseprite Ignore The UV Map Layer</summary>

## Make Pipette Tool In Aseprite Ignore The UV Map Layer

In tool options on top, change **Sample** to **Current Layer**.
***
</details>

<details>
<summary>Clean Up All Animation-Related Stuff</summary>

## Clean Up All Animation-Related Stuff

As long as you haven't deleted the non-spritesheet image, it's possible - go to UV editor's side panel, and click on a "Trash Can" icon near the sprite location.
***
</details>

<details>
<summary>Use With Aseprite And Blender Running On Different PCs</summary>

## Use With Aseprite And Blender Running On Different PCs

Wouldn't call it the intended use, but it's possible as long as the devices are in the **same local network**. 

For that, first, find the **local** IP address for the PC that runs **Blender** - use ipconfig command, or check the router's control panel, or any other method. Then, enter it in Aseprite's sync settings "Host" field. Finally, uncheck "Only Local Connections" in blender addon settings. Do not try running it over the internet - it's not that secure, and passes hefty amounts of raw data.
***
</details>