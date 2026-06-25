# Lifecycle

| API | Purpose |
| --- | --- |
| `wallzer.on_update(callback)` | Registers logic that runs once per frame before draw callbacks. |
| `wallzer.on_draw(callback)` | Registers rendering code that runs once per frame. |

### `wallzer.on_update(callback)`

Registers logic that runs once per frame before draw callbacks.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `callback` | Function called by Wallzer at the matching lifecycle moment. |

#### Example

```lua
local speed = 80
local x = 0

wallzer.on_update(function(dt)
  x = x + speed * dt
end)
```


### `wallzer.on_draw(callback)`

Registers rendering code that runs once per frame.

**Returns:** `nil`

| Parameter | Description |
| --- | --- |
| `callback` | Function called by Wallzer at the matching lifecycle moment. |

#### Example

```lua
wallzer.on_draw(function()
  local mouse = wallzer.mouse()
  wallzer.draw_glow(mouse.x, mouse.y, 80, 1, 1, 1, 0.35)
end)
```

