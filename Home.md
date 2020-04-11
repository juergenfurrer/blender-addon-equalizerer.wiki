# Welcome to the blender-addon-equalizerer wiki!

## General
This simple Bender-Addon will transform a mesh into a 3D Equalizer.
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
The baked sound fcurve will manipulate your object between 0 and 1, so when there is no sound, the object will have the size 0!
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

#### Frequency End

#### Bar Fraction

#### Bars Offset

#### Row Count

#### Row offset in frames

#### Bars Offset

#### Sound sequence

#### Bake sound

[[images/07.png]]

[[images/08.png]]

[[images/09.gif]]

[[images/10.png]]
