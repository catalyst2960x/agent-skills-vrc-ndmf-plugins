# Smoothing

## Problem

Computed fields and edited geometry carry per-vertex noise: a
deformation field that steps at a region boundary, weights that jitter
between neighbouring vertices, deltas whose seam duplicates disagree.
Smoothing removes the noise, but indiscriminate smoothing also removes
designed steps — a bulge's plateau, a weight crease — and splits
seams. The feature is choosing, per field, what is allowed to move.

## Method

Neighbours come from the neighbour dictionary built over the mesh's
triangles (see the mesh-editing file). Three forms, by what may move:

- **Uniform Laplacian smoothing.** Each value becomes
  `Lerp(value, neighbourAverage, strength)`, iterated a stated number
  of times. For fields with no designed steps: auxiliary geometry,
  follow-mesh deltas, weight cleanup inside a region.
- **Threshold-form boundary smoothing.** For deformation fields whose
  steps are designed. A vertex is smoothed toward its neighbours'
  average only in proportion to how close its magnitude already is to
  theirs:
  `t = clamp01((threshold − |mag − neighbourMag|) / threshold) × strength`.
  Where the magnitude jump exceeds the threshold, the step is intended
  and nothing moves; where the field is already near-continuous, the
  residual noise is blended out. This is the form that smooths a
  bulge's skirt without shrinking its plateau.
- **Region-restricted smoothing.** The uniform form iterated over a
  subset (vertices near a mask boundary, near unmatched vertices in
  weight transfer), with values outside the subset restored after
  every pass, so the smoothing cannot leak across the boundary it was
  meant to soften.
- **Alternating λ|μ smoothing (positions).** For positions rather than
  field values, the uniform form's shrinkage is countered by
  construction: a pass with factor +λ is followed by a pass with
  factor −μ, |μ| > λ (common pairs 0.33/−0.34 and 0.5/−0.53). The pair
  is a filter with a pass band — low frequencies, the shape itself,
  pass; high frequencies, the noise, are attenuated — so the enclosed
  volume survives pass counts that would collapse the uniform form.
  Corrective smoothing reaches similar preservation with an explicit
  correction toward the original positions, at higher cost per pass.

- **Corrective smoothing of a displacement field.** Where the field
  must stay smooth without shrinking — a correction field that also
  has to hold a clearance — smooth the displacement, not the
  positions, with a correction step toward the pre-smoothing field
  (the corrective form), restricted to a range measured by distance along
  the surface with falloff. Neighbourhoods defined by topological
  rings and uniform (unweighted) Laplacian averages depend on vertex
  density: the same setting acts strongly where vertices are dense
  and weakly where they are coarse. Weight by edge length or area,
  and measure range on the surface, not in rings.

After any of the forms, **weld by position**: group vertices whose
positions agree within a stated epsilon,
average each group's values, and write the average back to every
member. Topological neighbours differ across a UV or normal seam, so
smoothing alone leaves seam duplicates with different values; the weld
is what makes the result seam-safe, and it runs after smoothing, not
instead of it.

## Sample code

```csharp
// Threshold-form boundary smoothing, one pass.
static Vector3[] SmoothBoundary(Vector3[] deltas,
    Dictionary<int, List<int>> neighbours, float threshold, float strength)
{
    var smoothed = new Vector3[deltas.Length];
    for (int i = 0; i < deltas.Length; i++)
    {
        var current = deltas[i];
        var list = neighbours[i];
        if (list.Count == 0) { smoothed[i] = current; continue; }
        var average = Vector3.zero;
        foreach (var n in list) average += deltas[n];
        average /= list.Count;

        float diff = Mathf.Abs(current.magnitude - average.magnitude);
        if (diff < threshold)
        {
            float t = Mathf.Clamp01((threshold - diff) / threshold) * strength;
            smoothed[i] = Vector3.Lerp(current, average, t);
        }
        else
        {
            smoothed[i] = current;
        }
        if (smoothed[i].magnitude < 0.00005f) smoothed[i] = Vector3.zero;
    }
    return smoothed;
}

// The full sequence used by deformation fields:
for (int pass = 0; pass < 3; pass++)
    deltas = SmoothBoundary(deltas, neighbours, threshold, strength);
deltas = WeldByPosition(deltas, basePositions); // seam agreement, always last
```

## Merits

- Local and deterministic: a pass is a function of the neighbour
  dictionary and two parameters with units the user can reason about.
- The threshold form separates noise from design by a measurable
  criterion (magnitude difference), not by a region the user must
  paint.
- Welding makes every form safe on seamed meshes without
  the forms needing to know about seams.

## Demerits

- Laplacian smoothing is a low-pass filter: it shrinks peaks and
  volume with every pass, in the Laplacian forms; the threshold form
  limits where, not whether, and the λ|μ pair is the exception for
  positions.
- The weld epsilon is a judgement: too large merges distinct nearby
  detail, too small leaks seams.
- Neighbour averages are unweighted by edge length or area, so
  irregular tessellation smooths irregularly; the forms here accept
  that in exchange for simplicity and speed.

## NEVER

- Never smooth a position-keyed field without the weld afterwards;
  seam duplicates will diverge.
- Never use the uniform form where a step is designed; that is what
  the threshold form exists for.
- Never smooth a field in place across passes that later passes or
  other consumers still need in its unsmoothed form (raw move lengths
  feed later computation).
- Never define a smoothing range in topological rings, or average
  unweighted over irregular tessellation, where the result must be
  uniform across densities.
- Never leave the pass count and strength implicit; smoothing is a
  parameter of the feature, stated with the feature's other settings.
