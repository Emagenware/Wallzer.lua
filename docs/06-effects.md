# Image effects

| API | Purpose |
| --- | --- |
| `wallzer.vfx.ripple(x, y, radius, strength)` | Adds a localized image ripple. |
| `wallzer.vfx.wave(y, radius, strength, phase)` | Adds horizontal image wave distortion. |
| `wallzer.vfx.bloom(radius, intensity)` | Adds bloom around bright areas. |
| `wallzer.vfx.fog(amount, scale, offset_x, offset_y, start_y)` | Adds procedural fog over the current image layer. |
| `wallzer.vfx.refraction(amount, scale, offset_x, offset_y, start_y, feather)` | Adds refractive distortion over the current image layer. |
| `wallzer.vfx.vignette(intensity, radius)` | Darkens the edges of the current image layer. |

### `wallzer.vfx.ripple(x, y, radius, strength)`

Adds a localized image ripple.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `x` | X value. |
| `y` | Y value. |
| `radius` | Radius value. |
| `strength` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

#### Example

```lua
wallzer.on_draw(function()
  local mouse = wallzer.mouse()
  if wallzer.any_mouse_down() then
    wallzer.vfx.ripple(mouse.x, mouse.y, 180, 0.18)
  end
end)
```


### `wallzer.vfx.wave(y, radius, strength, phase)`

Adds horizontal image wave distortion.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `y` | Y value. |
| `radius` | Radius value. |
| `strength` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `phase` | Phase value. |

### `wallzer.vfx.bloom(radius, intensity)`

Adds bloom around bright areas.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `radius` | Radius value. |
| `intensity` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.vfx.fog(amount, scale, offset_x, offset_y, start_y)`

Adds procedural fog over the current image layer.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `amount` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `scale` | Scale value. |
| `offset_x` | Offset x value. |
| `offset_y` | Offset y value. |
| `start_y` | Start y value. |

### `wallzer.vfx.refraction(amount, scale, offset_x, offset_y, start_y, feather)`

Adds refractive distortion over the current image layer.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `amount` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `scale` | Scale value. |
| `offset_x` | Offset x value. |
| `offset_y` | Offset y value. |
| `start_y` | Start y value. |
| `feather` | Feather value. |

### `wallzer.vfx.vignette(intensity, radius)`

Darkens the edges of the current image layer.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `intensity` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |
| `radius` | Radius value. |
