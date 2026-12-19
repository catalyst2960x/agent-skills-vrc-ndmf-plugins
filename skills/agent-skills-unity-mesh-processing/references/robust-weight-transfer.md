# Robust weight transfer (weight inpainting)

The file name resembles GPL software; take care not to copy
its implementation.

## Problem

A garment (or any target mesh) needs skin weights from a body (source
mesh). Closest-point transfer alone bleeds: where two body parts are
close — between the legs, the armpits, the chest — a garment vertex
takes weights from whichever part happens to be nearest, and where the
garment sits far from the body or faces away from it, the nearest point
is meaningless. The result needs weight painting by hand exactly in
the areas that are hardest to paint.

## Method

Weight inpainting:

1. **Match.** For each target vertex, find the closest point on the
   source surface and barycentrically interpolate the source weights
   and the source normal at that point.
2. **Accept or reject.** A vertex is matched only when both hold: the
   distance is within a threshold (a starting value is 0.05 m) and
   the angle between the target vertex normal and the interpolated
   source normal is within a threshold (default 30°). An option accepts
   the flipped case (180° minus the angle within the threshold) for
   meshes whose normals point inward. The angle test is what rejects
   the far side of a thin gap; distance alone cannot.
3. **Inpaint the rest.** Build the target mesh's own Laplacian L and
   mass matrix M, form the biharmonic operator Q = −L + L·M⁻¹·L, and
   minimize the biharmonic energy of the weight field over the target
   mesh with the matched vertices' weights held fixed. Reduced to the
   free vertices the system is symmetric positive definite: one matrix,
   one right-hand side per bone, solved by conjugate gradient in a
   dependency-free implementation. Diffusion happens on the target's
   own surface, so weights cannot cross a gap that exists in the
   target mesh — this is the robustness the method is named for.
4. **Smooth locally (optional).** Laplacian smoothing of the weights
   restricted to the neighbourhood of unmatched vertices; matched
   vertices are restored after each iteration.
5. **Limit and normalize.** Zero weights below an epsilon. To enforce
   a per-vertex bone limit (four for Unity), choose the smallest
   weights beyond the limit as the drop set, dilate that drop mask
   over the mesh adjacency (repeated neighbour averaging, keeping the
   maximum) so the removal fades instead of ending in a seam, apply,
   re-zero, and renormalize each vertex to sum 1.

The same inpainting form applied to a **displacement field** (shape
deltas, correction fields) behaves differently from weights: weights
are bounded and normalized, displacements are not, and the biharmonic
solve has no distance falloff — a large displacement at the matched
region diffuses across the whole garment, inflating area and volume,
roughening the field, and making the solve cost grow steeply with
garment vertex count. For displacement fields, confine the inpainting
to a range measured by distance along the surface from the matched
vertices, attenuate by that distance, and set the field to zero
outside the range. Confining also cuts the unknown count, which is
where the speed comes from. The weight form does not need the range;
the displacement form is wrong without it.

A disconnected component with no matched vertex has no fixed value and
the solve is unconstrained there. Handle it per component: report it,
or fall back for that component (nearest-component weights or a stated
default bone). A build modifier reports and falls back instead
(see the modifiers file).

## Sample code

```csharp
// Pipeline shape. Steps 1-2 fill `matched` and the matched rows of W.
for (int i = 0; i < targetCount; i++)
{
    var hit = sourceBvh.ClosestPoint(targetPos[i], out var bary, out int tri);
    W[i] = Barycentric(sourceWeights, tri, bary);
    var srcNormal = Barycentric(sourceNormals, tri, bary);
    float angle = Vector3.Angle(targetNormals[i], srcNormal);
    matched[i] = hit.distance <= maxDistance
        && (angle <= maxAngle || (allowFlipped && 180f - angle <= maxAngle));
}

// Step 3: minimize w^T Q w per bone with matched rows fixed.
// Q is assembled once; each bone is one CG solve on the free rows.
var free = FreeIndices(matched);
foreach (var bone in bones)
{
    var rhs = BuildRhs(Q, free, matched, W, bone);
    W.SetColumn(bone, ConjugateGradient(Q, free, rhs, initialGuess: W, bone));
}

// Steps 4-5: local smoothing, dilated limit mask, renormalize.
W = SmoothNearUnmatched(W, matched, adjacency, iterations, alpha);
var drop = DilateDropMask(W, adjacency, limit: 4, dilationRepeat);
W.ApplyMask(drop);
W.ZeroBelow(epsilon);
W.NormalizeRows();
```

## Merits

- Matched regions keep the source's exact weights; only genuinely
  ambiguous regions are synthesized, and they are synthesized from the
  garment's own connectivity, which is the structure the weights must
  follow when the garment deforms.
- The two thresholds are meaningful knobs with units (metres, degrees)
  and the matched/unmatched split can be visualized for the user.
- Every step after matching is linear algebra on the target mesh; no
  per-bone special cases.

## Demerits

- The Laplacian is the weak point: a cotangent Laplacian degrades on
  degenerate and needle triangles, so degenerate input needs cleanup
  or a uniform-Laplacian fallback with stated quality loss. The
  principled fix is the intrinsic Delaunay operator (see the bounded
  biharmonic weights file): implementable in managed code, but its own
  piece of work. A related escape, used by voxel skinning tools when
  the surface itself is unusable (open, layered, self-intersecting),
  is to diffuse through a proxy domain — a voxelization or point
  cloud of the target — and sample the result back; it trades surface
  fidelity for a domain in which diffusion is always defined.
- Cost: assembling Q is linear in the target, but the solve is one CG
  run per bone over the free vertices; dense garments with many bones
  are the expensive case; budget for them.
- Inpainted weights are smooth by construction, which is wrong where
  the true weight field has a real crease inside an unmatched region;
  the method trades that case for gap safety.

## NEVER

- Never accept matches on distance alone where body parts touch or
  nearly touch.
- Never inpaint a displacement field over the whole garment without
  a surface-distance range and falloff; unbounded diffusion inflates
  and roughens the result.
- Never run the inpainting solve over a component with no fixed vertex
  without a per-component fallback.
- Never skip renormalization after the limit mask; masked weights no
  longer sum to 1.
- Never ship the transfer with library dependencies a VPM package
  cannot carry (native sparse solvers and similar); the solve is
  implemented in managed code.
