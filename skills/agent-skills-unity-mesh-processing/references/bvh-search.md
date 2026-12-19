# BVH search over triangles

## Problem

Field evaluation, fitting, and transfer all ask the same geometric
questions per vertex — distance to a surface, the closest point on it,
whether a ray hits it and where, whether a point is inside it — against
a mesh of 10⁴–10⁶ triangles, for 10⁴–10⁶ query points. A linear scan
per query is O(vertices × triangles) and is the difference between a
second and an hour.

## Method

A bounding volume hierarchy over the triangles of the static mesh:

- **Build.** Recursively split by triangle centroids: compute the
  bounds of the centroids in the node, split at the median along the
  longest axis, reorder the triangle array so each node's triangles
  form one range. Stop at a leaf size of about 8. Store per node the
  full vertex bounds (not the centroid bounds), the child indices, and
  the range start and count (count 0 marks an interior node).
- **Build rule.** The median split above is the baseline. The stronger
  rule is binned SAH: quantize the centroids into about 32
  bins per axis and choose the split that minimizes the surface-area
  cost — each child's bounds area relative to the parent's, weighted
  by its primitive count. Build cost stays comparable while traversal
  visits measurably fewer nodes, which is what matters when one BVH
  serves a whole build's queries. SAH optimizes for ray distributions;
  for closest-point queries the gain is smaller, but the tighter
  bounds still prune earlier. Order children closest-first during
  traversal so `best` tightens early.
- **Traversal.** An explicit stack, root first. Each query prunes nodes
  by its own test and processes leaf triangles directly:
  - Surface distance / closest point: prune when the distance from the
    point to the node bounds is not below the current best; the cap
    starts at the caller's search limit and `best` tightens as leaves
    are visited.
  - Raycast: prune by a ray–bounds slab test against
    `min(best, maxDistance)`; leaf triangles use the
    edge-cross-product ray–triangle test (determinant near zero is a
    miss; barycentric coordinates accepted with a small negative
    tolerance so edge-grazing hits count), a hit counts only when `minDistance < hit <= maxDistance`.
  - Inside test: cast one ray (any fixed direction) and count
    crossings; odd is inside. The same min-distance rule keeps the
    surface the point sits on from counting itself. Ray parity fails
    on open meshes and at grazing crossings; where the sign must hold
    on body meshes, take it from the generalized winding
    number instead (see the penetration-correction file) and keep the
    BVH for the unsigned distance.
- **Point–triangle distance** is the standard region form: dot-product
  tests classify the closest feature (vertex, edge, or face) and the
  face case yields barycentric coordinates — so the same routine
  returns the distance, the closest point, and the barycentric
  coordinates that weight transfer and fitting consume.
- **Hinted queries.** Iterative consumers query nearby points
  repeatedly. Seeding the traversal with the previous answer's
  triangle as the initial best prunes almost everything while keeping
  the answer exact (see the caching file).
- **Nearest vertex** (not surface) is a different, cheaper query: a
  spatial hash with cell size equal to the search radius, scanning the
  cells the radius touches. Use it when the consumer needs a nearby
  vertex (seeding, correspondence hints), not a surface answer.
- **Sampling stride.** Stepping over leaf triangles by a fixed stride
  cuts ray cost at the price of exactness. It is a stated setting with
  an exact default, never a silent constant.
- **Combined renderer surface.** The queried surface is often several
  skinned renderers at once: bake each to world space (see the
  mesh-primitives file), concatenate vertices and triangles with
  index offsets, skipping null renderers and renderers without a
  mesh, and build one BVH over the combined list. A cache key for the
  combined surface covers each renderer's identity, its mesh's
  identity, and all sixteen elements of its local-to-world matrix, so
  a pose or transform change misses the cache instead of reusing a
  stale surface.
