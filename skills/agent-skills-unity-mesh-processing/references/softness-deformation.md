# Softness Deformation

## Problem

A deformation field computed from distance and normals — push out where a
surface is near, stop where it touches — reads as hard material. Rock and
metal are fine that way; skin is not. Softness reads from four properties
the distance field does not have: pressed-in volume reappears as bulge
around the contact, curvature connects gradually instead of creasing at
the contact boundary, deformation spreads along the surface rather than
only by Euclidean distance, and displacement directions agree with their
neighbours. A fifth, enabling property: vertices inserted by subdivision
must sit in a relaxed arrangement, or the surface carrying the field is
itself creased and none of the four can be read.

## Method

All four properties are applied to the delta field after evaluation and
before subdivision, on the original mesh, so subdivision interpolates an
already-soft field instead of re-reading a hard one. The full
post-processing sequence — inward-delta smoothing, threshold boundary
smoothing, weld by position, softness, alternating λ|μ delta
smoothing, magnitude clamp — is stated in the delta-post-processing
file; this file states the softness step itself.

- **Direction alignment and surface spread.** Three iterations. Each
  vertex averages its neighbours' deltas weighted by inverse edge length
  (spread follows the surface and its tessellation density, not
  Euclidean distance), then keeps its own magnitude blended 0.25 toward
  the average magnitude, with its direction blended 0.5 toward the
  average direction. Magnitude and direction are treated separately:
  averaging the vectors directly shrinks both. Vertices with no delta
  take 0.25 of the neighbour average, so the field's skirt extends along
  the surface.
- **Curvature continuity (corrective smoothing).** Two iterations of
  corrective smoothing on the deltas: Laplacian step at 0.5,
  difference against the blend of original and current, correction from
  own and neighbours' differences subtracted back. Plain Laplacian
  smoothing of deltas shrinks the bulge plateau and the enclosed volume
  with every pass; the correction counteracts the shrinkage while
  keeping the curvature connection. The reference "original" is the
  field after alignment/spread, not the raw field.
- **Volume balance.** Vertex areas (one third of incident triangle
  areas) weight the signed delta along the normal: outward sum is bulge
  volume, inward sum plus suppressed move length (pre-suppression move
  length minus realised |delta|, where the surface stopped the bulge)
  is displaced volume. Bulge deltas are scaled so the two volumes match,
  with the scale clamped to 0.8–1.25. The clamp is the design statement:
  balance corrects the falloff's arbitrary height, it does not replace
  the user's amount. Vertices outside the influenced region (no delta
  and no raw move length) are forced to zero afterwards, so spread
  cannot leak deformation into untouched regions.
- **Inserted-vertex tangential relaxation.** After bisection refinement,
  inserted vertices (never original vertices) whose incident-triangle
  area ratio min/max is below 0.05 move 0.2 of the way toward their
  neighbour centroid, projected onto the tangent plane (normal component
  removed, so the surface shape does not change), five iterations. A
  move that flips any incident triangle (normal dot product ≤ 0) is
  rejected. The area-ratio gate is what keeps the relaxation from
  breaking midpoint exactness where the bisection arrangement is already
  good: linear fields and BlendShape deltas stay exact at midpoints the
  gate does not touch. Attributes are not re-interpolated after
  relaxation; the gate bounds how far that error can reach.
- **Slope-adaptive falloff evaluation.** The distance falloff curve is
  the modelling control, and a near-vertical segment (slope approaching
  π/2) makes neighbouring vertices step by the full amount: cracked
  subdivision that more vertices do not fix, because the slope itself is
  the step. A window average over the whole curve fixes the crack but
  deforms an ordinary S-curve — window averaging is a high-frequency
  treatment misapplied to a modelling shape. The adaptive form blends
  toward the window average (±0.08 of the curve domain) only where the
  local slope is steep: weight 0 at slope ≤ 8, 1 at slope ≥ 20,
  smoothstep between, and the weight field itself is window-averaged so
  the blend boundary does not become a new steep segment. Evaluation
  goes through a cached 1024-entry table shared by CPU evaluation, the
  GPU LUT upload, and subdivision marking; all three must read the same
  adapted curve or subdivision reintroduces the crack the field removed.

