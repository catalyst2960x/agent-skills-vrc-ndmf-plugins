# Bounded biharmonic weights

## Problem

The biharmonic inpainting of the robust weight transfer file solves an
unconstrained quadratic problem. Its solution is smooth, but nothing
keeps it inside [0, 1]: weights overshoot above 1 and below 0 near
handle boundaries, and spurious local extrema appear inside the
region. The current pipeline clamps and renormalizes afterwards,
which distorts the field the solve produced — partition of unity is
recovered by scaling, not by the field itself. The same defect meets
any feature that computes handle weights for deformation (bones,
cage handles, lattice handles): a weight field that is not bounded
and does not sum to one is not a blending weight.

## Method

Bounded biharmonic weights:
for each handle j, find the weight field over the mesh (surface form)
or volume that

- minimizes the biharmonic energy `∫ ‖Δwⱼ‖²` — the same energy as the
  inpainting, so influences spread smoothly and shape-aware, following
  the surface instead of leaking across gaps,
- subject to equality constraints at the handle (wⱼ = 1 on handle j's
  own vertices, 0 on the other handles'),
- subject to **bound constraints** `0 ≤ wⱼ ≤ 1` everywhere,
- and partition of unity across handles, obtained by construction of
  the coupled solve or by normalization that the bounds make safe.

The bound constraints turn the solve from a linear system into a
quadratic program, solved with an active-set method: solve
unconstrained, move the most violated bounds into the active set as
equalities, re-solve, and repeat until no bound is violated. Each
iteration is a sparse solve against a matrix that changes only in its
constrained rows. The result is a weight field that is smooth,
bounded, local (influence falls off inside the shape, not across
concavities), and free of spurious extrema — the properties the
clamp-afterwards pipeline approximates.

The operator underneath matters as much as the bounds. Cotangent
weights from degenerate triangles corrupt both the energy and the
result; the robust form computes the Laplacian on the **intrinsic
Delaunay triangulation** of the mesh (the robust-Laplacian
construction): edge flips performed intrinsically,
on the surface's own metric, until every edge is intrinsically
Delaunay, after which cotangent weights are non-negative off-diagonal
and the operator is a proper M-matrix. The mesh's vertices and
embedding do not change; only the operator's connectivity does. The
same intrinsic operator improves the plain inpainting and the heat
method wherever they run on poor triangulations.

## Sample code

```csharp
// Active-set loop (schematic): the unconstrained solve is the
// inpainting solve of the robust weight transfer file.
float[] SolveBounded(SparseMatrix biharmonic, int[] handleVerts,
                     float[] handleValues)
{
    var fixedSet = new HashSet<int>(handleVerts);
    float[] w = SolveWithFixed(biharmonic, fixedSet, handleValues);
    while (true)
    {
        int worst = -1; float worstViolation = 0f;
        for (int i = 0; i < w.Length; i++)
        {
            if (fixedSet.Contains(i)) continue;
            float v = Mathf.Max(-w[i], w[i] - 1f);
            if (v > worstViolation) { worstViolation = v; worst = i; }
        }
        if (worst < 0) return w;                    // all bounds satisfied
        fixedSet.Add(worst);                        // clamp at the bound
        w = SolveWithFixed(biharmonic, fixedSet,
            i => i == worst ? Mathf.Clamp01(w[i]) : handleValues[i]);
    }
}
```

## Merits

- Weights are valid blending weights by construction: bounded,
  smooth, shape-aware, and local, with no post-hoc distortion.
- One framework serves bones, point handles, and cage handles, so a
  product can offer automatic weights for mixed handle types from a
  single solve.
- The intrinsic Delaunay operator removes the triangle-quality
  precondition that the plain cotangent Laplacian silently assumes.

## Demerits

- The active-set QP is a different implementation class from a linear
  solve: iterations multiply the solve cost, and convergence handling
  (cycling, tolerance) is real work.
- Biharmonic energy on a surface mesh is a surface diffusion; for
  characters with separate shells and interior structure, volumetric
  (tetrahedral) form is the full version and a further step.
- For weight **transfer** specifically, clamp + renormalize may be
  good enough; the bounded solve earns its cost where overshoot
  artifacts appear, or where weights are generated rather than
  transferred.

## NEVER

- Never describe clamped unconstrained output as bounded biharmonic
  weights; the bounds are part of the solve, not a post-process.
- Never build the biharmonic operator from a cotangent Laplacian
  whose triangle quality has not been considered; use the intrinsic
  Delaunay form when the mesh is not known-good.
- Never drop the equality constraints at other handles when solving
  for one handle; cross-handle zeros are what keep influences local.
