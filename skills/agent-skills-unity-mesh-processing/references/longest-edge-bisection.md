# Longest-edge bisection refinement

## Problem

Adaptive refinement splits marked triangles and must restore a
conforming mesh: a midpoint inserted on a shared edge that the
neighbour does not also split leaves a T-junction and a crack. The
pattern form of midpoint subdivision (see the subdivision file)
restores conformity by splitting whole triangles in 2/3/4 patterns,
which multiplies triangle count per step, and nothing in it bounds how
thin the resulting triangles become — repeated refinement can produce
slivers that poison later field evaluation and Laplacian operators.

## Method

Longest-edge bisection, the refinement rule that makes
conformity and angle quality properties of the rule rather than of
bookkeeping:

1. Mark triangles for refinement (by the caller's criterion: field
   variation, fit residual, curvature).
2. To bisect a triangle, split it across its **longest edge**: insert
   the edge's midpoint and connect it to the opposite vertex, yielding
   2 triangles.
3. If that edge is shared and is **not** the neighbour's longest edge,
   the neighbour must be bisected first. Follow the chain of such
   neighbours — the longest-edge propagation path — bisecting from the
   far end back. Each step moves to a strictly longer edge, so the
   chain terminates, and when the original triangle is finally split,
   both sides share the same midpoint: no T-junction is ever created.
4. Ties between equal longest edges are broken deterministically (for
   example by the sorted pair of endpoint indices), so two triangles
   sharing an edge always agree on whether it is longest for either.

Repeated bisection of a triangle produces only finitely many
similarity classes of descendants, so the minimum angle over the whole
refinement history is bounded below by a value depending only on the
initial mesh — angles do not degenerate as refinement proceeds.

Midpoint attributes are interpolated exactly as in the subdivision
file (all channels, BlendShape deltas included); the bisection rule
changes only which edges split and in what order. The data the rule
needs is edge adjacency: for each edge, the triangle(s) across it —
served by an edge map or a half-edge structure (see the mesh-editing
file).

## Delta-field refinement form

The form driven by a per-vertex deformation delta field, stated
completely because its marking and midpoint rules are where the
feature's behaviour lives:

- **Entry conditions.** A null source, a delta array whose length is
  not the vertex count, a field whose maximum magnitude is negligible,
  or a mesh with no marked triangle returns no mesh; the caller keeps
  the source. The vertex limit is the smaller of a stated absolute cap
  and a stated multiple of the source vertex count; if the marked
  triangles' distinct longest edges would already exceed the limit,
  nothing is refined rather than refining partially. A split that
  cannot create its midpoint within the limit stops the pass.
