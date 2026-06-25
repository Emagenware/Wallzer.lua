# Quick start

Create a `main.lua` file inside a Wallzer wallpaper or extension project, then require the runtime:

```lua
local wallzer = require("wallzer")
```

## Animate state

Use `wallzer.on_update(callback)` for animation, input, physics, and state changes.

```lua
local rotation = 0

wallzer.on_update(function(dt)
  rotation = rotation + 16 * dt
  wallzer.set_rotation(math.sin(wallzer.time()) * 2)
end)
```

## Draw custom overlays

Use `wallzer.on_draw(callback)` for shapes, text, sprites, and procedural effects.

```lua
wallzer.on_draw(function()
  local mouse = wallzer.mouse()

  wallzer.draw_glow(mouse.x, mouse.y, 90, 1, 1, 1, 0.35)
  wallzer.draw_text("Wallzer", 48, 64, 28, 1, 1, 1, 0.9)
end)
```

## React to the mouse

```lua
wallzer.on_draw(function()
  local mouse = wallzer.mouse()

  if wallzer.any_mouse_down() then
    wallzer.vfx.ripple(mouse.x, mouse.y, 180, 0.18)
  end
end)
```

## Read music integrations

```lua
wallzer.on_draw(function()
  local track = wallzer.music.now_playing("auto")
  local bands = wallzer.music.visualizer(24, "auto")

  if track and track.title then
    wallzer.draw_text(track.title, 40, 48, 22, 1, 1, 1, 0.9)
  end

  for i, level in ipairs(bands) do
    wallzer.draw_rectangle(i * 18, 720, 12, -level * 120, 1, 1, 1, 0.85)
  end
end)
```
