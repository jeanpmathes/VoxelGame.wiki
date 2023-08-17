This page lists the buffers used to render a section and describes how the data in these buffers is formatted.

## Basic Buffer
The basic buffer is meant for all blocks that consist just out of quads.
Each quad has four uint associated with it, which are spread over the vertices of that quad.
Simple blocks where each block completly fills out a block space are placed in this buffer.
This buffer exsits twice per section, one instance for opaque parts and one instance for transparent parts.

`int: ---- ---- ---- ---- ---i iiii iiii iiii (i: texture index)` \
`int: tttt tttt t--- ---- ---- ---- ---- --ra (t: tint; r: rotate texture; a: animated)` \
`int: uuuu uuuu uuuu uuuu u--- ---- llll hhhh (u: u components of UV in base17; hl: texture repetition)` \
`int: vvvv vvvv vvvv vvvv v--- ---- ---- ---- (v: v components of UV in base17)` 

For the UV coordinates base17 is used as each component is in the range [0, 1] which is mapped to [0, 16].

## Foliage Buffer
The foliage buffer is for all plant blocks that use foliage animations.
Each quad has four uint associated with it, which are spread over the vertices of that quad.
Simple blocks where each block completly fills out a block space are placed in this buffer.

`int: ---- ---- ---- ---- ---i iiii iiii iiii (i: texture index)` \
`int: tttt tttt t--- ---- ---- ---- ---- --ra (t: tint; r: rotate texture; a: animated)` \
`int: uuuu uuuu uuuu uuuu u--- ---- ---- --du (u: u components of UV in base17; d: double size; u: upper part)` \
`int: vvvv vvvv vvvv vvvv v--- ---- ---- ---- ([not used](v: v components of UV in base17))`


## Fluid Buffer
The fluid buffer is meant for the fluids.
Each quad has four uint associated with it, which are spread over the vertices of that quad.
This buffer exsits twice per section, one instance for opaque parts and one instance for transparent parts.

`int: ---- ---- ---- ---- ---i iiii iiii iiii (i: texture index)` \
`int: tttt tttt t--- ---- ---- ---- ---- --ra (t: tint; r: rotate texture; a: animated)` \
`int: uuuu uuuu uuuu uuuu u--- ---- llll hhhh (u: u components of UV in base17; hl: texture repetition)` \
`int: vvvv vvvv vvvv vvvv v--- ---- ---- ---- (v: v components of UV in base17)` 

For the UV coordinates base17 is used as each component is in the range [0, 1] which is mapped to [0, 16].