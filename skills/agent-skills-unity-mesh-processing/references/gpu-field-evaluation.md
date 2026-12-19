# GPU field evaluation

## Problem

Per-vertex field evaluation — nearest surface distance, raycasts,
inside tests, coverage, the displacement composed from them — is the
expensive core of deformation and fitting, and it is independent per
vertex, which is the shape of work a GPU does well. The pipeline
around it (spatial structure construction, subdivision, smoothing,
topology, frame construction) is sequential and adjacency-driven,
which is the shape of work a GPU does badly. Drawing the line between
the two is the feature.

## Method

- **GPU side:** the field evaluation only. One thread per body vertex;
  inputs are the flat BVH export (see the BVH file), the baked vertex
  attributes, and scalar settings; outputs are exactly the arrays the
  shared post-processing consumes (deltas, raw move lengths, clamp
  limits). Anything the kernel cannot evaluate is pre-baked on the
  CPU: an AnimationCurve becomes a lookup table (1024 entries over
  [0, 1], linear interpolation), the bone mask becomes a per-vertex
  array, mask objects become bounds arrays.
- **CPU side:** everything else. Settings sanitization, mesh baking,
  BVH construction, lookup baking, the connectivity filter's graph
  walk, boundary smoothing and seam welding, subdivision, BlendShape
  frame construction, additional-mesh follow, and all pass/preview
  control.
- **Transfer shape:** one round trip per evaluation — which, inside a
  subdivision loop, means one per level. Buffers are created per call
  and released in a `finally`; nothing GPU-side persists between calls.
- **Parity:** the kernel mirrors the CPU control flow exactly — same
  traversal order and pruning, same sampling-stride and minimum-hit
  settings, clamp limits written at the same points — and shared
  post-processing runs once on the CPU after either path. Agreement is
  verified by tests that run both paths over the same fixtures and
  compare to a stated float tolerance; tests self-skip where
  no compute device exists.
- **Fallback:** the CPU path is the reference implementation and is
  always present. Unavailability (no compute support, no source
  triangles, any exception) falls back without the caller changing
  code, and a per-component setting selects the path where the product
  offers the choice.

## Sample code

```csharp
// Curve baking: the kernel samples a table, never the curve.
var lut = new float[LutSize];
for (int i = 0; i < LutSize; i++)
    lut[i] = settings.DistanceFalloff.Evaluate((float)i / (LutSize - 1));

// Dispatch and readback: only result arrays come back.
shader.SetBuffer(kernel, "ClothingVerts", Make(clothingVerts, 12));
shader.SetBuffer(kernel, "NodeData", Make(nodeData, 16, nodeCount));
shader.SetFloat("SurfaceCap", surfaceCap);
shader.SetInt("RaycastSamplingInterval", settings.RaycastSamplingInterval);
shader.Dispatch(kernel, (count + 63) / 64, 1, 1);
outDeltas.GetData(deltas);
outRawMoveLens.GetData(rawMoveLens);
outClampLimits.GetData(clampLimits);

// Caller shape: GPU attempt, CPU reference as the fallback.
bool evaluated = settings.UseGpu && GpuFieldEvaluator.TryEvaluate(
    settings, clothing, boneMask, maskBounds,
    out deltas, out rawMoveLens, out clampLimits);
if (!evaluated)
    EvaluateFieldCpu(settings, clothing, boneMask, maskBounds,
        out deltas, out rawMoveLens, out clampLimits);
deltas = PostProcess(deltas, clampLimits, mesh, settings); // shared
```

## Merits

- The gain is bounded by what stays on the CPU (BVH construction,
  baking); that remainder is the ceiling of the division, whatever
  the kernel speed.
- Parity is a testable property, not a hope: identical control flow
  plus a tolerance-tested comparison on fixtures.
- The CPU reference keeps the feature working on every machine,
  including build machines without a suitable GPU.

## Demerits

- Bounded gain by construction; products whose cost sits in
  preparation or post-processing see little.
- Float agreement is to tolerance, not bit equality; a test or a
  feature that needs identical bits must use the CPU path.
- A compute kernel that fails to compile still loads as an asset and
  its kernel index still resolves; Dispatch logs an error and the
  readback returns uninitialized memory. There is no C# API to query
  kernel validity, so a broken kernel produces garbage, not an
  exception — and the fallback does not trigger.

## NEVER

- Never move adjacency or topology work (smoothing, welding,
  connectivity, subdivision) into the kernel to chase speed; it does
  not batch, and the transfer cost eats the gain.
- Never ship a kernel whose compilation has not been verified in the
  Editor on the target device class; a failed kernel returns garbage
  silently.
- Never use HLSL identifiers that collide with intrinsics or primitive
  types (`point`, `distance`, and their kin) as variable names; the
  kernel compiler rejects them, under the failure mode above.
- Never let the GPU and CPU paths diverge in control flow, settings
  interpretation, or post-processing.
- Never remove the CPU path; it is the reference implementation, the
  test baseline, and the fallback in one.
