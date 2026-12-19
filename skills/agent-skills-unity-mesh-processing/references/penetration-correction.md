# Penetration correction (signed distance, detection, projected solve)

## Problem

A garment fitted to a body still intersects it: at rest, under a shape
key, or after another deformation moved one surface into the other.
Correcting it needs three answers the plain closest-point query does
not give — whether a point is inside the body and how deep, where the
intersection actually is (not only at vertices), and a displacement
that removes the intersection without roughening or inflating the
garment. A normal-direction height test answers the first only near
the surface; deep inside, it gives up.

## Method

- **Signed distance by generalized winding number.** Unsigned distance
  is the exact closest-triangle distance from the BVH (see the BVH
  file). The sign comes from the generalized winding number: the sum
  of signed solid angles of the body's triangles as seen from the
  query point, divided by 4π; inside when the magnitude exceeds 0.5.
  This holds for open meshes and for meshes whose winding is globally
  reversed, and it decides deep inside where a normal-direction height
  test has already given up. The naive sum is O(triangles) per query;
  a Barnes–Hut cluster tree over the triangles approximates far
  clusters by a dipole term, which brings the query back to
  logarithmic. The cluster tree is built once per body state and
  cached with the BVH (see the caching file).
- **Detection at vertices and face samples.** Vertex-only detection
  misses a face crossing the body with all three vertices outside —
  exactly the coarse-garment case. Sample each triangle's centroid and
  edge midpoints as well, and treat a penetrating sample as
  penetrating its triangle. Vertices collapsed by a shrink/hide shape
  key (all incident triangles degenerate) are excluded: they were
  folded away on purpose and are not penetration. Only penetrating
  samples are seeds; vertices inside the clearance margin band but not
  penetrating do not move.
- **Alternating smooth-and-reproject solve.** Push-out alone leaves a
  rough displacement field; smoothing alone lets the penetration
  return. Alternate: corrective smoothing of the displacement field
  (see the smoothing file), then re-projection of every seed onto the
  clearance shell (signed distance = margin). The solve range is
  limited by distance along the garment surface from the seeds, with
  falloff, so distant parts do not move. Seam duplicates are welded
  so they move together. Iterate to a stated convergence tolerance —
  maximum remaining penetration and maximum displacement change — not
  a fixed pass count.
- **Diagnostics before applying.** Report the area-weighted
  penetrating ratio, maximum and p95 depth, depth over local
  thickness, and the largest connected penetrating patch as an area
  ratio. Thresholds are normalized by avatar scale and garment area;
  absolute thresholds change their verdict with avatar size. A severe
  verdict stops the application by default, with an explicit
  force-apply override; the diagnostic is shown whether or not the
  correction runs.
- **Writing back to the base mesh.** Solve in the current pose on
  baked vertices, inverse-skin both the original and the corrected
  world positions through the per-vertex blended skin matrices, and
  add the difference to the base vertices of a cloned mesh. Shape-key
  displacement present at capture is then not baked into the base.
  After moving base vertices, recalculate normals and tangents; the
  authored normals describe the uncorrected surface.

## Sample code

```csharp
// Signed distance: BVH magnitude, winding-number sign.
float SignedDistance(Vector3 p)
{
    float d = bodyBvh.ClosestPoint(p, out _, out _).distance;
    float w = windingTree.WindingNumber(p); // dipole far-field approximation
    return Mathf.Abs(w) > 0.5f ? -d : d;
}

// Alternating solve over the displacement field.
for (int iter = 0; iter < maxIterations; iter++)
{
    displacement = CorrectiveSmooth(displacement, adjacency, range, falloff);
    displacement = WeldByPosition(displacement, basePositions);
    float maxPenetration = 0f;
    foreach (int seed in seeds)
    {
        float sd = SignedDistance(baked[seed] + displacement[seed]);
        if (sd < margin)
        {
            displacement[seed] += NormalAt(seed) * (margin - sd);
            maxPenetration = Mathf.Max(maxPenetration, margin - sd);
        }
    }
    if (maxPenetration < tolerance) break;
}
```

## Merits

- The sign is robust where production body meshes are not: open
  shells, reversed winding, deep penetration.
- Face samples catch the crossing a vertex test cannot see, and the
  seed rule keeps the margin band — most of a well-fitted garment —
  exactly still.
- The alternating form holds the clearance while smoothing, so the
  result is both non-penetrating and smooth, which neither step
  achieves alone.
- Diagnostics separate a few piercing points from a whole region sunk
  into the body, which call for different responses.

## Demerits

- The winding tree is a second spatial structure beside the BVH, with
  its own build cost and approximation error in the far field; the
  dipole approximation must be stated with its opening criterion.
- Face sampling multiplies detection queries; skipping samples whose
  triangle is provably clear (all vertices beyond margin plus the
  triangle's circumradius) is needed to keep the cost down.
- Local thickness is an estimate; depth-over-thickness inherits its
  error.

## NEVER

- Never detect penetration at vertices only.
- Never move margin-band vertices that are not penetrating; the
  correction's range starts at the seeds.
- Never smooth after the final push-out without re-projecting; the
  penetration returns silently.
- Never judge severity by absolute thresholds unnormalized by scale
  and area.
- Never keep authored normals and tangents after moving base
  vertices; recalculate them.
- Never bake the capture pose's shape-key state into the base mesh;
  the inverse-skinned difference is the write-back form.
