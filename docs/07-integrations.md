# Integrations

| API | Purpose |
| --- | --- |
| `wallzer.discord.status()` | Reads Discord bridge state exposed by Wallzer. |
| `wallzer.discord.pinged()` | Returns whether the Discord ping counter increased since the last call. |
| `wallzer.cider.now_playing()` | Reads now-playing data from Cider. |
| `wallzer.spotify.now_playing()` | Reads now-playing data from Spotify. |
| `wallzer.music.now_playing(preferred_source)` | Reads now-playing data from the preferred or automatic music source. |
| `wallzer.music.visualizer(bands, preferred_source)` | Returns music level bands for CAVA-style visualizers. |

### `wallzer.discord.status()`

Reads Discord bridge state exposed by Wallzer.

**Returns:** `table`

This function does not take parameters.

### `wallzer.discord.pinged()`

Returns whether the Discord ping counter increased since the last call.

**Returns:** `boolean, table`

This function does not take parameters.

#### Example

```lua
wallzer.on_update(function()
  local pinged = wallzer.discord.pinged()
  if pinged then
    wallzer.set_tint(0.35, 0.45, 1, 1)
  end
end)
```


### `wallzer.cider.now_playing()`

Reads now-playing data from Cider.

**Returns:** `table`

This function does not take parameters.

### `wallzer.spotify.now_playing()`

Reads now-playing data from Spotify.

**Returns:** `table`

This function does not take parameters.

### `wallzer.music.now_playing(preferred_source)`

Reads now-playing data from the preferred or automatic music source.

**Returns:** `table`

| Parameter | Description |
| --- | --- |
| `preferred_source` | `auto`, `cider`, or `spotify`. |

### `wallzer.music.visualizer(bands, preferred_source)`

Returns music level bands for CAVA-style visualizers.

**Returns:** `table`

| Parameter | Description |
| --- | --- |
| `bands` | Bands value. |
| `preferred_source` | `auto`, `cider`, or `spotify`. |

#### Example

```lua
wallzer.on_draw(function()
  local bands = wallzer.music.visualizer(24, "auto")
  for i, level in ipairs(bands) do
    wallzer.draw_rectangle(i * 18, 720, 12, -level * 120, 1, 1, 1, 0.85)
  end
end)
```

