# wallzer.lua

Wallzer Lua scripts can drive wallpapers, desktop extensions, widgets, visual effects, and lightweight interactive scenes.

This documentation set is generated from `resources/lua/wallzer.lua` and split into small pages so the website, GitHub, and future in-app docs can all read the same files.

## What you can build

- Live wallpapers with media-aware effects.
- Desktop widgets and extensions.
- Cursor-reactive visual effects.
- Discord, Cider, and Spotify reactive scenes.
- Lightweight interactive desktop toys and games.

## Runtime model

- Use `wallzer.on_update(callback)` for state changes and physics.
- Use `wallzer.on_draw(callback)` for drawing custom shapes, text, sprites, and effects.
- Coordinates are in wallpaper canvas pixels.
- Color channels are normalized floats from `0.0` to `1.0`.
- Assets are resolved from the current wallpaper or extension package.

## API pages

| Page | APIs |
| --- | ---: |
| [Lifecycle](docs/02-lifecycle.md) | 2 |
| [Transforms and layer state](docs/03-transforms.md) | 6 |
| [Runtime input and environment](docs/04-runtime.md) | 8 |
| [Drawing](docs/05-drawing.md) | 10 |
| [Image effects](docs/06-effects.md) | 6 |
| [Integrations](docs/07-integrations.md) | 6 |
| [Audio](docs/08-audio.md) | 2 |
| [Math and collision helpers](docs/09-math.md) | 6 |

## Generated coverage

This docs set currently covers **46** public `wallzer.lua` APIs.
