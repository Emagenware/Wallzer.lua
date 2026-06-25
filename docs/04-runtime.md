# Runtime input and environment

| API | Purpose |
| --- | --- |
| `wallzer.time()` | Returns elapsed runtime seconds. |
| `wallzer.delta_time()` | Returns the frame delta in seconds. |
| `wallzer.mouse()` | Returns the current pointer state in wallpaper coordinates. |
| `wallzer.screen_size()` | Returns the active desktop or wallpaper canvas size. |
| `wallzer.date()` | Returns local date and time data from the native runtime. |
| `wallzer.mouse_down(button)` | Checks whether a specific mouse button is pressed. |
| `wallzer.any_mouse_down()` | Checks whether any mouse button is pressed. |
| `wallzer.key_down(key)` | Checks whether a key is currently pressed. |

### `wallzer.time()`

Returns elapsed runtime seconds.

**Returns:** `number`

This function does not take parameters.

### `wallzer.delta_time()`

Returns the frame delta in seconds.

**Returns:** `number`

This function does not take parameters.

### `wallzer.mouse()`

Returns the current pointer state in wallpaper coordinates.

**Returns:** `table`

This function does not take parameters.

### `wallzer.screen_size()`

Returns the active desktop or wallpaper canvas size.

**Returns:** `table`

This function does not take parameters.

### `wallzer.date()`

Returns local date and time data from the native runtime.

**Returns:** `table`

This function does not take parameters.

### `wallzer.mouse_down(button)`

Checks whether a specific mouse button is pressed.

**Returns:** `boolean`

| Parameter | Description |
| --- | --- |
| `button` | Mouse button number. Use `1` for primary or omit for primary. |

### `wallzer.any_mouse_down()`

Checks whether any mouse button is pressed.

**Returns:** `boolean`

This function does not take parameters.

### `wallzer.key_down(key)`

Checks whether a key is currently pressed.

**Returns:** `boolean`

| Parameter | Description |
| --- | --- |
| `key` | Keyboard key name. |
