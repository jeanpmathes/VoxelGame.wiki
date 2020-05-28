# Section Buffers
This page lists the buffers used to render a section and describes how the data in these buffers is formatted.

## Simple Buffer
The simple buffer is meant for full blocks where each side can be rendered separately.

`int: ---- ---- ---n nnxx xxxx yyyy yyzz zzzz (n: normal; xyz: position)`

`int: tttt tttt t--- -uv- ---- iiii iiii iiii (t: tint; uv: texture coords; i: texture index)`

## Complex Buffer
This buffer is used for blocks that are always rendered completly.

`float: 32bit (x position)`

`float: 32bit (y position)`

`float: 32bit (z position)`

`int: nnnn nooo oopp ppp- ---- --uu uuuv vvvv (nop: normal; uv: texture coords)`

`int: tttt tttt t--- ---- ---- iiii iiii iiii (t: tint; i: texture index)`