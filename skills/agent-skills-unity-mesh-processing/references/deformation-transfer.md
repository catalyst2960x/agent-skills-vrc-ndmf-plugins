# Deformation transfer

## Problem

A deformation exists on one mesh — a sculpted pose, a fitted shape, a
set of BlendShapes on a body — and is needed on another mesh with
different topology: the garment fitted to that body, the LOD, the
variant character. Copying per-vertex deltas needs identical
topology. Projecting each shape separately (the operator rule applied
per shape through a fit) works, but treats each shape independently
and re-runs the fit for every one. Deformation transfer moves the
deformation itself, as a field of local transformations, through a
correspondence built once.

## Method

Two forms, by what the correspondence can support.

**Deformation gradients**:

1. Build a correspondence between source and target triangles: from a
   few user markers grown over both surfaces, or from the closest-point
   correspondence a fit already established (see the surface-fitting
   file).
2. For each source triangle, compute the affine transformation
   (deformation gradient) taking it from rest to deformed, including
   the normal-direction component so the triangle's frame is fully
   determined.
3. Solve for target positions whose per-triangle transformations match
   the transferred ones in the least-squares sense, with a smoothness
   term between adjacent triangles and positional constraints where
   the correspondence is certain. The system matrix depends only on
   the rest target and the correspondence, so it is factored once;
   each additional deformation (each BlendShape of the source) is a
   new right-hand side and a back-substitution.
4. Target shapes are the solved positions minus the target rest,
   re-expressed as deltas by the operator rule.

**RBF retargeting**: choose control points on the source (a stride sample of
its vertices), solve the radial-basis system that maps their rest
positions to their deformed positions — kernel plus affine term,
solved once — then evaluate that warp at every target vertex. Kernels
in use: Gaussian, thin plate, multiquadric (biharmonic), inverse
multiquadric, and compactly supported compactly supported C2. This transfers
positions through space rather than along the surface: simple,
topology-free, and appropriate when the two meshes occupy the same
volume but the surface correspondence is unreliable.

Correspondence can also be built in **UV space** (the MeshDataTransfer
sampling spaces: World, Local, Active UV, Topology): when
both meshes share a UV layout, sampling by UV is exact where 3D
proximity is ambiguous across folds.

## Sample code

```csharp
// RBF warp: solve once per deformation, evaluate per target vertex.
class RbfWarp
{
    Vector3[] controlRest, weights; // weights from the solved system
    Vector3 affineT; Matrix3x3 affineL;

    static RbfWarp Fit(Vector3[] rest, Vector3[] deformed, Func<float, float> kernel)
    {
        // H = [ K  1  P ]   solve H · [w; a; L] = [deformed; 0; 0]
        //        [ 1ᵀ 0  0 ]        with Kᵢⱼ = kernel(|pᵢ − pⱼ|)
        //        [ Pᵀ 0  0 ]
        ...
    }

    Vector3 Evaluate(Vector3 p)
    {
        var result = affineT + affineL * p;
        for (int i = 0; i < controlRest.Length; i++)
            result += weights[i] * Kernel((p - controlRest[i]).magnitude);
        return result;
    }
}

// Gradient form: per additional shape, only the right-hand side changes.
foreach (var shape in sourceShapes)
{
    var rhs = BuildRhs(TransferGradients(shape));
    var solved = factoredSystem.Solve(rhs);
    AddShape(target, solved - targetRest);
}
```

## Merits

- The correspondence and the factorization are built once and serve
  every shape; transferring the twentieth shape costs a
  back-substitution, not a refit.
- The gradient form preserves local rotation and scale of the source
  deformation, which per-vertex delta copying cannot express across
  different tessellation.
- The RBF form needs no surface correspondence at all, which makes it
  the fallback when fitting is unreliable (crossing shells, large
  proportion differences).

## Demerits

- The gradient form is only as good as its correspondence; a wrong
  triangle pairing transfers a plausible-looking wrong deformation.
- RBF warps act through space: they move the target's far side when
  the near side deforms if control points are sparse, and dense
  control sets make the solve cubic in their count.
- Least-squares application smooths the deformation; sharp local
  features of the source arrive softened.

## NEVER

- Never transfer through a correspondence that has not been inspected
  (marker placement or fit quality); the method has no internal check
  that the pairing is semantically right.
- Never solve the RBF system without the affine term; a kernel-only
  warp cannot reproduce a global translation or rotation of the whole
  source.
- Never present an RBF warp as surface-faithful; it is a spatial warp,
  and its off-surface behaviour is part of its definition.
