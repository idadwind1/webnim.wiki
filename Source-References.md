# Reference files

- [Feature coverage and limitations](Features-and-Limitations)
- [Publishing Webnim](PUBLISHING)
- [Scene and frame types](https://github.com/idadwind1/webnim/blob/main/src/document/types.ts)
- [Browser player implementation and interfaces](https://github.com/idadwind1/webnim/blob/main/src/player/index.ts)
- [JSON schema](https://github.com/idadwind1/webnim/blob/main/src/document/scene-v1.schema.json)
- [Reusable scene fixtures](https://github.com/idadwind1/webnim/tree/main/fixtures/)
- [Demo instructions](https://github.com/idadwind1/webnim/blob/main/demo/README.md)
- [Older builder and React API examples](https://github.com/idadwind1/webnim/blob/main/README.md)

## Demo fixtures

Run `npm run demo` from the repository root. Fixtures are standalone engine documents:

- `four-spaces.json`: coordinate spaces, dragging and transitions.
- `plane-transformations.json`: shear and complex mapping.
- `picture-in-picture.json`: synchronized insets.
- `greens-theorem.json`: circulation and area (`/#greens`).
- `all-animations.json`: event chapters (`/#animations`); regenerate it and its chapter metadata with `node scripts/create-animation-demo.mjs`.
- `manim-additions.json`: extended geometry, fields and tracing.

The demo’s **Run browser checks** exercises loading, camera behavior, resizing, overrides, failures and disposal. Use `npm test` for headless checks.

---

[Wiki home](Home) · [Quick start](Quick-Start)
