# Documentation authoring

Wallzer's docs viewer reads markdown from GitHub first and falls back to local files bundled with the website.

## GitHub source

The viewer checks:

1. `Emagenware/Wallzer.lua/README.md`
2. Markdown files in `Emagenware/Wallzer.lua/docs/`

When those files are public, the website renders them directly in the browser.

## Local source

Local docs live in `wallzer.art/public/docs`.

Add a markdown file, then list it in `manifest.json`. Each object becomes a page in the docs viewer:

```json
[
  {
    "title": "Quick start",
    "description": "Create your first Wallzer script.",
    "file": "/docs/01-quick-start.md"
  }
]
```

## Regenerate the API reference

```bash
npm run docs:generate
```

The generator parses `resources/lua/wallzer.lua` and rewrites the generated markdown pages in `public/docs`.

## Uploading to GitHub

Upload `public/docs/README.md` as the repository README, then upload the numbered markdown files into the repository's `docs/` directory.
