# Adaptive subdivision

## Problem

A deformation field — a dent, a bulge, a fitted surface — varies inside
a triangle, but the mesh can only express variation at its vertices:
BlendShape and vertex interpolation are linear across each triangle.
Where the field curves, the surface needs more vertices; where it is
flat, added vertices are pure cost. The shape itself must not change:
subdivision here is densification, not retopology and not smoothing.

## Method

Adaptive midpoint subdivision driven by a measured criterion, iterated
with field recomputation:

1. Compute the field (per-vertex deltas) on the current mesh.
2. Select edges whose endpoint delta difference exceeds a threshold
   tied to the field itself, e.g.
   `max(absoluteFloor, fieldMax * ratio)`, and whose length exceeds a
   minimum edge length.
3. Split selected edges at their midpoints. Midpoints are shared
   through a cache keyed by the undirected edge, so adjacent triangles
   always use the same midpoint vertex: no cracks, no T-junctions.
   Triangle patterns by split-edge count: one split edge → 2 triangles,
   two → 3, three → 4 with a medial triangle.
4. Interpolate every attribute at each midpoint: position, normal,
   tangent xyz with the w sign, colour (including colors32), UV0–7
   by channel dimension (including 1-dimensional channels), bone
   weights, bindposes copied. Bone influences beyond four are kept
   where the mesh carries them; truncating to the top four is a
   stated decision, never a silent default. Non-triangle submeshes
   are carried through unchanged. Existing BlendShapes are carried
   by averaging the endpoints' delta vertices, delta normals, and
   delta tangents.
   Coincident seam vertices share one split decision: an edge at a
   seam splits on both sides or neither, its midpoint is the linear
   midpoint, and relaxation never moves a seam midpoint. In a
   two-split-edge triangle, the diagonal chosen is the shorter one.
5. Recompute the field on the subdivided mesh and repeat, up to a level
   cap. Estimate the resulting vertex and triangle counts before
   generating; a result past a vertex-count cap (an absolute cap and
   a multiple of the source count, the smaller of the two) is
   rejected and the original topology is kept. Hitting the cap is a
   stated outcome, never processed in silence.

Interpolated field values at new vertices are never used as the field:
they lie on the old linear interpolation, which is exactly the error
being removed. Step 5's recomputation is what buys the resolution.

**Inserted-vertex relaxation (Lloyd form).** Midpoint insertion
leaves the new vertices wherever the old edges were, which can be
uneven. Relaxing inserted vertices toward the centroid of their
surrounding region (Lloyd relaxation, density-weighted so
high-curvature areas keep their resolution) uniformizes the added
distribution. Only inserted vertices move; original vertices stay
exactly in place. Moving originals forces transfer of UV seams, bone
weights, and every existing delta onto the moved positions, and
changes the authored shape — that is retopology, a different feature
with its own cost. With subdivision off, relaxation changes nothing.

Other forms, for contrast: Loop subdivision smooths as it refines and
changes the shape — wrong tool when the shape must be preserved, and it
needs seam and hard-edge protection. A single-triangle barycentric
split around a picked point serves interactive editing, not a field
criterion.

## Sample code

```csharp
// Edge selection + shared midpoint cache (per subdivision pass).
var splitEdges = new HashSet<long>();
for (int t = 0; t + 2 < triangles.Length; t += 3)
{
    ConsiderEdge(triangles[t], triangles[t + 1]);
    ConsiderEdge(triangles[t + 1], triangles[t + 2]);
    ConsiderEdge(triangles[t + 2], triangles[t]);
}

void ConsiderEdge(int a, int b)
{
    float diff = (deltas[a] - deltas[b]).magnitude;
    if (diff <= threshold) return;
    if ((positions[a] - positions[b]).magnitude <= MinEdgeLength) return;
    splitEdges.Add(EdgeKey(a, b));
}

int Midpoint(int a, int b)
{
    long key = EdgeKey(a, b);
    if (midpointCache.TryGetValue(key, out int index)) return index;
    index = AddVertex(
        position: (positions[a] + positions[b]) * 0.5f,
        boneWeight: MergeTopFour(boneWeights[a], boneWeights[b]),
        blendShapeDeltas: AverageDeltas(a, b)); // per shape, per frame
    midpointCache[key] = index;
    return index;
}
```

## Merits

- Shape-preserving by construction: every new vertex lies on an
  existing edge, and every attribute is the linear interpolation the
  renderer itself would produce.
- Existing BlendShapes stay exact for linear shape fields and correct
  to interpolation error otherwise, because their deltas are per-vertex
  data interpolated by the same rule.
- Deterministic and local: the criterion is a number measured on the
  field, so results are reproducible and testable.

## Demerits

- Triangle count grows roughly two- to threefold per level inside the
  refined region; the cap, not the criterion, is what bounds the cost.
- Edge flow does not improve. Long thin triangles stay long and thin;
  only their count along the flow changes.
- Interpolated normals at midpoints are the average of the endpoint
  normals, not the true surface normals of a curved original; where
  that matters, normals are recomputed downstream.

## NEVER

- Never substitute interpolated field values for recomputation at new
  vertices.
- Never split an edge per triangle without a shared midpoint cache;
  that is how cracks and T-junctions are made.
- Never exceed the vertex cap silently; reject the subdivision and keep
  the original topology.
- Never use a smoothing subdivision scheme when the shape must be
  preserved.
- Never relax original vertices as part of subdivision; inserted
  vertices only, density-weighted.
- Never delete vertices in a subdivision pass; addition only, so every
  existing attribute index stays meaningful.