## Sample code

```csharp
// Volume balance, after alignment/spread and corrective smoothing.
// areas[i]: one third of incident triangle areas. rawMoveLens may be null.
float displacedVolume = 0f, bulgeVolume = 0f;
for (int i = 0; i < count; i++)
{
    float signed = Vector3.Dot(current[i], normals[i]);
    if (signed > 0f) bulgeVolume += areas[i] * signed;
    else displacedVolume += areas[i] * -signed;
    float suppressed = rawMoveLens != null
        ? Mathf.Max(0f, rawMoveLens[i] - Mathf.Abs(signed)) : 0f;
    if (signed <= 0f) displacedVolume += areas[i] * suppressed;
}
if (bulgeVolume > 1e-12f && displacedVolume > 1e-12f)
{
    float scale = Mathf.Clamp(displacedVolume / bulgeVolume, 0.8f, 1.25f);
    for (int i = 0; i < count; i++)
        if (Vector3.Dot(current[i], normals[i]) > 0f)
            current[i] *= scale;
}
```

```csharp
// Slope-adaptive falloff table entry (see the slope-adaptive-falloff file).
// raw[]: curve sampled at 1024 points; halfWindow = 0.08 * 1023.
float slope = Mathf.Abs(raw[slopeTo] - raw[slopeFrom])
              / ((slopeTo - slopeFrom) / (float)(LutSize - 1));
float weight = Mathf.Clamp01((slope - 8f) / (20f - 8f));
weights[i] = weight * weight * (3f - 2f * weight);
// weights are then window-averaged, and each entry blends
// raw[i] toward the window average of raw by the averaged weight.
```

## Merits

- Each property is a local operation on the delta field with stated
  constants; no solver, no iteration to convergence, deterministic.
- Volume balance ties bulge height to measured displaced volume instead
  of falloff shape alone, which is the difference between inflation and
  flesh.
- The adaptive falloff preserves the user's S-curve exactly where its
  slope is ordinary and intervenes only where the curve cannot be
  represented by the mesh.
- Relaxation is gated and flip-rejected, so it cannot make topology
  worse than the bisection arrangement it started from.

## Demerits

- The constants (spread blends 0.25/0.5, three and two iterations,
  balance clamp 0.8–1.25, area-ratio gate 0.05, slope band 8–20, window
  ±0.08) are stated parameters, not derived values; a product that
  needs different softness restates them as its own settings.
- Volume balance is a global scale on bulge: two separate contacts of
  different depths share one scale, so a shallow contact can be
  over- or under-inflated by a deep one elsewhere.
- Spread is neighbour diffusion, not geodesic: it crosses sharp surface
  features if the topology does, and its reach in metres varies with
  tessellation density despite inverse-edge weighting.
- Relaxed inserted vertices keep midpoint-interpolated attributes;
  UV and BlendShape values are slightly off their relaxed positions.
- The falloff table cache is keyed by curve reference; in-place curve
  edits after first evaluation are not seen.

## NEVER

- Never apply softness after subdivision, or let subdivision marking
  read the unadapted falloff curve: the inserted vertices re-read the
  hard field and the crack returns.
- Never average delta vectors directly for spread; magnitude and
  direction are blended separately or the plateau shrinks.
- Never use plain Laplacian smoothing where volume must survive; that
  is what the correction exists for.
- Never relax original vertices, move inserted vertices along the
  normal, or accept a move that flips a triangle.
- Never window-average the whole falloff curve; adapt by local slope,
  and smooth the weight field so the blend boundary is not a new step.
- Never let spread leak outside the influenced region; force untouched
  vertices back to zero.
