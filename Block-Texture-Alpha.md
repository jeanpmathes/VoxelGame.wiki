# Block Texture Alpha
The alpha values of block textures are separated into multiple ranges, which have different effects on how the texture is used:

* From 0 to 0.4: The fragment is discarded.
* From 0.4 to 0.6: No tint is applied to the fragment and the alpha value is changed to 1.0.
* From 0.6 to 1.0: The alpha value is changed to 1.0.