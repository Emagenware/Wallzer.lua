# Drawing

| API | Purpose |
| --- | --- |
| `wallzer.clear(red, green, blue, alpha)` | Clears the drawing canvas with a normalized RGBA color. |
| `wallzer.draw_rectangle(x, y, width, height, red, green, blue, alpha)` | Draws a filled rectangle. |
| `wallzer.draw_circle(x, y, radius, red, green, blue, alpha)` | Draws a filled circle. |
| `wallzer.draw_glow(x, y, radius, red, green, blue, alpha)` | Draws a soft radial glow. |
| `wallzer.draw_soft_ellipse(x, y, width, height, red, green, blue, alpha)` | Draws a blurred ellipse useful for haze, light, and shadow. |
| `wallzer.draw_ring(x, y, radius, width, blur, red, green, blue, alpha)` | Draws a ring with optional blur. |
| `wallzer.draw_line(x1, y1, x2, y2, width, red, green, blue, alpha)` | Draws a line segment. |
| `wallzer.draw_text(text, x, y, size, red, green, blue, alpha)` | Draws text at a position with a requested size and color. |
| `wallzer.draw_image(asset, x, y, width, height, rotation, opacity)` | Draws an image asset. |
| `wallzer.draw_sprite(asset, x, y, width, height, source_x, source_y, source_width, source_height, rotation, opacity)` | Draws a rectangular region from an image asset. |

### `wallzer.clear(red, green, blue, alpha)`

Clears the drawing canvas with a normalized RGBA color.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_rectangle(x, y, width, height, red, green, blue, alpha)`

Draws a filled rectangle.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x` | X value. |
| `y` | Y value. |
| `width` | Width value. |
| `height` | Height value. |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_circle(x, y, radius, red, green, blue, alpha)`

Draws a filled circle.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x` | X value. |
| `y` | Y value. |
| `radius` | Radius value. |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_glow(x, y, radius, red, green, blue, alpha)`

Draws a soft radial glow.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x` | X value. |
| `y` | Y value. |
| `radius` | Radius value. |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_soft_ellipse(x, y, width, height, red, green, blue, alpha)`

Draws a blurred ellipse useful for haze, light, and shadow.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x` | X value. |
| `y` | Y value. |
| `width` | Width value. |
| `height` | Height value. |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_ring(x, y, radius, width, blur, red, green, blue, alpha)`

Draws a ring with optional blur.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x` | X value. |
| `y` | Y value. |
| `radius` | Radius value. |
| `width` | Width value. |
| `blur` | Blur value. |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_line(x1, y1, x2, y2, width, red, green, blue, alpha)`

Draws a line segment.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x1` | X1 value. |
| `y1` | Y1 value. |
| `x2` | X2 value. |
| `y2` | Y2 value. |
| `width` | Width value. |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_text(text, x, y, size, red, green, blue, alpha)`

Draws text at a position with a requested size and color.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `text` | Text value. |
| `x` | X value. |
| `y` | Y value. |
| `size` | Size value. |
| `red` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `green` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `blue` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `alpha` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_image(asset, x, y, width, height, rotation, opacity)`

Draws an image asset.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `asset` | Asset path relative to the current wallpaper or extension package. |
| `x` | X value. |
| `y` | Y value. |
| `width` | Width value. |
| `height` | Height value. |
| `rotation` | Rotation value. |
| `opacity` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.draw_sprite(asset, x, y, width, height, source_x, source_y, source_width, source_height, rotation, opacity)`

Draws a rectangular region from an image asset.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `asset` | Asset path relative to the current wallpaper or extension package. |
| `x` | X value. |
| `y` | Y value. |
| `width` | Width value. |
| `height` | Height value. |
| `source_x` | Source x value. |
| `source_y` | Source y value. |
| `source_width` | Source width value. |
| `source_height` | Source height value. |
| `rotation` | Rotation value. |
| `opacity` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
