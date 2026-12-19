# Pose space deformation (corrective shapes)

## Problem

Linear skinning and static BlendShapes cannot express corrections
that depend on the pose: the elbow that should crease when bent, the
shoulder that collapses at a raised arm, the bicep that bulges with
flexion. Authoring one static shape per problem pose does not say how
corrections combine at intermediate poses or when two joints move
together. The missing piece is a function from pose (joint angles) to
correction, built from sculpted examples.

## Method

Pose space deformation:

1. **Examples.** At selected poses θₖ, sculpt the correct shape. The
   correction is stored relative to what the base deformation
   (skinning) produces at that pose: in the weighted form (the weighted form), the
   correction is defined in the rest pose — un-skinned — so that
   adding it to the base and applying standard skinning reproduces
   the sculpt.
2. **Interpolation.** The correction at a new pose is a scattered-data
   interpolation over pose space: `Δ(θ) = Σₖ φ(‖θ − θₖ‖) · Δₖ` with φ
   a radial basis kernel, the coefficients solved so examples are
   reproduced at their own poses. Pose distance is measured on joint
   angles (quaternions or axis-angle), not on positions.
3. **Combination.** Because interpolation is over the joint pose
   vector, two joints' corrections blend by the same rule; example
   poses at combined configurations pin down the interactions the
   single-joint examples cannot express.

In an NDMF product this becomes a build-time generator rather than a
runtime system: the examples are authored shapes with their poses,
the generator emits the corrective BlendShapes, and the runtime
interpolation is realized by the Animator — parameters driven from
joint state, shape weights driven from parameters — since VRChat
avatars have no custom runtime code. The build-time half (storing
examples, solving the interpolation coefficients, emitting shapes
whose weights the Animator blends) is the part this skill covers;
the coefficient solve is the RBF system of the deformation-transfer
file with pose vectors as the input points.

Related operator: **delta smoothing** smooths the
skinned result itself — Laplacian smoothing in a frame that separates
the deformation's rotation from its detail — removing skinning
wrinkle artifacts without a pose library. It is a deformation-stage
filter, not a corrective-shape method, and is recorded here as the
neighbouring technique.

## Sample code

```csharp
// Build-time: coefficients for one corrective channel from examples.
// Poses are vectors (joint angles flattened); deltas are per-vertex.
class PoseSpace
{
    float[][] examplePoses;      // θₖ
    Vector3[][] exampleDeltas;   // Δₖ, rest-pose (un-skinned) form
    float[] coefficients;        // solved: Σ φ(|θ−θₖ|) reproduces Δₖ at θₖ

    Vector3[] Evaluate(float[] pose)
    {
        var result = new Vector3[vertexCount];
        for (int k = 0; k < examplePoses.Length; k++)
        {
            float w = Kernel(Distance(pose, examplePoses[k]));
            if (w <= 0f) continue;
            for (int i = 0; i < vertexCount; i++)
                result[i] += w * coefficients[k] * exampleDeltas[k][i];
        }
        return result;
    }
}
```

## Merits

- Corrections are authored as sculpts at poses an artist can reach,
  and the interpolation covers the continuum between them.
- The pose-space formulation handles joint interaction explicitly:
  add a combined example where the blend of singles is wrong.
- The build-time generator form fits the NDMF constraint: all solving
  happens at build, the avatar ships plain shapes and parameters.

## Demerits

- Example count grows with the pose space's dimension; covering two
  interacting joints densely is already expensive in sculpting time.
- RBF interpolation extrapolates poorly: poses far from every example
  get corrections that fade or distort, silently.
- The runtime realization through Animator parameters quantizes what
  the mathematics states continuously (parameter precision, driver
  update order); the generated form is an approximation of PSD, not
  PSD itself.

## NEVER

- Never store an example correction in its skinned (posed) form for a
  WPSD pipeline; the correction is defined un-skinned, or skinning
  applies the deformation twice.
- Never interpolate corrections in position space; the interpolation
  variable is the pose, and position-space blending is deformation
  transfer, a different feature.
- Never let a generated corrective ship without its driving
  parameters; an undriven corrective shape is dead weight in the
  avatar.
