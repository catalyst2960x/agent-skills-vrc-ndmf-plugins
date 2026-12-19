# Surface fitting (shrinkwrap)

## Problem

A garment made for another body, or generated in an unfitted state,
must conform to a target surface. Vertices far from the surface float,
vertices spanning a concavity bridge over it, and vertices pushed too
far intersect it. Fitting is the operator that puts every vertex at a
stated relation to the target surface; weight transfer and shape
carrying then work from that correspondence.

## Method

Per-vertex projection onto the target, with the mode chosen per
product:

- **Closest point.** The BVH closest point on the target surface (see
  the BVH file). Every vertex gets a correspondence; in concavities
  the closest point can sit on the wrong wall of the fold.
- **Along the vertex normal.** A raycast in the normal direction (and
  its opposite) takes the first hit. This follows the surface the
  vertex faces and misses entirely where the normal does not point at
  the target.
- **Offset.** The landing point is displaced along the target surface
  normal at that point by a stated offset, so the fitted mesh rests on
  a shell above the target instead of coincident with it. The normal
  used is the feature's pseudonormal, not the winning triangle's face
  normal: at an edge or vertex hit, the angle-weighted sum of the
  incident faces' normals. The true offset surface is the Minkowski
  sum of the target with a ball, whose normal at a crease is the
  bisector of the incident faces; offsetting along one face's normal
  misses that surface by a factor of 1/cos(θ/2) and makes the result
  depend on which equidistant face won the tie-break.

After projection, an inside test finds vertices that ended inside the
target; they are re-placed at their closest point plus the offset.
Projection, inside correction, and offset are one operator, not a
step and its cleanup. Where only the intersecting region should move
(static penetration correction rather than whole-garment fitting),
the seeds are the penetrating samples only, vertices inside the
margin band stay still, and smoothing alternates with re-projection
onto the offset shell (see the penetration-correction file).

The fit is iterated with subdivision: project, measure the residual
(the distance field's variation the current triangles cannot express),
subdivide where the residual is large, and project again — the loop
from the subdivision file, with the fit residual as its criterion.

Both meshes are baked in a common space with shape weights at zero
before any projection. BlendShapes are carried by the operator rule
from the BlendShape file: per existing shape,
`fit(base + shape) − fit(base)`; the fitted base itself replaces the
original positions. Weights for the fitted mesh come from the
correspondence the projection established (see the robust weight
transfer file).

## Sample code

```csharp
// One projection pass with offset and inside correction.
for (int i = 0; i < count; i++)
{
    var p = positions[i];
    var closest = targetBvh.ClosestPoint(p, out var bary, out int tri);
    var surfaceNormal = Pseudonormal(target, tri, bary); // feature normal at the hit
    var fitted = closest + surfaceNormal * offset;
    if (targetBvh.IsInside(p))
        fitted = closest + surfaceNormal * offset; // same shell, from inside
    positions[i] = fitted;
    correspondence[i] = (tri, bary); // consumed by weight transfer
}

// Fit loop: project, subdivide on residual, project again.
for (int level = 0; level < maxLevels; level++)
{
    Project(mesh);
    var residual = MeasureResidual(mesh, targetBvh);
    var refined = SubdivideForField(mesh, residual); // subdivision file
    if (refined == null) break;
    mesh = refined;
}
Project(mesh);
```

## Merits

- Deterministic and measurable: the residual after fitting is a
  number, and the subdivision loop spends vertices exactly where that
  number is large.
- One correspondence serves positions, weights, and shape carrying.
- The offset shell keeps the fitted mesh off the target, which is
  where coincident surfaces produce rendering and contact noise.

## Demerits

- Closest-point projection flattens folds: a vertex over a crease
  lands on one wall and the fold's depth is lost.
- Along-normal projection has holes by construction; mixing modes per
  region is a product decision, not a default.
- Fitting cannot repair edge flow, and the garment's own
  self-intersections are untouched by any of the modes.

## NEVER

- Never fit against a target whose shape weights are not zeroed, or
  from a source that is not in the same stated space.
- Never leave a fitted vertex inside the target; the inside test and
  the push-out to the offset shell are part of the fit.
- Never claim a fit from the projection step alone; report the
  residual measured after fitting.
- Never fit positions without carrying the BlendShapes by the operator
  rule in the same operation.
