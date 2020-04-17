# Welcome to the blender-addon-equalizerer wiki!

## General
This simple Blender-Addon will transform a mesh into a 3D Equalizer.
It will bake different frequancy-ranges to copies of the source mesh.

For a better result you might want to use rows.
Any row will have a frame offset, so it will look like the soundwave moves to the distance.

The addon will bake the fcurve to normal keyframes, like location, rotation or size. and also to materials (such as emission-strength etc.)

If there are multiple animations on the source-object, they will be all animated.

The baking will take some time (depends on song length, object count and animation count)

## fcurve animation issue
The main problem with sound baking is, there are limited possibilities for other animation, ater the curve was baked, it can not be edited.

If you like to have more movement in your scene you might want to add a modifier to your source-object first...

## How to use this plugin

### Install
First you have to install the addon.
Like any other addon you have to do the following:
1. Download the ZIP
2. Open Blender
3. Menu Edit -> Preferences...
4. Go to Add-ons
5. Click Install
6. Chose the ZIP
7. Check the Checkbox to enable the Addon

### Use the addon

Create a mesh (meshes and surfaces are allowed)
[[images/01.png]]

Change your object to the max size, when the sound is at 100%
The baked sound fcurve will manipulate your object between 0 and 1, so when there is no sound, the object will have the size 0! After resizing your mesh, don't forget to apply the size to it...
To change this, you have to add a fcurve modifier to your object BEFORE you apply the addon.
[[images/02.gif]]

If you have an object with a emission material, you also can adjust the strength of the light.
[[images/03.gif]]

Add the sound you like to process to the Video Editor of Blender.
If you have multiple sound-sequences added, you can select the desired sequence from the dropdown.
The offset of the sound-sequence will be baked to the animation.
[[images/04.gif]]

Start the Equalizerer addon, by selecting Object -> Equalizerer in the 3D-View
[[images/05.png]]

### Settings
[[images/06.png]]

#### Frequency Start
Sets the start frequency

#### Frequency End
Defines the end frequency

#### Bar Fraction
This defines the size of every bar, it will be calculated like so:
previous-frequency-difference * 2 + previous-frequency-difference * fraction
Smaller values will last in a smaller bar count...

#### Bars Offset
This defines how big the distance is between every bar, "1" means "distance is equal the size", so every bar will be next to each other.

#### Row Count
This defines how many rows you like to have in your equalizer.
Be aware, with this number, it's getting time consuming if you put great values here (it will multiply by the bars-count...)

#### Row offset in frames
With this value you set the frame count every row will be behind the first row.
Frames are the only possibility to set the start of the baking, so if you like to have closer values, you have to change the fps of your video (eg 60fps)

#### Rows Offset
Same as "Bar Offset", it defines the distance between every row

#### Sound sequence
This dropdown shows every sound sequence available in the Video Editor

#### Bake sound
This checkbox will start the baking, this can take some times, so be aware, the sound will be baked this often:
"count of animations on the source object" x "bars count" x "rows count"
So take a coffee and click that button...

[[images/07.png]]

The source object will remain unchanged, so you have to hide it or delete it.
[[images/08.png]]

Here you see the animation result
[[images/09.gif]]
[[https://www.instagram.com/p/B-1gdW1F3Xt/?utm_source=ig_web_button_share_sheet]]

This shows the result for the material
[[images/10.png]]