- **Long-edge interpolation before the build.** A coarse source mesh
  pulls distance boundaries by its density: a long flat triangle
  reports the flat surface where the posed surface curves. Before
  building, split triangles whose longest edge exceeds a stated
  length (0.01 m as the working value) across that edge, up to a
  stated number of iterations and a stated triangle cap, with the
  inserted midpoint taken from the cubic Bezier edge defined by the
  endpoints and their normals — control points
  `(2pₐ + p_b − wₐnₐ)/3` and `(2p_b + pₐ − w_b n_b)/3` with
  `wₐ = dot(p_b − pₐ, nₐ)`, `w_b = dot(pₐ − p_b, n_b)`, midpoint
  `(pₐ + 3cₐ + 3c_b + p_b)/8`, normal the renormalized endpoint
  average. Midpoints are cached by sorted endpoint pair so both sides
  of an edge insert the same vertex. The interpolation is for query
  geometry only; it does not change the source mesh or any attribute
  channel.
- **Empty surface.** With no triangles, surface distance returns the
  caller's cap, raycast returns no hit, and the inside test returns
  false; consumers state what an empty source means for them rather
  than reading a distance of zero.
- **GPU form.** Export flat arrays (node min, node max, packed node
  data of left/right/start/count, the reordered triangle index list)
  and traverse iteratively with a fixed-size stack array. The kernel
  mirrors the CPU traversal exactly — same order, same pruning — when
  CPU/GPU agreement is required.

## Sample code

```csharp
// Surface distance with bounds pruning; `best` starts at the cap.
float SurfaceDistance(Vector3 point, float cap)
{
    float best = cap;
    var stack = new Stack<int>();
    stack.Push(0);
    while (stack.Count > 0)
    {
        int node = stack.Pop();
        if (DistanceToBounds(point, _nodeBounds[node]) >= best) continue;
        if (_nodeCount[node] > 0)
        {
            for (int i = _nodeStart[node]; i < _nodeStart[node] + _nodeCount[node]; i++)
            {
                GetTriangle(_order[i], out var a, out var b, out var c);
                float d = DistancePointTriangle(point, a, b, c);
                if (d < best) best = d;
            }
        }
        else
        {
            stack.Push(_nodeLeft[node]);
            stack.Push(_nodeRight[node]);
        }
    }
    return best;
}

static bool Slab(float origin, float invDir, float min, float max,
                 ref float tmin, ref float tmax)
{
    float t1 = (min - origin) * invDir;
    float t2 = (max - origin) * invDir;
    if (t1 > t2) (t1, t2) = (t2, t1);
    if (t1 > tmin) tmin = t1;
    if (t2 < tmax) tmax = t2;
    return tmin <= tmax;
}
```

## Merits

- Expected logarithmic query time; one structure serves distance,
  closest point, raycast, and inside tests.
- The flat export is the same structure on CPU and GPU, so one build
  feeds both paths.
- Pruning by current best makes the common case (a tight cap) much
  cheaper than the worst case.

## Demerits

- Build is O(T log T) with real memory (bounds and ranges per node);
  for a one-off handful of queries a linear scan is cheaper.
- Overlapping node bounds degrade pruning toward a scan; long thin
  triangles are the usual cause.
- Floating-point ties break by visit order, so two traversals that
  differ in order can return different closest triangles at equal
  distance — parity between paths is a property of identical order,
  not of the algorithm.

## NEVER

- Never prune a closest-point search with a fixed cap below the true
  answer; the pruning bound is the current best, tightened as you go,
  and the initial cap is the caller's stated search limit.
- Never let a sampling stride differ between two paths whose results
  are required to agree.
- Never count a ray hit at or below the minimum hit distance; a point
  on the surface would hit itself.
- Never rebuild the BVH per query batch when the source mesh is
  static; build once per source state and reuse.
- Never answer a surface question with the spatial hash, or a vertex
  question with the BVH, when the other is the query actually asked.
- Never reuse a combined surface behind a key that omits a renderer's
  transform; a moved renderer would answer queries for its old pose.
- Never let long-edge interpolation write back into the source mesh;
  it exists only inside the query structure.
