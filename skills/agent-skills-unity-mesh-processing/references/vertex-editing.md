# Vertex editing

## Problem

Direct manipulation of vertices in an editor tool: brushing a region
into shape, selecting a connected area, deleting or duplicating parts,
splitting a triangle under the cursor. Each operation must be
predictable (the falloff the user sees is the falloff applied), local
(a stroke does not rewrite the whole mesh), and seam-safe (vertices
that share a position but not an index are one logical vertex unless a
split is intended).

## Method

Operations run on the intermediate model (see the mesh-editing file);
positions are the primary data and everything else follows stated
rules.

- **Brush.** A stroke visits vertices within a radius of the brush
  centre and displaces each by a falloff of its distance:
  `Lerp(power, 0, min(1, (distance / width) ^ strength))` is one
  form; the exact curve is the tool's, but it is a function of
  distance only, shown to the user, and applied identically in preview
  and commit. A mirror option applies the same displacement with the
  sign of the mirrored axis flipped. Without a spatial accelerator the
  visit is O(vertices) per stroke; a spatial hash over positions is
  the standard fix when that hurts.
- **Selection.** An explicit vertex set, expanded by graph walks:
  breadth-first over the neighbour dictionary for connected ("land")
  selection, with coincident vertices (within an epsilon) treated as
  one node so a selection does not stop at a UV seam. Flood selection
  is a background task on dense meshes; it reads a snapshot, never the
  live model.
- **Delete.** Remove the triangles touching the selection, then
  optionally the vertices left without triangles. Index remapping is
  one pass that builds the full old→new map and rewrites every
  channel — positions, attributes, bone weights, and every BlendShape
  delta — through the same map.
- **Duplicate.** Copy the selected vertices and the triangles among
  them as a new part; attributes copy verbatim.
- **Local split.** Splitting around a picked point: the point's
  barycentric position in its triangle decides the pattern (near a
  vertex: nothing; near an edge: every triangle sharing the edge
  splits; interior: three triangles around a new vertex), and
  attributes are interpolated barycentrically, BlendShape deltas
  included.
- **Undo.** Position snapshots per stroke, capped at a stated
  count; topology edits sit outside position undo unless the tool
  journals them separately — state which, in the tool, not by
  implication.

## Sample code

```csharp
// Brush: one displacement rule for preview and commit.
void ApplyBrush(Vector3 centre, Vector3 direction, bool mirror)
{
    for (int i = 0; i < _positions.Count; i++)
    {
        float distance = Vector3.Distance(_positions[i], centre);
        if (distance >= _brushWidth) continue;
        float falloff = Mathf.Lerp(_brushPower, 0f,
            Mathf.Min(1f, Mathf.Pow(distance / _brushWidth, _brushStrength)));
        _positions[i] += direction * falloff;
        if (mirror) _positions[i] = Mirror(_positions[i], direction, falloff);
    }
}

// Connected selection: BFS over neighbours, seam vertices merged.
HashSet<int> ExpandSelection(IEnumerable<int> seeds)
{
    var selected = new HashSet<int>(seeds);
    var queue = new Queue<int>(seeds);
    while (queue.Count > 0)
    {
        foreach (var next in _neighbours[queue.Dequeue()])
            if (selected.Add(WeldGroup(next)))
                queue.Enqueue(next);
    }
    return selected;
}
```

## Merits

- Falloff and selection are explicit functions the user can predict
  and the tests can assert.
- Seam handling is decided once (weld groups) instead of per
  operation.
- Position-snapshot undo is simple and bounded.

## Demerits

- Brute-force brush visits do not scale to dense meshes without an
  accelerator structure.
- Coincident-vertex grouping is an epsilon decision; too large merges
  distinct detail, too small leaks seams.
- Topology edits (delete, split) invalidate positions-only undo and
  every cached structure keyed by vertex index.

## NEVER

- Never move one vertex of a weld group without the group, unless the
  operation is explicitly a split.
- Never remap indices channel by channel; one map, one pass, every
  channel including BlendShape deltas.
- Never let a brush write normals; normals are recomputed or
  transformed as a separate step with its own contract.
- Never run a flood selection against the live model while the user
  can edit it; snapshot first.
- Never present a topology edit as undoable when only positions are
  snapshotted.
