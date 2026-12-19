# As-rigid-as-possible deformation

## Problem

A brush moves vertices by a distance falloff: the surface near the
handle follows, the rest lags, and local detail — a crease, a pattern
of small bumps — is sheared, because nothing in the operator knows the
detail should rotate rather than stretch. For grab-and-move editing
(drag this part over there, bend this region), the user's intent is
that each small neighbourhood moves as rigidly as it can while the
handles reach their targets.

## Method

As-rigid-as-possible deformation. Each vertex
owns a cell — its one-ring — and the energy is the sum over cells of
the squared deviation between the deformed cell edges and a rotated
copy of the rest edges, weighted by cotangent weights:

`E = Σᵢ Σⱼ∈N(i) wᵢⱼ ‖(qᵢ − qⱼ) − Rᵢ(pᵢ − pⱼ)‖²`, minimized over the
free positions q and per-cell rotations Rᵢ, with handle vertices
fixed at their targets.

Minimization alternates two steps, each of which cannot increase E:

1. **Local step.** With positions fixed, each cell's best rotation is
   the orthogonal factor of its covariance matrix
   `Sᵢ = Σⱼ wᵢⱼ eᵢⱼ (qᵢ − qⱼ)ᵀ` from a 3×3 SVD, with the determinant
   corrected to +1 so the result is a rotation, not a reflection.
2. **Global step.** With rotations fixed, the optimal positions solve
   one linear system with the cotangent Laplacian of the rest mesh.
   That matrix does not change between iterations or between handle
   moves, so it is assembled and factored (or preconditioned) once;
   each iteration is a back-substitution per coordinate.

A few iterations (typically under ten) converge for interactive edits.
The same factorization serves every subsequent drag in the session.
BlendShapes and fitted results compose as usual: ARAP is an operator
on positions, applied in the rest state, and its result can seed or
follow the other operators.

## Sample code

```csharp
// One ARAP iteration: local rotations, then the global solve.
void Iterate(Vector3[] rest, Vector3[] q, bool[] isHandle,
             CotangentLaplacian lap /* factored once */)
{
    var rotations = new Matrix3x3[q.Length];
    for (int i = 0; i < q.Length; i++)
    {
        var s = Covariance(i, rest, q);            // Σ w e (qᵢ−qⱼ)ᵀ
        rotations[i] = PolarRotation(s);           // SVD, det corrected to +1
    }
    var b = new Vector3[q.Length];
    for (int i = 0; i < q.Length; i++)
        foreach (var (j, w) in lap.Neighbours(i))
            b[i] += 0.5f * w * (rotations[i] + rotations[j]) * (rest[i] - rest[j]);
    lap.SolveInto(b, q, isHandle);                 // handles held at targets
}
```

## Merits

- Detail rotates with the part instead of shearing; large handle
  moves stay plausible where a falloff brush collapses.
- The expensive object (the factored Laplacian) is built once per mesh
  and reused across iterations, drags, and handle sets.
- Energy decreases monotonically, so iteration count is a quality
  dial with a safe early exit, not a stability risk.

## Demerits

- Needs a sparse linear solver and a 3×3 SVD per vertex per iteration;
  the implementation step from a brush is large.
- Cotangent weights go negative on obtuse triangles, which can make
  the system indefinite on poor meshes; the operator inherits the
  mesh-quality sensitivity of every cotangent method.
- Rigidity is a prior, not a guarantee: strong handle constraints far
  apart will still stretch the region between them, by design of the
  energy.
- Every connected component needs at least one handle, or the system
  is singular for that component.

## NEVER

- Never run the global step with a Laplacian assembled from the
  deformed positions; the matrix is a rest-state object — that
  constancy is what makes the factorization reusable.
- Never accept a reflection from the SVD (determinant −1) as a cell
  rotation; correct it, or the cell turns inside out.
- Never present an ARAP result after zero local/global iterations as
  converged; state the iteration count with the result.
