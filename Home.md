# Image Paintings

## What is "Image Paintings"?
Simply put, Image Paintings is a mod that allows anyone to import images into their Terraria world as placeable objects. Players have the option to import paintings as tiles ( legacy variant ) or as "entities".

Tile paintings function as non-solid tiles, limiting where they can be placed: on open walled surfaces. On the other hand, entity paintings can be placed anywhere with no restrictions.

Tile paintings can be broken with a pickaxe whereas entity **paintings must be broken with a 'painting hammer', craft-able through assembling 5 pieces of wood anywhere.**

## How do I use the mod?
The command: "/paintingUI" brings up a small user interface where you can input the data of a painting and generate said painting. 

A brief explanation of what every parameter does is contained within the 'READ ME' box.

The 'READ ME' box also auto-updates in situations where an input is not of the expected type, it'll specify what is expected.

***

In case the UI does not work, players also have the option of using the "/painting" and "/paintingLegacy" command to spawn their respective paintings. 
The parameters for both commands are the same:
/painting <image url> <X Size> <Y Size> <OPTIONAL: Frame Duration> <OPTIONAL: Resolution X Size> <OPTIONAL: Resolution Y Size>"

*X and Y Size are both in tiles and only accepts whole numbers between 1 and 50

**Frame duration also expects a whole number, the parameter specifies how many ticks should be spent on each frame. In order for very small values to function as expected, you'll need to toggle alternative draw found in the mod configs.

***Resolution X and Y Size specifies the resolution of the imported image in pixels. It is HIGHLY recommended to downscale and reuse resolution, so the same image is not loaded into memory more times than needed.

## What formats do paintings support?
Image Paintings currently only support images formatted as PNGs, JPGs ( or JPEG ), and GIFs.

The mod, before attempting to load images, does a simple check on the url's extension. URLs that don't end with the extensions: ".png", ".jpg", ".jpeg", or ".gif" are ignored.

*GIFs are currently only supported on Windows.

## Why can't I load paintings? It say's I'm offline even though I'm not?
Before loading paintings, the mod does a connectivity check through sending a ping to Google. If this fails, then, by default, the mod assumes you're offline and does not attempt to download the necessary data to generate said painting as to prevent a possible crash.

However, this connectivity check is configurable and can be disabled through the mod configs.