# Math and collision helpers

| API | Purpose |
| --- | --- |
| `wallzer.clamp(value, minimum, maximum)` | Constrains a number between minimum and maximum values. |
| `wallzer.lerp(from, to, amount)` | Interpolates between two numbers. |
| `wallzer.oscillate(speed, minimum, maximum)` | Oscillates between minimum and maximum using runtime time. |
| `wallzer.distance(x1, y1, x2, y2)` | Returns distance between two points. |
| `wallzer.rects_overlap(a, b)` | Checks if two rectangle tables overlap. |
| `wallzer.circles_overlap(a, b)` | Checks if two circle tables overlap. |

### `wallzer.clamp(value, minimum, maximum)`

Constrains a number between minimum and maximum values.

**Returns:** `number`

| Parameter | Description |
| --- | --- |
| `value` | Value value. |
| `minimum` | Minimum value. |
| `maximum` | Maximum value. |

### `wallzer.lerp(from, to, amount)`

Interpolates between two numbers.

**Returns:** `number`

| Parameter | Description |
| --- | --- |
| `from` | From value. |
| `to` | To value. |
| `amount` | Normalized value. Most color and alpha values use `0.0` to `1.0`. |

### `wallzer.oscillate(speed, minimum, maximum)`

Oscillates between minimum and maximum using runtime time.

**Returns:** `number`

| Parameter | Description |
| --- | --- |
| `speed` | Speed value. |
| `minimum` | Minimum value. |
| `maximum` | Maximum value. |

### `wallzer.distance(x1, y1, x2, y2)`

Returns distance between two points.

**Returns:** `number`

| Parameter | Description |
| --- | --- |
| `x1` | X1 value. |
| `y1` | Y1 value. |
| `x2` | X2 value. |
| `y2` | Y2 value. |

### `wallzer.rects_overlap(a, b)`

Checks if two rectangle tables overlap.

**Returns:** `boolean`

| Parameter | Description |
| --- | --- |
| `a` | A value. |
| `b` | B value. |

### `wallzer.circles_overlap(a, b)`

Checks if two circle tables overlap.

**Returns:** `boolean`

| Parameter | Description |
| --- | --- |
| `a` | A value. |
| `b` | B value. |
