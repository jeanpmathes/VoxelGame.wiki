The space pipeline does animation, raytracing and rasterization on the same data. For this, many resources are bound. 

# Graphics Resources

The graphics resources are used for effect rendering.
Effects are drawn after raytracing is complete and use rasterization.

| reg | space0 | space1 |
| --- | --- | --- |
| 0 | custom data | time |
| 1 | instance data | - |

## SRV 

| reg | space0 |
| --- | --- |
| 0 | RT color output |
| 1 | RT depth output |

## UAV

| reg | space0 |
| --- | --- |
| 0 | - |

# Compute Resources 

The compute resources are used for animation and raytracing.

## CBV 

| reg | space0 | space1 |
| --- | --- | --- |
| 0 | camera | animation work index |
| 1 | custom data | animation work size |
| 2 | global constants | - |
| 3 | material constants (local) | - |
| 4+ | instance constants | - |

## SRV 

| reg | space0 | space1 | space2 | space3+ |
| --- | --- | --- | --- | --- |
| 0 | bvh | texture slot 1 | texture slot 2 | animation src |
| 1+ | geometry | texture slot 1 | texture slot 2 | animation src |

## UAV


| reg | space0 | space1 | space2 | space3+ |
| --- | --- | --- | --- | --- |
| 0 | color output | - | - | animation dst |
| 1 | depth output | - | - | animation dst |
| 2+ | - | - | - | animation dst |
