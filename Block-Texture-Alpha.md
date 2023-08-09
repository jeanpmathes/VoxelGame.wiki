# Block Texture Alpha
The alpha values of quad textures are separated into multiple ranges, which have different effects on how the quad is handled:

* From 0 to 0.1: If the quad is part of a non-opaque mesh, the hit is ignored. In opaque meshes, this falls into the next range.
* From 0.1 to 0.3: No tint is applied to the fragment and the alpha value is changed to 1.0.
* From 0.3 to 1.0: The alpha value is changed to 1.0.