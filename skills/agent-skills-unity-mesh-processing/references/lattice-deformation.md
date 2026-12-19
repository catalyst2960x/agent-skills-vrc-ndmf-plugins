# Lattice deformation (free-form deformation)

## Problem

A mesh — or a BlendShape on it — needs a broad, smooth reshape: a
proportion change, a bend, a bulge that follows no surface field.
Vertex-by-vertex editing is the wrong granularity, and a surface-field
operator (fitting, denting) cannot express a deformation that is not
defined by another surface. A lattice gives a few dozen handles whose
motion deforms everything inside smoothly.

## Method

A free-form deformation lattice over a stated region:

1. Place a box around the region, aligned to the object or the avatar,
   and divide it into a control grid (a resolution per axis, typically
   2–4; the control point count is the product of (resolution + 1)
   over the axes).
2. For each enclosed vertex, compute its lattice coordinates
   (s, t, u) in the box once.
3. The deformed position is the Bernstein sum over the grid:
   `P'(v) = Σ B_i(s) · B_j(t) · B_k(u) · C_ijk`, with `B` the Bernstein
   basis of the axis resolution and `C` the (possibly moved) control
   points. With unmoved control points the sum is the identity.
4. Moving control points deforms every enclosed vertex smoothly; the
   deformation is infinitely smooth inside the box.
5. Vertices outside the box are untouched. A hard boundary at the box
   face is the default; a product that needs a blend multiplies the
   displacement by an envelope weight over the lattice coordinates.

Normals after deformation are recomputed (welded by base position, per
the BlendShape file) or transformed by the local Jacobian of the
deformation; recalculation is the form tools ship. BlendShapes go
through the operator rule: an existing shape is re-expressed as
`L(base + shape) − L(base)`, and a shape authored with the lattice is
`L(base) − base`. The lattice is an operator L like any other; its
handles are how a user specifies L interactively (SceneView handles
per control point, with an optional mirror across the avatar's
symmetry plane).

## Sample code

```csharp
// Bernstein evaluation for one vertex.
Vector3 Evaluate(Vector3 latticeCoord, Vector3[,,] control)
{
    int n = control.GetLength(0) - 1;
    int m = control.GetLength(1) - 1;
    int l = control.GetLength(2) - 1;
    var result = Vector3.zero;
    for (int i = 0; i <= n; i++)
    for (int j = 0; j <= m; j++)
    for (int k = 0; k <= l; k++)
    {
        float w = Bernstein(n, i, latticeCoord.x)
                * Bernstein(m, j, latticeCoord.y)
                * Bernstein(l, k, latticeCoord.z);
        result += w * control[i, j, k];
    }
    return result;
}

static float Bernstein(int n, int i, float t)
{
    return Binomial(n, i) * Mathf.Pow(t, i) * Mathf.Pow(1f - t, n - i);
}

// Authoring a shape through the lattice (operator rule).
Vector3[] ShapeDelta(Mesh baseMesh, int shape, Lattice lattice)
{
    var posed = ApplyShape(baseMesh, shape);       // base + shape deltas
    var movedBase = lattice.Deform(baseMesh.vertices);
    var movedPosed = lattice.Deform(posed);
    return Subtract(movedPosed, movedBase);        // L(base+shape) − L(base)
}
```

## Merits

- Very few controls move very many vertices, and the result is smooth
  by construction at any mesh density — the lattice does not care how
  the region is triangulated.
- The same operator serves direct mesh editing and BlendShape
  authoring, and composes with other operators through the
  re-expression rule.
- Lattice coordinates are computed once; re-evaluating after a handle
  move is a dense but simple sum, fast enough for interactive preview
  at avatar mesh sizes.

## Demerits

- The influence region is a box. Curved anatomy needs several local
  lattices or accepts a coarse fit of the region to the body part.
- Handles grow cubically with resolution: 3 per axis is 64 control
  points, already a cluttered SceneView; higher resolutions are
  unusable interactively.
- No volume preservation: strong bends pinch, and the box boundary is
  a visible seam in the deformation without an envelope.

## NEVER

- Never deform positions and silently keep the old normals; recompute
  or Jacobian-transform, and state which.
- Never apply the lattice to a shape's deltas directly; re-express the
  shape through the operator rule.
- Never let the lattice move a vertex outside its stated region; the
  box (and the envelope, when present) is the whole contract.
- Never use a lattice for fine work; it is a broad-stroke operator,
  and detail belongs to vertex editing.
