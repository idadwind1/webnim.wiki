# Objects and expressions

Every object has an `id` and a `type`. IDs are unique within a space. References use `spaceName.objectId`, even when referring to an object in the same space.

Common object families include:

- Geometry: Point, Line, Arrow, Polygon, Circle, Rectangle, Arc and Bezier.
- Graphs: FunctionGraph, ParametricCurve, PolarGraph and ImplicitFunction.
- Relationships: PointOnCurve, Tangent, Angle and bounds helpers.
- Fields: ArrowVectorField, StreamLines and TracedPath.
- 3D: Sphere, Cube, Surface, Polyhedron and convex hulls.
- Labels/layouts: Text, MathTex, DecimalNumber, matrices, charts and graphs.
- Images: ImageMobject and ImageSequence.
- Composition: Group and PictureInPicture.

Use the exported `supportedObjects` list for the current inventory; the full schema and detailed authoring guide define each type's fields.

Numeric fields can accept safe mathematical expression strings where their type is `Scalar`. Expressions support declared parameters, `t`, arithmetic, constants such as `pi`, and supported mathematical functions. Write multiplication explicitly: `2 * sin(x)`. Geometry supplies local variables such as `x` for a FunctionGraph and `u, v` for a Surface.

Expressions are parsed mathematical expressions, not JavaScript. Function callbacks and arbitrary property access are unsupported.

## Cross-space point references

An object's scalar expressions can read a Point or PointOnCurve from another space:

```json
{
  "id": "connection",
  "type": "Line",
  "from": [0, 0],
  "to": ["controls.handle.x", "controls.handle.y"]
}
```

Here `controls.handle` must be a declared point. Its coordinates remain available when its space is hidden. These references follow dragging and seeking and use transformed Cartesian coordinates before camera projection. They connect mathematical coordinates, not screen positions between viewports. Destination coordinates still follow the destination space's native convention.

Missing references and dependency cycles are validation errors. These component references apply to object expressions, not event expressions.

---

[Wiki home](Home) · [Quick start](Quick-Start)
