# Slope-adaptive falloff curve evaluation

## Problem

A distance falloff `AnimationCurve` is a modelling control: its shape
states how a deformation amount falls with distance. A near-vertical
segment makes neighbouring vertices step by almost the full amount, and
the surface between them cracks; adding vertices does not fix it,
because the slope itself is the step. Averaging the whole curve over a
window removes the step but also deforms an ordinary S-curve, whose
shape the user chose. The evaluation must therefore adapt only where
the curve is too steep for the mesh to represent, and every consumer —
CPU field evaluation, a GPU lookup-table upload, subdivision marking —
must read the same adapted curve, or the consumer that reads the raw
curve reintroduces the crack the others removed.

## Method

Bake the adapted curve into a cached 1024-entry table over the
normalized domain `[0, 1]` and evaluate by linear interpolation in the
table:

1. **Sample.** `raw[i] = curve.Evaluate(i / 1023)` for `i` in
   `0..1023`. Build a prefix sum of `raw` so any window average is one
   subtraction.
2. **Slope weight.** At each entry, estimate the local slope from the
   samples four entries either side (clamped at the ends):
   `slope = |raw[to] − raw[from]| / ((to − from) / 1023)`. Map slope to
   a weight with a smoothstep band: weight 0 at slope ≤ 8, weight 1 at
   slope ≥ 20, `w²(3 − 2w)` of the normalized position between.
3. **Window average.** The adapted value blends `raw[i]` toward the
   average of `raw` over a window of ±0.08 of the domain
   (±82 entries, clamped at the ends). The blend weight is the window
   average of the slope weights over the same window, doubled and
   clamped to `[0, 1]`: averaging the weight field keeps the blend
   boundary from becoming a new steep segment, and the doubling makes
   a fully steep region reach the full window average despite the
   weight average being diluted at its edges.
4. **Evaluate.** Clamp the input to `[0, 1]`, scale to table position,
   and linearly interpolate between adjacent entries. A null curve
   evaluates to 0.

Cache the table keyed by curve reference, so repeated evaluation and
the GPU upload share one bake. The cache is small and bounded: when it
already holds eight curves, clear it before adding another. Because
the key is the reference, mutating a curve in place after its first
evaluation returns the stale table; a caller that edits a curve
replaces the curve object, or the cache key must include the curve's
contents.

The constants — table size 1024, window ±0.08, slope band 8–20, slope
span ±4 entries — are stated parameters of the evaluation, shared by
every consumer. Changing any of them changes the adapted curve, so
they are fixed in one place, not per call site.

## Sample code

```csharp
// Build the adapted table; Evaluate lerps in it. Cache by curve
// reference, bounded, cleared when full.
static float[] BuildFalloffTable(AnimationCurve curve)
{
    const int size = 1024;
    const float windowHalfWidth = 0.08f, slopeLow = 8f, slopeHigh = 20f;
    var raw = new float[size];
    for (int i = 0; i < size; i++)
        raw[i] = curve.Evaluate((float)i / (size - 1));
    var prefix = new float[size + 1];
    for (int i = 0; i < size; i++) prefix[i + 1] = prefix[i] + raw[i];

    var weights = new float[size];
    for (int i = 0; i < size; i++)
    {
        int from = Mathf.Max(0, i - 4), to = Mathf.Min(size - 1, i + 4);
        float slope = Mathf.Abs(raw[to] - raw[from])
                      / ((to - from) / (float)(size - 1));
        float w = Mathf.Clamp01((slope - slopeLow) / (slopeHigh - slopeLow));
        weights[i] = w * w * (3f - 2f * w);
    }
    var weightPrefix = new float[size + 1];
    for (int i = 0; i < size; i++)
        weightPrefix[i + 1] = weightPrefix[i] + weights[i];

    int halfWindow = Mathf.RoundToInt(windowHalfWidth * (size - 1));
    var table = new float[size];
    for (int i = 0; i < size; i++)
    {
        int from = Mathf.Max(0, i - halfWindow);
        int to = Mathf.Min(size - 1, i + halfWindow);
        float averaged = (prefix[to + 1] - prefix[from]) / (to - from + 1);
        float weight = (weightPrefix[to + 1] - weightPrefix[from])
                       / (to - from + 1);
        table[i] = Mathf.Lerp(raw[i], averaged, Mathf.Clamp01(weight * 2f));
    }
    return table;
}
```

## Merits

- An ordinary S-curve passes through unchanged wherever its slope is
  within the band; intervention is confined to segments the mesh
  cannot represent.
- One baked table is the single adapted curve for CPU evaluation, GPU
  upload, and subdivision marking, so the three cannot disagree.
- Evaluation after the bake is a clamp, a scale, and a lerp; the bake
  is two prefix sums and one pass.

## Demerits

- The adapted curve is not the authored curve in steep regions: the
  peak of a narrow spike is lowered and its skirts widened by the
  window. That is the intended trade, but it is a change to a user
  control and must be stated as one.
- The reference-keyed cache does not see in-place curve edits.
- The slope band is in units of curve value per normalized domain; a
  curve authored over a different domain meaning needs the band
  restated, not reused silently.

## NEVER

- Never window-average the whole curve; adapt by local slope, and
  average the weight field so the blend boundary is not a new step.
- Never let one consumer read the raw curve while another reads the
  adapted table; subdivision marking in particular must use the
  adapted curve.
- Never key the cache by reference while also mutating curves in
  place; one of the two must give.
- Never scatter the constants across call sites; the table is one
  curve only while every consumer bakes it the same way.
