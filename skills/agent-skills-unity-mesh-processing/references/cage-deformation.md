# Cage-based deformation

## Problem

A lattice deforms only what fits inside a box, and anatomy rarely
does: a limb, a skirt, a tail each need a control structure shaped
like the part. Overlapping boxes for one part fight at their overlaps,
and box corners far from the surface move surface points in ways the
user did not intend. The generalization is to let the control
structure be an arbitrary closed mesh — a cage — hugging the part,
with each interior point expressed as a weighted blend of the cage's
vertices. Free-form deformation is the special case where the cage is
a box and the weights are Bernstein polynomials.

## Method

Binding computes, once, a weight of every cage vertex for every mesh
vertex (generalized barycentric coordinates). Posing is then linear:
`p' = Σ λᵢ(p) · c'ᵢ`. The coordinate family decides the behaviour:

- **Mean value coordinates.** A closed form: the weight of cage vertex i is proportional
  to `(tan(αᵢ₋₁/2) + tan(αᵢ/2)) / |cᵢ − p|`, with α the angles at p
  subtended by the cage edges around i, normalized over all cage
  vertices. Defined for any cage, convex or not, smooth, and cheap.
  The weights can go **negative** near concave cage regions or for
  points outside the cage: a negative weight moves the point against
  its handle.
- **Harmonic coordinates.** Each weight is a harmonic
  function over the cage interior: 1 at its own cage vertex, 0 at the
  others, linear along cage edges, satisfying Laplace's equation
  inside — computed by voxelizing the interior and relaxing, or by a
  mesh solve. By the maximum principle the weights are non-negative
  everywhere, even in strongly concave cages, and they fall off with
  distance measured inside the cage. The price is the solve, and
  points outside the cage have no coordinates.
- **Green coordinates.** Add a weight per cage
  face coupled to the face's normal, which makes the deformation
  approximately conformal (angle-preserving). They do not interpolate
  the cage and do not reproduce general affine maps, so they are a
  specialist choice, not a default.

All three share the cage requirements: the cage is closed, the mesh
is inside it, and the binding is computed in the rest state. BlendShapes
and other operators compose through the operator rule of the
BlendShape file, with the cage deformation as the operator L.

## Sample code

```csharp
// Binding: mean value weights of cage vertex i at point p (3D form
// summarized per cage triangle).
float[] BindMeanValue(Vector3 p, Vector3[] cage, int[][] cageTris)
{
    var w = new float[cage.Length];
    // Accumulate per-triangle contributions into w, then normalize:
    //   for each cage triangle (a, b, c) not containing p:
    //     project p onto the triangle's plane, compute the signed
    //     angles and the solid-angle term, add to w[a], w[b], w[c].
    float sum = 0f;
    foreach (var x in w) sum += x;
    for (int i = 0; i < w.Length; i++) w[i] /= sum;
    return w; // partition of unity: rest cage reproduces p exactly
}

// Posing: the same linear form for every coordinate family.
Vector3 Pose(Vector3[] weightsRow, Vector3[] posedCage)
{
    var p = Vector3.zero;
    for (int i = 0; i < posedCage.Length; i++) p += weightsRow[i] * posedCage[i];
    return p;
}
```

## Merits

- The control structure follows the part, so one cage replaces several
  overlapping boxes and their boundary fights.
- Binding is computed once; posing is a dense linear blend per vertex,
  as cheap as skinning, and the weights are inspectable data.
- Mean value coordinates need no solve and no meshing of the interior,
  so the binding step is simple and robust to cage tessellation.

## Demerits

- The weight table is vertices × cage vertices and dense; large cages
  make both memory and posing cost grow linearly in cage size.
- Mean value negativity in concave cages is a real artifact, not a
  corner case, for clothing and body parts with folds.
- Harmonic coordinates move the cost to a volumetric solve at bind
  time and exclude anything outside the cage by construction.
- Authoring a good cage is itself modelling work; a bad cage (too
  close, self-intersecting, wrong proportions) ruins every weight.

## NEVER

- Never bind a point outside the cage and ship the extrapolated
  weights; state the cage as the region of effect, like the lattice
  box.
- Never use mean value coordinates in a concave cage without checking
  for negative weights on the bound vertices.
- Never recompute the binding in a posed state; coordinates are a
  rest-state quantity, and re-binding posed breaks the identity that
  the rest cage reproduces the mesh.
