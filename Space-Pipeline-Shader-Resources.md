The space pipeline does animation, raytracing and rasterization on the same data. For this, many resources are bound. 

# Compute Resources 

The compute resources are used for animation and raytracing.

## CBV 

| reg | space0 | space1 | space2 | space3+ |
| --- | --- | --- | --- | --- |
| 0 | camera | - | - | animation data |
| 1 | global constants | - | - | - |
| 2 | material constants (local) | - | - | - |
| 3+ | instance constants | - | - | - |

## SRV 

| reg | space0 | space1 | space2 | space3+ |
| --- | --- | --- | --- | --- |
| 0 | bvh | texture slot 1 | texture slot 2 | animation src |
| 1+ | geometry | texture slot 1 | texture slot 2 | animation src |

## UAV


| reg | space0 |
| --- | --- |
| 0 | output texture |
