# Decimation (QEM simplification)

## Problem

A mesh has more triangles than its use justifies — build size, vertex
shader cost, or a downstream process that needs a lighter proxy — and
the reduction must be bounded by a measured error, not by eye, while
keeping the attributes the mesh carries (UVs, bone weights, BlendShape
deltas) coherent at the new vertices.

## Method

Edge-collapse simplification with quadric error metrics (QEM):

1. Weld first. Coincident vertices are merged (position-weld) so the
   collapse graph sees the connectivity the renderer implies.
2. Per-vertex quadrics accumulate the plane equations of adjacent
   faces (position-only 3D, or extended with attribute terms).
3. Each edge's collapse cost is the quadric error at the optimal
   collapse point; when the optimum is degenerate, fall back to the
   endpoints and the midpoint and take the best.
4. Collapses run in cost order from a min-priority queue, one at a
   time, each guarded: the link condition (the collapse must not create
   non-manifold structure) and a normal-flip guard (a face whose normal
   turns past a dot threshold rejects the collapse).
5. Attributes at the collapse point are interpolated like positions:
   normals, tangents, colours (including colors32), UV0–7 by
   channel dimension, bone weights (influences beyond four kept
   where the mesh carries them, renormalized), and every
   BlendShape's deltas.
6. Stop at a target count or an error ceiling.

Feature terms beyond the base algorithm: UV (or other attributes)
inside the error metric so seams cost
error when they move; locks for submesh boundaries, UV seams, and
attribute seams (edges that may not collapse); double-precision
homogeneous quadrics normalized by the mesh bounds, with boundary,
original-normal, and swept-area terms and placement validation against
a surface envelope.

Boundary penalty planes are the soft form of
a boundary lock: for each boundary edge, add to both endpoints'
quadrics the plane that contains the edge and is perpendicular to its
face, weighted κ·ℓ² with ℓ the edge length, so the penalty scales
like the area-weighted face terms. A border then resists in-plane
erosion — the base metric offers no resistance there, because all
faces around a boundary vertex lie on one side — at a finite,
stated cost κ instead of the lock's infinite cost.

## Sample code

```csharp
// Collapse cost of one edge under the summed quadric of its endpoints.
float EdgeCost(int a, int b, out Vector3 place)
{
    var q = quadrics[a] + quadrics[b];
    if (TryOptimalPoint(q, out place))               // solves Q p = -b
        return Evaluate(q, place);
    place = positions[a];
    float best = Evaluate(q, place);
    float atB = Evaluate(q, positions[b]);
    if (atB < best) { best = atB; place = positions[b]; }
    var mid = (positions[a] + positions[b]) * 0.5f;
    float atMid = Evaluate(q, mid);
    if (atMid < best) { best = atMid; place = mid; }
    return best;
}

// Guard applied before a collapse is committed.
bool CollapseAllowed(int a, int b)
{
    if (IsLocked(a) || IsLocked(b)) return false;          // boundary / seam locks
    if (!LinkConditionHolds(a, b)) return false;           // manifold safety
    foreach (var face in FacesAround(a, b))
        if (NormalDotAfterCollapse(face, a, b) < MinNormalDot)
            return false;                                  // flip guard
    return true;
}
```

## Merits

- The error is a number with units; a target quality is a threshold,
  and the same machinery reports how much a given budget costs.
- Attributes are interpolated by the same rule as positions, so a
  decimated mesh keeps its skinning and shapes coherent.
- Locks give hard guarantees for the features error terms only price:
  submesh boundaries, seams, joints.

## Demerits

- Greedy order is not a global optimum; two runs with different tie
  breaks can differ, so determinism needs a stated tie rule.
- The metric under-reads across split vertices: a UV seam is two
  vertices, and collapsing one side does not see the other's error.
- Thin shells and non-manifold inputs stress the guards; a mesh that
  fails the link condition often simply stops early.
- Decimation cannot add resolution. It is not the inverse of
  subdivision, and its error says nothing about where vertices are
  missing.

## NEVER

- Never collapse without the flip guard and the link condition.
- Never use QEM error to decide where to add vertices; it measures the
  cost of removal only.
- Never decimate positions without carrying bone weights and every
  BlendShape's deltas through the same interpolation.
- Never present experimental terms (feature-weighted quadrics,
  envelope validation) as the base algorithm; name the form in use.
- Never decimate a mesh in place; the source asset rule from the
  modifiers file applies unchanged.
