# Mesh editing on Unity (intermediate model)

## Problem

An editor tool that edits meshes — moving, adding, removing vertices,
rewriting weights or shapes — works against Unity Mesh objects whose
attribute sets vary per mesh, whose assets are shared between
renderers, and whose arrays come back as copies. Editing Mesh objects
directly per operation loses attributes, desynchronizes channels, and
makes undo and preview a per-operation problem.

## Method

Ingest the mesh once into an intermediate model, operate on the model,
and rebuild a Mesh from the model on demand — the MeshCreater form
used by MeshModifyTool:

- **Model.** Parallel lists per attribute: positions, normals,
  tangents, colours, UV0–7 (each by its channel dimension), bone
  weights; per-submesh triangle lists with their materials and
  transforms; bones and bindposes; and BlendShape data (per shape and
  frame, the delta triplets plus the frame weight).
- **Ingest.** A SkinnedMeshRenderer is read through BakeMesh so skinning
  is resolved into bindpose-space geometry (state the space and the
  scale flag; BakeMesh output is renderer-local). A MeshRenderer is
  read from its sharedMesh, with a unit weight to the renderer
  transform when a skinned result is needed.
- **Rebuild.** A fresh Mesh per rebuild: set the index format from the
  vertex count (UInt32 above 65,535 vertices), write every channel the
  model holds, re-add BlendShapes frame by frame, and recalculate
  normals or tangents only when the operation's contract says so —
  never implicitly.
- **Support structures** built from the model, shared by operations:
  a spatial hash for proximity queries, a neighbour dictionary from
  the triangle lists for adjacency walks, and weld-by-position
  grouping for seam vertices (positions equal within an epsilon are
  one logical vertex for smoothing and averaging).
- **Output.** The rebuilt mesh is saved as a `.mesh` asset, assigned
  by an NDMF pass, or held by the tool; the source asset is never the
  output.
- **Preview** without SceneView integration: a hidden camera rendering
  to a RenderTexture, with picking through a duplicate MeshCollider
  and Physics.RaycastAll's triangle index.

## Sample code

```csharp
// Ingest: resolve skinning into the model's bindpose-space lists.
void Ingest(SkinnedMeshRenderer renderer)
{
    var baked = new Mesh();
    renderer.BakeMesh(baked, true);
    var matrix = renderer.localToWorldMatrix; // or the stated target space
    for (int i = 0; i < baked.vertexCount; i++)
        _positions.Add(matrix.MultiplyPoint3x4(baked.vertices[i]));
    _normals.AddRange(baked.normals.Select(
        n => matrix.MultiplyVector(n).normalized));
    _boneWeights.AddRange(baked.boneWeights);
    for (int s = 0; s < baked.blendShapeCount; s++)
        _shapes.Add(ReadShapeFrames(baked, s));
    Object.DestroyImmediate(baked);
}

// Rebuild: a fresh Mesh carrying every channel the model holds.
Mesh Build()
{
    var mesh = new Mesh
    {
        indexFormat = _positions.Count > 65535
            ? IndexFormat.UInt32 : IndexFormat.UInt16,
    };
    mesh.SetVertices(_positions);
    mesh.SetNormals(_normals);
    mesh.SetBoneWeights(_boneWeights);
    for (int s = 0; s < _submeshes.Count; s++)
        mesh.SetTriangles(_submeshes[s], s);
    foreach (var shape in _shapes)
        foreach (var frame in shape.Frames)
            mesh.AddBlendShapeFrame(shape.Name, frame.Weight,
                frame.DeltaVertices, frame.DeltaNormals, frame.DeltaTangents);
    return mesh;
}
```

## Merits

- Every operation sees the whole attribute set, so an operation cannot
  silently drop a channel it does not use; carrying shapes and weights
  is the default, not a per-operation decision.
- Undo, preview, and save all work on one model with one rebuild path.
- The same model serves an interactive tool and a build-time pass.

## Demerits

- A full copy of the mesh in managed lists: memory and ingest time on
  dense meshes, and the model drifts from the source if the source is
  edited elsewhere while the tool is open.
- Parallel lists make index discipline the author's burden; a missed
  channel in one operation corrupts the rebuild, not the operation.
- Conventions accumulate in a long-lived model (a normal stored at one
  scale for one operation and another for the next); each field needs
  one stated convention.

## NEVER

- Never edit a sharedMesh in place; instantiate or rebuild first.
- Never drop an attribute channel because the current operation does
  not read it.
- Never guess the space of baked data; BakeMesh's space and scale flag
  are part of the ingest contract and are stated where ingest happens.
- Never recalculate normals or tangents as a side effect of an
  unrelated operation.
- Never let the rebuild choose the index format by habit; it follows
  the vertex count every time.
