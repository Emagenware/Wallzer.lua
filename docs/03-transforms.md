# Transforms and layer state

| API | Purpose |
| --- | --- |
| `wallzer.set_position(x, y)` | Moves the active wallpaper or extension layer. |
| `wallzer.set_scale(x, y)` | Scales the active layer on the x and y axes. |
| `wallzer.set_rotation(degrees)` | Rotates the active layer in degrees. |
| `wallzer.set_opacity(opacity)` | Sets alpha for the active layer. |
| `wallzer.set_tint(red, green, blue, alpha)` | Tints the active layer with normalized RGBA color values. |
| `wallzer.reset()` | Resets layer transform, opacity, and tint back to default state. |

### `wallzer.set_position(x, y)`

Moves the active wallpaper or extension layer.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x` | X value. |
| `y` | Y value. |

### `wallzer.set_scale(x, y)`

Scales the active layer on the x and y axes.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x` | X value. |
| `y` | Y value. |

### `wallzer.set_rotation(degrees)`

Rotates the active layer in degrees.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `degrees` | Degrees value. |

### `wallzer.set_opacity(opacity)`

Sets alpha for the active layer.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `opacity` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.set_tint(red, green, blue, alpha)`

Tints the active layer with normalized RGBA color values.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.reset()`

Resets layer transform, opacity, and tint back to default state.

**Returns:** `nil`

This function does not take parameters.
