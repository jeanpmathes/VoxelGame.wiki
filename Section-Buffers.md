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

# Legacy

## Simple Buffer
The simple buffer is meant for full blocks where each side can be rendered separately.

`int: uv-- llll hhhh ---- -xxx xxyy yyyz zzzz (uv: texture coords; hl: texture repetition; xyz: position)`

`int: tttt tttt t--n nn-a ---i iiii iiii iiii (t: tint; n: normal; a: animated; i: texture index)`

❗ The bit before the texture index should not be used, so it is available in case the texture index range is expanded.

## Complex Buffer
This buffer is used for blocks that are always rendered completly.

`float: 32bit (x position)`

`float: 32bit (y position)`

`float: 32bit (z position)`

`int: nnnn nooo oopp ppp- ---- --uu uuuv vvvv (nop: normal; uv: texture coords)`

`int: tttt tttt t--- ---a ---i iiii iiii iiii (t: tint; a: animated; i: texture index)`

❗ The bit before the texture index should not be used, so it is available in case the texture index range is expanded.

## Varying Height Block

`int: uv-- llll hhhh ---- -xxx xxey yyyz zzzz (uv: texture coords; hl: texture repetition; xyz: position; e: lower/upper end)`

`int: tttt tttt tnnn hhhh ---i iiii iiii iiii (t: tint; n: normal; h: height; i: texture index)`

Varying height blocks can have different heights and are a mix of simple and liquid buffers.

❗ The bit before the texture index should not be used, so it is available in case the texture index range is expanded.

## Plants

### Cross Plants

`int: ---- ---- ---- ---- -xxx xxyy yyyz zzzz (xyz: position)`

`int: tttt tttt tulh ---- ---i iiii iiii iiii (t: tint; u: has upper; l: lowered; h: height; i: texture index)`

❗ The bit before the texture index should not be used, so it is available in case the texture index range is expanded.

### Crop Plants

`int: o--- ssss ---- ---- -xxx xxyy yyyz zzzz (o: orientation; s: shift, xyz: position)`

`int: tttt tttt tulh ---c ---i iiii iiii iiii (t: tint; u: has upper; l: lowered; h: height; c: crop type; i: texture index)`

❗ The bit before the texture index should not be used, so it is available in case the texture index range is expanded.

## Fluid Buffer
This buffer layout is used for both fluid types.

`int: uv-- llll hhhh ---- -xxx xxey yyyz zzzz (uv: texture coords; hl: texture repetition; xyz: position; e: lower/upper end)`

`int: int: tttt tttt t--- -nnn hhhh dlll siii iiii (t: tint; n: normal; h: side height; d: direction; l: level; s: isStatic; i: texture index)`

The side height is a number from -1 to 7, but 1 is added so it fits into 4 bit. Every liquid has 4 different textures and there can only be 32 different fluids. This results in 128 different texture ids.