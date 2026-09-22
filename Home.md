# Webnim Wiki

Webnim is a TypeScript engine for interactive mathematical scenes, with declarative JSON, 2D and 3D rendering, draggable geometry and deterministic animations. Your application supplies its own interface and content.

## Get started

1. [Install and build the engine](Installation).
2. [Create your first browser scene](Quick-Start).
3. [Integrate the player into your application](App-Integration).

From the repository root, run `npm install` followed by `npm run demo` to open the separate demo app at http://localhost:1431.

## Author scenes

- [Scene documents and coordinate spaces](Scene-Documents)
- [Document fields, styles, expressions and resources](Document-Reference)
- [Objects and cross-space expressions](Objects-and-Expressions)
- [All 71 object types](Object-Reference)
- [Animation timing and composition](Animation)
- [All 54 animations and events](Animation-Reference)
- [Dragging, cameras and picture-in-picture](Interaction)

## Integrate and maintain

- [Browser player API](Player-API)
- [Headless evaluation and validation](Headless-Evaluation)
- [Application lifecycle](App-Integration)
- [Features and limitations](Features-and-Limitations)
- [Troubleshooting](Troubleshooting)
- [Source references](Source-References)

Use the document API for new integrations. The root package also exports an older builder API with different scene and frame types. These pages document Webnim's supported behavior, not Python Manim compatibility.

## Repository guides

- [Declarative scenes](DECLARATIVE-SCENES)
- [Manim reference coverage](MANIM-COVERAGE)
- [Publishing Webnim](PUBLISHING)
