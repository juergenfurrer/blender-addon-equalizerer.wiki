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

## How to

