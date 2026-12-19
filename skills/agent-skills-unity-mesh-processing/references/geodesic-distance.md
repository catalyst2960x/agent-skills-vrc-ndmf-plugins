# Geodesic distance (the heat method)

## Problem

Several features need distance **along the surface**: a brush radius
that should not jump a fold, a falloff that should stop at a gap
between leg and leg, a mask that should dilate over the garment rather
than through the body. Euclidean distance answers all of these wrong
in exactly the places that matter — across folds, gaps, and nearby
but separate shells — which is the same failure family as weight
bleeding. Exact geodesic algorithms (window propagation over edges)
are intricate; the practical need is a smooth, robust approximation
for all vertices at once.

## Method

The heat method, built on the relation between heat diffusion and
distance: for small time `t`, the diffused field's gradient points
along geodesics away from the sources. Two sparse
solves on the mesh's own operators, with the cotangent Laplacian L
and the lumped mass matrix M:

1. **Diffuse.** Solve `(M + tL) u = δ` — one implicit (backward Euler)
   step of the heat equation from a delta at the source set, with
   `t = h²` and h the mean edge length. Only the direction of the
   heat's gradient matters, which is what makes a single large step
   usable.
2. **Direction.** Per triangle, `X = −∇u / |∇u|`: the unit field
   pointing away from the sources, along geodesics.
3. **Recover distance.** Solve the Poisson problem `L φ = −∇·X`; φ is
   the distance function (shifted so its minimum on each component is
   0).

Both systems are symmetric positive definite and constant per mesh.
With a factorization available, factor once and each new source set
costs two back-substitutions; that makes repeated queries — per bone,
per mask object, per brush dab — cheap after the first. The
dependency-free form assembles both operators in compressed sparse
row form in double precision and solves each with Jacobi-preconditioned
conjugate gradient (diagonal preconditioner, relative-residual stop),
rebuilding per call; it trades the factorization's reuse for having
no solver dependency, and is the form to use when the distance is
computed once per source state rather than per brush dab. The result is approximate in a controlled
way: it is the exact distance of a slightly smoothed surface, with the
smoothing scale set by √t; at typical avatar densities the error is a
small fraction of the edge length away from sources.

Assembly details of the dependency-free form:

- **Operators.** The cotangent Laplacian is assembled per triangle:
  for edge `(a, b)` opposite corner `c`, weight `w = ½ cot(angle at
  c)`, added as `+w` to both diagonal entries and `−w` to both
  off-diagonals, with `cot = dot(u, v) / |cross(u, v)|` and a zero
  contribution when the cross product vanishes. The lumped mass is
  one third of each incident triangle's area. Degenerate triangles
  (doubled area below a stated epsilon) contribute no mass, no
  stiffness, and no gradient. The heat operator is `M + tL` with a
  small diagonal regularization; `t = h²` with `h` the mean length
  over unique edges.
- **Gradient and divergence.** Per triangle, the gradient of the
  diffused field is `∇u = (n × Σ uᵢ (pₖ − pⱼ)) / (2·area)` over the
  cyclic corners, and `X = −∇u / |∇u|` (zero when the gradient
  vanishes). The Poisson right-hand side accumulates, per corner,
  `area × dot(gᵢ, X)` where `gᵢ` is the same cyclic form for the
  corner's basis function — the integrated divergence of `X`.
- **Components and pinning.** Connected components come from the
  neighbour graph. The Poisson system pins every seed vertex (row
  replaced by identity, right-hand side zeroed) and one vertex of
  each unseeded component, so the system stays nonsingular; the
  result is shifted so each seeded component's minimum is 0.
- **Empty and unreachable cases.** Empty input, no triangles, or no
  seed anywhere returns all-NaN. Vertices in components with no seed
  are NaN, not zero: zero would read as "at the source" to every
  consumer. Seeds are a boolean array over vertices.

Consumers in this skill: brush falloff and selection spread in vertex
editing, falloff in partial application, mask dilation in the
bone-limit step of weight transfer, and smoothing neighbourhoods —
anywhere a radius is currently Euclidean.

## Sample code

```csharp
// Setup once per mesh; Solve per source set.
class GeodesicDistance
{
    SparseFactorization heatFactor;    // (M + tL)
    SparseFactorization poissonFactor; // L, one vertex pinned per component

    float[] Solve(bool[] isSource, MeshOperators ops)
    {
        var delta = new float[ops.Count];
        for (int i = 0; i < delta.Length; i++) delta[i] = isSource[i] ? 1f : 0f;
        var u = heatFactor.Solve(delta);              // step 1
        var div = ops.DivergenceOfNormalizedGradient(u); // steps 2–3, RHS
        var phi = poissonFactor.Solve(div);
        ShiftPerComponent(phi, ops);                  // minimum 0 per component
        return phi;
    }
}
```

## Merits

- Surface-following distance for every vertex from two standard
  sparse solves — no window bookkeeping, no edge-case cascade.
- Prefactorization makes it a shared primitive: many source sets over
  one mesh amortize to back-substitutions.
- Robust on meshes where exact
  geodesic codes need careful degeneracy handling.

## Demerits

- Approximate: near the source and near sharp features the distance
  is smoothed at scale √t; it must not be sold as exact geodesic
  distance.
- Needs the sparse-solve machinery (assembly, factorization) that the
  plain neighbour-dictionary features avoid; it is worth building once
  the inpainting or ARAP work needs the same solver.
- One pinned vertex per connected component is required for the
  Poisson solve; components with no source get no meaningful field.

## NEVER

- Never substitute Euclidean distance for a surface radius in a new
  feature without stating the substitution; the leak across folds is
  silent and looks like a tuning problem.
- Never report heat-method output as exact geodesic distance; state
  the time step (the smoothing scale) with the result.
- Never solve per source set with a fresh factorization when the mesh
  is unchanged and a factorization is in use; the factorization is
  the reusable asset.
- Never return zero for unreachable vertices; NaN is the stated
  no-distance value, and consumers test for it.