- **Marking.** An edge shorter than a stated minimum length is never
  marked. With a surface-distance sampler supplied, an edge is marked
  when the falloff variation across it exceeds a stated limit: sample
  the distance at both endpoints and at the curved midpoint (below),
  evaluate the adapted falloff at the three distances, and mark when
  the midpoint value differs from the endpoint average by more than
  the limit — with two early-outs, all three distances at or beyond
  the falloff range, or all three at or below a stated lower bound,
  and a mask gate that skips edges whose endpoint mask factors sum to
  near zero. Without a sampler, an edge is marked when the delta
  difference across it exceeds a threshold (the larger of a stated
  floor and a stated fraction of the field's maximum magnitude), or
  when the approximation error exceeds a stated limit: the distance
  between the curved midpoint of the deformed endpoints and their
  linear midpoint. A triangle is marked when any of its edges is, and
  children are re-marked by the same rule, so refinement recurses
  where the criterion still holds.
- **Propagation bookkeeping.** Triangles live in parallel lists
  (corners, submesh index, alive flag, marked flag, cached longest
  edge key) with an edge map from sorted endpoint pair to the
  triangles using it. The work stack deduplicates queued triangles;
  pushing a neighbour to the top moves it ahead of the triangle that
  waits for it. A split kills the parent, removes it from the edge
  map, and registers both children in the parent's submesh. A guard
  bound on stack iterations stops a pathological propagation instead
  of looping.
- **Curved midpoint.** The inserted position is the midpoint of the
  cubic Bezier edge defined by the endpoints and their normals:
  control points `(2pₐ + p_b − wₐnₐ)/3` and `(2p_b + pₐ − w_b n_b)/3`
  with `wₐ = dot(p_b − pₐ, nₐ)` and `w_b = dot(pₐ − p_b, n_b)`,
  evaluated at the midpoint as `(pₐ + 3cₐ + 3c_b + p_b)/8`. The
  inserted delta is the curved midpoint of the deformed endpoints
  minus the curved midpoint of the base endpoints; when a sampler is
  supplied it is additionally scaled by the ratio of the adapted
  falloff at the midpoint distance to the average falloff at the
  endpoint distances, when that average is non-negligible, so the
  inserted vertex reads the field the falloff states rather than the
  interpolation of its neighbours.
- **Carried channels.** Every channel present on the source is
  carried by endpoint averaging: normals (renormalized, falling back
  to an endpoint when the average vanishes), tangents (xyz averaged
  and renormalized, handedness sign from the sum of the endpoint
  signs), colours, UV channels 0–7 at their actual dimension (2, 3,
  or 4, read per channel), and every BlendShape frame's vertex,
  normal, and tangent deltas. Bone weights merge by summing both
  endpoints' influences at half weight per bone, keeping the four
  largest, and renormalizing; an empty merge falls back to one
  endpoint's first bone at weight 1. Caller fields ride along the
  same way: the delta field, raw move lengths, mask factors, and any
  extra per-vertex vector or scalar fields, each averaged at inserted
  vertices and returned at the new vertex count. Bindposes and
  submesh assignment carry over unchanged; the index format widens to
  32-bit past 65535 vertices.
- **Sampler contract.** The distance sampler, falloff evaluator, mask
  factors, range, and lower bound are supplied by the caller around
  each refinement call and cleared afterwards (try/finally); they are
  not thread-safe, and a refinement that reads a previous call's
  sampler measures against the wrong surface. The adapted falloff
  evaluator is the slope-adaptive form (see the
  slope-adaptive-falloff file), the same curve evaluation used.
- **Inserted-vertex relaxation** runs on the refined mesh before it is
  built, gated and flip-rejected as stated in the softness file.

## Sample code

```csharp
// Bisect the marked triangles, propagating first (iterative form).
void Refine(HashSet<int> marked)
{
    var stack = new Stack<int>(marked);
    while (stack.Count > 0)
    {
        int tri = stack.Pop();
        if (!IsAlive(tri)) continue;              // split earlier this pass
        var e = LongestEdge(tri);                 // deterministic tie-break
        int neighbour = NeighbourAcross(tri, e);
        if (neighbour < 0)
        {
            Bisect(tri, e);                       // boundary edge
        }
        else if (LongestEdge(neighbour) == SharedEdge(neighbour, tri))
        {
            BisectBoth(tri, neighbour, e);        // one midpoint, both sides
        }
        else
        {
            stack.Push(tri);                      // neighbour first
            stack.Push(neighbour);
        }
    }
}

// BisectBoth inserts the shared midpoint once, splits both triangles
// across it, and interpolates every attribute channel at the midpoint
// from the edge's endpoints — the subdivision file's midpoint rule.
```

## Merits

- Conformity is guaranteed by the rule: there is no separate crack
  repair pass and no transition-pattern table to keep consistent.
- One split edge yields 2 triangles, so refinement spends the vertex
  budget closer to the marked criterion than whole-triangle patterns.
- The angle bound protects everything downstream that assumes
  reasonable triangles (cotangent weights, field gradients).

## Demerits

- Propagation refines triangles the caller did not mark; the closure
  is bounded but the count is not exactly the marked count.
- The rule needs edge adjacency maintained across splits, which the
  parallel-list model must supply through an edge map rebuilt or
  updated per pass.
- Bisection halves one edge at a time, so reaching a target density in
  a region takes more passes than 1-to-4 refinement.

## NEVER

- Never break longest-edge ties non-deterministically; two sides of an
  edge must reach the same decision or the propagation can cycle.
- Never split a shared edge on one side only and repair cracks later;
  the propagation order is the conformity mechanism.
- Never mix bisection with whole-triangle pattern splits in one
  refinement pass; the two rules keep different invariants.
- Never leave a caller-supplied sampler or evaluator set after the
  call that supplied it; the next refinement would measure against
  the wrong surface.
- Never refine partially past the vertex limit in silence; hitting
  the limit is a stated outcome the caller can report.
