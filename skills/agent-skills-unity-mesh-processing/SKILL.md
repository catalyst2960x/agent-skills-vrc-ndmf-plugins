---
name: agent-skills-unity-mesh-processing
description: "Mesh processing for Unity Editor tools and build-time plugins. Use when implementing or reviewing mesh deformation, subdivision, decimation, skin weight transfer, BlendShape editing, surface fitting, penetration correction, or geometric search on Unity meshes. One reference file per feature: the problem, the implementation method with sample code, merits and demerits, and NEVER rules."
---

# Unity Mesh Processing

Scope: Unity 2022 LTS, Built-in Render Pipeline, editor tools and NDMF
build-time processing for VRChat avatars. Nothing here is a runtime
technique; everything runs in the Editor, on meshes, before or during a
build.

Each reference file covers one feature in the same form: the problem the
feature solves, the implementation method, sample code, merits and
demerits, and the NEVER rules for that feature. Read the file for the
feature being built before designing it; the files are independent and
can be read in any order.

| File | Feature |
| --- | --- |
| `references/modifiers.md` | Build-time mesh modifiers: pass form and item/processor form |
| `references/subdivision.md` | Adaptive midpoint subdivision driven by a deformation field |
| `references/decimation.md` | Edge-collapse QEM simplification |
| `references/robust-weight-transfer.md` | Skin weight transfer by closest-point match and biharmonic inpainting |
| `references/bvh-search.md` | BVH over triangles: surface distance, raycast, inside test, closest point |
| `references/mesh-editing.md` | Mesh editing on Unity through an attribute-complete intermediate model |
| `references/vertex-editing.md` | Vertex editing: brushes, selection, and small topology edits |
| `references/blendshape-editing.md` | BlendShape creation and editing: delta frames, carrying shapes across topology changes |
| `references/surface-fitting.md` | Surface fitting (shrinkwrap): projection modes, offset shell, inside correction, fit-and-subdivide loop |
| `references/lattice-deformation.md` | Lattice deformation (free-form deformation) as a mesh and BlendShape operator |
| `references/gpu-field-evaluation.md` | GPU field evaluation: the CPU/GPU division, curve baking, mirrored kernels, parity, fallback |
| `references/smoothing.md` | Smoothing: uniform Laplacian, threshold-form boundary smoothing, region restriction, weld by position |
| `references/longest-edge-bisection.md` | Longest-edge bisection refinement: conforming closure, the angle bound, and the delta-field refinement form |
| `references/cage-deformation.md` | Cage-based deformation: mean value, harmonic, and Green coordinates against the lattice special case |
| `references/arap-deformation.md` | As-rigid-as-possible deformation: per-cell rotations against one factored cotangent Laplacian |
| `references/geodesic-distance.md` | Geodesic distance by the heat method: two prefactored sparse solves as a shared primitive |
| `references/deformation-transfer.md` | Deformation transfer: per-triangle gradients through a correspondence, and the RBF warp form |
| `references/bounded-biharmonic-weights.md` | Bounded biharmonic weights: the bounded QP over the biharmonic energy, and the intrinsic Delaunay Laplacian |
| `references/pose-space-deformation.md` | Pose space deformation: corrective shapes interpolated over pose space, in build-time generator form |
| `references/softness-deformation.md` | Softness deformation: volume balance, curvature continuity by corrective smoothing, surface spread, direction alignment, inserted-vertex tangential relaxation, slope-adaptive falloff evaluation |
| `references/penetration-correction.md` | Penetration correction: generalized winding number signed distance, vertex and face-sample detection, alternating smooth-and-reproject solve, normalized diagnostics, base-mesh write-back by inverse skinning |
| `references/caching-and-reuse.md` | Caching, hinting, and data reuse: content-hash result cache, source-side structure cache, hinted queries, warm starts, provable skips |
| `references/slope-adaptive-falloff.md` | Slope-adaptive falloff curve evaluation: cached table, slope-banded window averaging |
| `references/delta-post-processing.md` | Delta-field post-processing: the stated sequence from inward smoothing to magnitude clamp |
| `references/mesh-primitives.md` | Mesh helper primitives: world bake, spatial hash, neighbour dictionary, weld by position, bounds distance |
| `references/quality-measurement.md` | Quality measurement: penetration, smoothness, shape retention, computation time; screenshot verification by numeric pixel difference |

Cross-cutting principles, stated once here and not repeated per file:

- Source mesh assets are immutable. Every feature reads a source mesh and
  produces a new mesh; the caller assigns and registers the result.
- Attributes ride along. An operation that moves, adds, or removes
  vertices carries every attribute channel the mesh has — positions,
  normals, tangents, colours, UV0–7, bone weights, bindposes, and every
  BlendShape's deltas — or states explicitly why a channel is recomputed
  instead (normals after a position change).
