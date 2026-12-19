# Delta-field post-processing

## Problem

A per-vertex deformation delta field comes out of evaluation with
several distinct defects at once: the inward component steps where
contact begins, the region boundary is noisy, seam duplicates disagree,
the field reads as hard material, residual high-frequency noise
remains, and individual deltas can exceed a per-vertex limit. Each
defect has its own operation (see the smoothing and softness files),
but the operations interact: smoothing after the magnitude clamp can
re-exceed the limit, softness spread after the weld re-splits seams,
and boundary smoothing after softness shrinks the bulge it built. The
feature is the combination — one stated sequence, in an order where
each step's output is what the next step assumes.

## Method

Inputs: the delta field, an optional separate inward-delta field,
per-vertex clamp limits, the optional pre-suppression move length per
vertex (`rawMoveLens`, null when the evaluation did not record it),
and the settings `inwardSmoothing`, `smoothingThreshold`,
`smoothingStrength`, `deltaSmoothing`, and whether the magnitude
clamp applies. The sequence:

1. **Inward-delta smoothing.** When `inwardSmoothing > 0` and an
   inward field is present, smooth the inward field alone with
   alternating λ|μ delta smoothing (step 5's form), and add only the
   change back: `delta += smoothedInward − inward`. The outward part
   of the field is untouched; what is smoothed is the contact step,
   not the whole deformation.
2. **Threshold boundary smoothing.** Three passes of the threshold
   form (see the smoothing file): a vertex blends toward its
   neighbours' average only in proportion to how close its magnitude
   already is to theirs, so designed steps survive and boundary noise
   does not. Results below a small epsilon magnitude are zeroed.
3. **Weld by position.** Average the deltas of vertices whose
   positions agree within the weld epsilon and write the average back
   to every member (see the mesh-primitives file), so seam duplicates
   carry one value before softness spreads the field along the
   surface.
4. **Softness.** Direction alignment and surface spread, corrective
   smoothing, and volume balance, in that order (see the softness
   file). `rawMoveLens` feeds the displaced-volume estimate and the
   influenced-region gate: vertices with neither delta nor raw move
   length are forced back to zero, so spread cannot leak into
   untouched regions.
5. **Alternating λ|μ delta smoothing.** When `deltaSmoothing > 0`,
   three λ|μ pairs over the neighbour dictionary, then weld by
   position again. Each pass moves a value toward its neighbours'
   unweighted average by factor `k`: `next = value + k × (average −
   value)`. The pair is `λ = 0.5 × strength` and
   `μ = 1 / (0.1 − 1/λ)`, which makes μ negative with `|μ| > λ`, so
   the pair attenuates high frequencies without the shrinkage of the
   uniform form (see the smoothing file). The same form, with the
   same pair derivation, is what step 1 applies to the inward field.
6. **Magnitude clamp.** When enabled, clamp each delta's magnitude to
   its per-vertex limit last, so no later smoothing can re-exceed it.

Neighbourhoods come from the neighbour dictionary built once over the
mesh's triangles (see the mesh-primitives file) and are shared by
every step. The whole sequence runs on the original mesh, before
subdivision, so subdivision interpolates an already-processed field;
subdivision marking reads the same adapted falloff the evaluation used
(see the slope-adaptive-falloff file).

## Sample code

```csharp
// The combination; each step is described in its own file.
static Vector3[] PostProcess(Vector3[] deltas, Vector3[] inwardDeltas,
    float[] clampLimits, float[] rawMoveLens, Mesh mesh,
    float inwardSmoothing, float smoothingThreshold,
    float smoothingStrength, float deltaSmoothing, bool useMagnitudeClamp)
{
    var neighbours = BuildNeighborDictionary(mesh.triangles, mesh.vertexCount);
    var smoothed = deltas;
    if (inwardSmoothing > 0f && inwardDeltas != null)
    {
        var smoothedInward = DeltaSmooth(inwardDeltas, mesh, inwardSmoothing);
        smoothed = (Vector3[])deltas.Clone();
        for (int i = 0; i < smoothed.Length; i++)
            smoothed[i] += smoothedInward[i] - inwardDeltas[i];
    }
    for (int pass = 0; pass < 3; pass++)
        smoothed = SmoothBoundary(smoothed, neighbours,
                                  smoothingThreshold, smoothingStrength);
    smoothed = WeldByPosition(smoothed, mesh.vertices);
    smoothed = ApplySoftness(smoothed, rawMoveLens, mesh, neighbours);
    if (deltaSmoothing > 0f)
        smoothed = DeltaSmooth(smoothed, mesh, deltaSmoothing);
    if (useMagnitudeClamp)
        for (int i = 0; i < smoothed.Length; i++)
            smoothed[i] = Vector3.ClampMagnitude(smoothed[i], clampLimits[i]);
    return smoothed;
}

// Alternating λ|μ smoothing of a delta field, welded afterwards.
static Vector3[] DeltaSmooth(Vector3[] deltas, Mesh mesh, float strength)
{
    var neighbours = BuildNeighborDictionary(mesh.triangles, deltas.Length);
    float lambda = 0.5f * strength;
    float mu = 1f / (0.1f - 1f / lambda);
    var current = deltas;
    for (int pair = 0; pair < 3; pair++)
    {
        current = DeltaPass(current, neighbours, lambda);
        current = DeltaPass(current, neighbours, mu);
    }
    return WeldByPosition(current, mesh.vertices);
}
```

## Merits

- One sequence is the stated contract between evaluation and
  subdivision: a defect is fixed by changing a step, not by adding a
  pass at a call site.
- Each step is local and deterministic; the only global quantity is
  the volume balance inside softness.
- Optional steps are gated by their settings being zero or absent, so
  a feature that needs only boundary smoothing and the clamp pays for
  only those.

## Demerits

- The sequence is a fixed order: a field whose defects need a
  different order (clamp before softness, say) is a different feature,
  not a setting of this one.
- Neighbour averages are unweighted, so smoothing strength varies with
  tessellation density; the steps accept that in exchange for sharing
  one neighbour dictionary.
- `rawMoveLens` must be recorded during evaluation; without it the
  volume balance and the influenced-region gate lose the suppressed
  part of the field, and that loss cannot be recovered afterwards.

## NEVER

- Never reorder the steps at a call site; the order is what keeps the
  clamp final, the weld before spread, and softness after boundary
  smoothing.
- Never smooth the whole field in place of the inward component in
  step 1; adding back only the inward change is what leaves the
  outward field as evaluated.
- Never run the sequence after subdivision, or let subdivision
  marking read a different falloff than evaluation did.
- Never drop `rawMoveLens` between evaluation and post-processing
  when volume balance or the influenced-region gate is in use.
- Never leave a step's pass count or strength implicit; they are
  settings of the feature, stated with its other settings.
