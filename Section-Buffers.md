# Section Buffers
This page lists the buffers used to render a section and describes how the data in these buffers is formatted.

## Simple Buffer
The simple buffer is meant for full blocks where each side can be rendered separately.

`int: uvll lllh hhhh --xx xxxx yyyy yyzz zzzz (uv: texture coords; hl: texture repetition; xyz: position)`

`int: tttt tttt t--n nn-- ---- iiii iiii iiii (t: tint; n: normal; i: texture index)`

## Complex Buffer
This buffer is used for blocks that are always rendered completly.

`float: 32bit (x position)`

`float: 32bit (y position)`

`float: 32bit (z position)`

`int: nnnn nooo oopp ppp- ---- --uu uuuv vvvv (nop: normal; uv: texture coords)`

`int: tttt tttt t--- ---- ---- iiii iiii iiii (t: tint; i: texture index)`