## Types
| Name | Description | Example |
|------|-------------|---------|
| Integer | integer value. | `4` |
| Float | floating point value. | `2,3` |
| String | character string. | `Hello!` |
| CPos | vector in game scale. | `1024,512,64` |
| MPos | vector in tile scale. | `3,4` |
| Color | color with r, g, b and a channel. | `128,128,128,255` |
## Teams
| ID | Team |
|----|---------|
| 0 | Neutral |
| 1 | Enemy |
| 2 | Friendly |
| 3-7 | Enemy |
## Constants
| Name | Description | Value |
|------|-------------|-------|
| Pixel scale | Pixels per cell. | `24/cell` |
| Tile scale | tile unit per cell. | `1/cell` |
| Game scale | physical units per call. | `1024/cell` |
| Ticks | game loops per second. | `60/sec` |

![](https://i.imgur.com/Dx4ufQq.png)