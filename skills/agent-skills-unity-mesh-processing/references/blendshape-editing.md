# BlendShape editing

## Problem

BlendShapes are how Unity meshes carry authored deformation: per
shape, per frame, a triplet of deltas (vertices, normals, tangents)
against the base mesh. Editing them — creating a shape from a
deformation, carrying shapes through a topology change, re-expressing
a shape after another deformation — fails in characteristic ways:
shapes silently dropped by a mesh rebuild, normal deltas that fight
the position deltas at seams, and measurements taken against a base
that was not at weight zero.

## Method

- **Frame construction.** A shape frame is the difference of two
  states of the same topology. Build the deformed mesh, recalculate
  its normals, recalculate the undeformed mesh's normals, and take
  delta normals = deformed − undeformed; delta vertices are the
  position difference; tangents follow the same difference form.
  Before recalculation, weld the normals' input by base position so
  seam duplicates recalculate to one normal — tangent recalculation is
  not welded. One frame at weight 100 is the standard authoring form.
- **Carrying shapes across topology changes.** Deltas are per-vertex
  data and are interpolated exactly like positions: a midpoint vertex
  takes the average of the endpoints' delta vertices, delta normals,
  and delta tangents, for every shape and frame. This is exact when
  the shape's own field is linear over the triangle, because the
  renderer interpolates shape deltas linearly too. Vertex deletion
  drops the deleted vertices' deltas through the same index map as
  every other channel.
- **Deriving shapes from an operator.** For a deformation operator L
  (a lattice, a fit, a sculpt), the shape that survives L is
  re-expressed per existing shape as `L(base + shape) − L(base)`, and
  a new shape authored through L is `L(base) − base`. Both are
  evaluated vertex by vertex with the same L; the base is the mesh
  with every shape weight at zero.
- **Reference state.** Any measurement or construction starts from the
  renderer baked with the target shape (and normally every shape) at
  weight 0. In build contexts the pass sets the generated shape's
  weight to 0 on the renderer it assigns.
- **Name handling.** A shape name is an identity: in a build pass, a
  target mesh that already has the name is a configuration error —
  report NonFatal and skip; in an editor tool it is a prompt, never a
  silent overwrite or a silent rename.

## Sample code

```csharp
// Frame construction from a deformed copy of the base mesh.
void AddShapeFrame(Mesh result, Mesh baseMesh, Mesh deformedMesh, string name)
{
    var deltaVertices = Subtract(deformedMesh.vertices, baseMesh.vertices);

    var weldedDeformed = WeldNormalsByPosition(deformedMesh, baseMesh.vertices);
    var weldedBase = WeldNormalsByPosition(baseMesh, baseMesh.vertices);
    weldedDeformed.RecalculateNormals();
    weldedBase.RecalculateNormals();
    var deltaNormals = Subtract(weldedDeformed.normals, weldedBase.normals);
    var deltaTangents = SubtractTangents(deformedMesh, baseMesh);

    result.AddBlendShapeFrame(name, 100f,
        deltaVertices, deltaNormals, deltaTangents);
}

// Carrying a shape across a midpoint split (per shape, per frame).
Vector3 ShapeDeltaAtMidpoint(Frame frame, int a, int b)
{
    return (frame.DeltaVertices[a] + frame.DeltaVertices[b]) * 0.5f;
    // identical form for DeltaNormals and DeltaTangents
}
```

## Merits

- Deltas compose linearly, so interpolation, operator re-expression,
  and frame arithmetic are the same operation everywhere; there is one
  rule to test.
- The recalculated-difference form for normal deltas matches what the
  renderer does with the shape at full weight, including at seams when
  welded.

## Demerits

- Normal deltas are a finite difference of recalculations, not a
  derivative; extreme deformations get plausible, not exact, normals.
- Storage is shapes × frames × vertices × three vectors; dense meshes
  with many shapes dominate a tool's memory and a build's time.
- A shape is bound to vertex order: any topology change that forgets
  one shape corrupts the correspondence for all of them, silently.

## NEVER

- Never rebuild a mesh without re-adding every shape and frame it
  carried.
- Never compute normal deltas from unwelded recalculation; seam
  vertices receive conflicting normals and the shape shades with a
  visible seam.
- Never measure or construct against a base whose shape weights are
  not zeroed first.
- Never overwrite an existing shape name silently, in a tool or in a
  build pass.
- Never carry positions through a topology change without carrying
  every shape's deltas by the same rule in the same pass.
