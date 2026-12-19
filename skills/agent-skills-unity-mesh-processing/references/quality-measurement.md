# Quality measurement and screenshot verification

## Problem

A mesh operator's quality is several properties at once — it must not
penetrate, must stay smooth, must keep the garment's shape, and must
run in acceptable time — and improving one routinely degrades
another. Judging by one number, or by a screenshot that does not show
the result, ships the degradation. The feature is measuring each
property with the operator applied for real, and verifying that a
screenshot actually contains the change it claims to show.

## Method

Measure, per case and per key, with identical code for every
candidate being compared:

- **Penetration:** summed depth, maximum depth, and penetrating
  vertex count against the signed distance field. On an open garment
  (open front, open hem) the sign does not separate inside from
  outside across the opening, so penetration numbers there do not
  rank candidates; use a closed garment for ranking and state the
  limit.
- **Smoothness:** adjacent-vertex displacement difference (mean, p95,
  maximum) and face-angle change. Means hide concentration; a field
  smooth on average with a few violent vertices is rough where it
  matters, so report the maximum beside the mean.
- **Shape retention:** surface-area change, enclosed-volume change,
  and the gap distribution to the body (percentiles, share below
  stated distances). Area and volume expose inflation that
  penetration numbers reward.
- **Computation time:** median of repeated runs, caches off and on
  stated separately, with garment and body vertex counts. A method
  whose cost grows steeply with vertex count is a different product
  on a dense garment than on a coarse one.

Extreme keys (full shrink, full inflation) are relative-evaluation
conditions: they rank candidates and expose mechanisms, and their
absolute numbers are not the shipping quality. Small-magnitude keys
are measured separately before claiming everyday quality.

**Screenshot verification.** A before/after pair is evidence only if
the after image contains the change:

- In EditMode, rendering immediately after assigning a new
  `sharedMesh` draws the previous skinning result; the image shows
  the old shape. Set `forceMatrixRecalculationPerRender` on the
  renderer before capturing, or capture after a skinning update.
- Compare the pair numerically: maximum channel difference and the
  share of pixels differing beyond a stated threshold. A pair with
  near-zero difference is a capture failure, not a small effect.
- Estimate the change in pixels before capturing: a correction of a
  few millimetres in a full-body frame is a few pixels at most, and
  mostly along the camera axis it is invisible. Frame the affected
  region closely enough that the measured displacement spans tens of
  pixels, and state the condition (weights, force-apply) the capture
  used.

## Sample code

```csharp
// Capture that contains the change, and proof that it does.
renderer.sharedMesh = correctedMesh;
renderer.forceMatrixRecalculationPerRender = true;
camera.Render();
// then, on the saved pair:
float changedShare = SharePixelsDiffering(before, after, threshold: 8);
int maxDifference = MaxChannelDifference(before, after);
// changedShare ~ 0 means the capture failed, whatever the mesh did.
```

## Merits

- Each property has a number with units, measured the same way for
  every candidate, so trade-offs are visible instead of argued.
- The pixel-difference check separates "the operator did nothing"
  from "the capture showed nothing", which look identical in the
  image and have opposite fixes.

## Demerits

- Measurement code is real work per feature, and its own bugs rank
  candidates wrongly; identical measurement code for all candidates
  is what keeps the ranking honest.
- Signed-distance penetration inherits the sign's limits on open
  garments; no measurement form fixes a case the geometry does not
  decide.

## NEVER

- Never rank candidates by penetration alone; inflation wins that
  ranking while losing the garment.
- Never rank by penetration numbers from an open garment.
- Never present a before/after screenshot pair without its numeric
  pixel difference.
- Never capture in EditMode after a `sharedMesh` assignment without
  forcing skinning recalculation.
- Never claim everyday quality from extreme-key measurements alone.
