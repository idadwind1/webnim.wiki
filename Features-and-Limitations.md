# Features and limitations

Webnim implements its own declarative behavior inspired by mathematical animation tools; it is not a Python Manim runtime or a video-rendering pipeline.

Current boundaries include:

- Tables are intentionally excluded; matrix layouts remain available.
- SVG import and executable scene callbacks are unsupported.
- Text reveal does not provide full glyph-stroke writing or matching-text transforms.
- Path morphing has type and continuity restrictions; arbitrary text/mesh morphing is unsupported.
- Graph layouts do not automatically reconnect edges when individual vertices are animated.
- Raster image objects are 2D; 3D textured image planes are unsupported.
- Some bounds helpers cannot measure text or groups.
- Three.js line thickness is constrained by the platform.
- Camera roll and animated projection switching are unsupported.

Image loading and math-resource preparation are asynchronous. Runtime browser capability, asset loading and geometry diagnostics must be handled by the consuming app. For detailed supported/partial/excluded features, consult the coverage document below.

---

[Wiki home](Home) · [Quick start](Quick-Start)
