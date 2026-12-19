# Mesh helper primitives

## Problem

Every feature in this skill needs the same small operations before its
own work starts: the posed world-space surface of a skinned renderer, a
spatial index over points, the topological neighbourhood of each
vertex, agreement between seam-duplicate vertices, and the distance
from a point to an axis-aligned box. Re-derived per feature, they
drift — two weld epsilons, two neighbour definitions, a bake that
forgets the renderer transform — and the drift shows up as features
disagreeing about the same mesh. The primitives are stated once, with
their exact forms, and shared.

## Method

- **World bake.** For a `SkinnedMeshRenderer`, bake the posed mesh
  (`BakeMesh` into a temporary mesh, destroyed immediately after
  reading), then transform vertices by the renderer's
  `localToWorldMatrix` as points and normals as directions,
  renormalized. The result is the world-space posed surface every
  distance, fitting, and transfer query is asked against; the source
  mesh asset is never modified.
- **Spatial hash.** Bucket point indices by integer cell key
  `floor(point / cellSize)` per axis, with an optional include
  predicate evaluated per point at build time. A radius query scans
  the cells the radius touches, with cell size equal to the search
  radius, so the scan is the 3×3×3 neighbourhood of the query cell.
  This answers nearest-*vertex* questions (seeding, correspondence
  hints); surface questions belong to the BVH (see the bvh-search
  file).
- **Neighbour dictionary.** From the triangle index list, the set of
  vertices sharing an edge with each vertex: for each triangle, add
  each corner to the other two corners' sets, then materialize each
  set as a list. Every vertex gets an entry, isolated vertices an
  empty list, so consumers never test for a missing key. This is the
  neighbourhood smoothing, spread, and relaxation iterate over; it is
  topological, so seam duplicates are not neighbours of each other —
  that gap is what the weld closes.
- **Weld by position.** Group vertices by quantized position,
  `round(position / epsilon)` per axis as an integer key (a stated
  epsilon; 1e-4 m is the working value), average each group's values,
  and write the average back to every member. Applied to a per-vertex
  field after smoothing, it makes seam duplicates agree. The
  quantization is a grid, not a clustering: two vertices closer than
  epsilon can still fall in adjacent cells and not weld, which is
  acceptable when epsilon is far below the mesh's feature size and
  must be stated when it is not.
- **Bounds distance.** The distance from a point to an axis-aligned
  `Bounds`: clamp the point into the box per axis and measure to the
  clamped point; zero inside. This is the pruning test of BVH
  traversal (see the bvh-search file) and any other
  distance-to-region gate.

The primitives are dependency-free and allocation-plain: dictionaries
and lists built per source state and reused behind the caller's cache
key (see the caching file), never rebuilt per query.

## Sample code

```csharp
// Neighbour dictionary: every vertex present, isolated ones empty.
static Dictionary<int, List<int>> BuildNeighborDictionary(
    int[] triangles, int vertexCount)
{
    var sets = new HashSet<int>[vertexCount];
    for (int i = 0; i < vertexCount; i++) sets[i] = new HashSet<int>();
    for (int i = 0; i + 2 < triangles.Length; i += 3)
    {
        int v0 = triangles[i], v1 = triangles[i + 1], v2 = triangles[i + 2];
        sets[v0].Add(v1); sets[v0].Add(v2);
        sets[v1].Add(v0); sets[v1].Add(v2);
        sets[v2].Add(v0); sets[v2].Add(v1);
    }
    var result = new Dictionary<int, List<int>>(vertexCount);
    for (int i = 0; i < vertexCount; i++)
        result[i] = new List<int>(sets[i]);
    return result;
}

// Weld by position: quantized grouping, group average written back.
static Vector3[] WeldByPosition(Vector3[] values, Vector3[] positions,
    float epsilon = 1e-4f)
{
    var groups = new Dictionary<Vector3Int, List<int>>();
    for (int i = 0; i < values.Length; i++)
    {
        var key = new Vector3Int(
            Mathf.RoundToInt(positions[i].x / epsilon),
            Mathf.RoundToInt(positions[i].y / epsilon),
            Mathf.RoundToInt(positions[i].z / epsilon));
        if (!groups.TryGetValue(key, out var list))
            groups[key] = list = new List<int>();
        list.Add(i);
    }
    var result = (Vector3[])values.Clone();
    foreach (var list in groups.Values)
    {
        if (list.Count <= 1) continue;
        var sum = Vector3.zero;
        foreach (var index in list) sum += values[index];
        var average = sum / list.Count;
        foreach (var index in list) result[index] = average;
    }
    return result;
}
```

## Merits

- One stated form per primitive: features that share a neighbour
  dictionary, a weld epsilon, and a bake agree about the mesh by
  construction.
- Each primitive is a single pass over its input with no solver and
  no dependency beyond the mesh arrays themselves.
- The neighbour dictionary's total form (every vertex present) removes
  a missing-key test from every consumer loop.

## Demerits

- The weld's grid quantization can split a duplicate pair across a
  cell boundary; exact duplicate agreement needs clustering, at higher
  cost.
- The spatial hash is a vertex index, not a surface index; using it
  for surface distance returns vertex answers to surface questions.
- The world bake is a snapshot: any pose or transform change
  invalidates it, and reuse is only sound behind a key that covers
  both (see the caching file).

## NEVER

- Never re-derive a primitive inside a feature with a different
  epsilon, neighbourhood definition, or transform handling; state a
  change here, once, for every consumer.
- Never answer a surface question with the spatial hash, or a vertex
  question with the BVH.
- Never bake without the renderer transform, or reuse a bake across a
  pose change behind an incomplete cache key.
- Never leave the temporary baked mesh alive; destroy it in the same
  operation that reads it.
