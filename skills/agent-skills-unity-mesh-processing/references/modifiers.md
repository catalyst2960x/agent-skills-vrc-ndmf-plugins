# Build-time mesh modifiers

## Problem

Mesh transformations — deformation, weight rewriting, fitting — must be
applied non-destructively and composably: the source assets stay
untouched, several independent features can target the same avatar in a
declared order, a bad configuration degrades to a report instead of a
failed build, and what the user previews is what the build produces.

## Method

Two established forms.

**Pass form.** An NDMF pass (Transforming for deformation and weights,
Optimizing for simplification) finds its components on the avatar,
validates each, computes a new mesh per target renderer, assigns it,
registers the replacement with ObjectRegistry so later passes and
animator binding resolution see the new mesh, reports problems through
ErrorReport, and destroys the components whether it succeeded or not.
Preview is an IRenderFilter whose node runs the same computation and
applies the result to proxy renderers.

**Item/processor form** (the BoneWeightModifier form). A component
holds a small set of component-level references (one bone, one renderer)
and a SerializeReference list of items. Each item kind is a triplet: a
data class, a processor, and an inspector drawer. The processor's
`Prepare` precomputes whatever the item needs (tables, spatial
structures); its `Process` answers per vertex. A per-renderer processor
collects the items of every component on that renderer, applies them in
a defined blend order (sequential Lerp per bone), then normalizes and
guarantees a fallback bone. Bones a component names but the mesh lacks
are appended with computed bindposes.

Severity follows the standing NDMF policy: absence is Information,
set-but-invalid input or contention is NonFatal, Error has no cases; a
component that cannot run is skipped, never fatal.

## Sample code

```csharp
// Pass form: one component, one generated mesh.
foreach (var component in context.AvatarRootObject
             .GetComponentsInChildren<MyComponent>(true))
{
    if (component.Target == null || component.Target.sharedMesh == null)
    {
        PluginReports.Info(component, "Target is not set; skipped.");
        continue;
    }
    try
    {
        var generated = BuildMesh(component);      // new Mesh, source untouched
        ObjectRegistry.RegisterReplacedObject(
            component.Target.sharedMesh, generated);
        component.Target.sharedMesh = generated;
    }
    catch (Exception e)
    {
        PluginReports.Warn(component, "Build failed; skipped.", e);
    }
    Object.DestroyImmediate(component);
}
```

```csharp
// Item/processor form: Prepare computes once, Process answers per vertex.
internal sealed class TransferProcessor : BoneWeightProcessor<TransferItem>
{
    float[] _table; // per-vertex influence of the component's bone

    public override void Prepare(Context context)
    {
        _table = WeightTransfer.Compute(context, Weight.Source, Weight.Mode);
    }

    public override void Process(Context context, int index, ref BoneWeight1 result)
    {
        result = BoneWeight1.FromWeight(_table[index] * Weight.Strength);
    }
}
```

When several components on one renderer use the same expensive item,
cache the prepared table across components, keyed by everything the
computation reads (target, source, mode, settings). Without the cache
the cost multiplies by the number of components. The key is a content
hash over every channel read — positions, normals, tangents, UVs,
bone weights, BlendShape deltas — combined from per-channel and
per-shape sub-hashes so unchanged parts are not rehashed; source-side
structures (BVH, distance field, correspondence) are cached per
source state and shared across components (see the caching file).

## Merits

- Source assets are never mutated; removing the component restores the
  original avatar exactly.
- Composition order is explicit: pass phase and sequence against other
  plugins, item order inside a component.
- Preview and build share one computation, so preview drift is a bug in
  the cache key, not a second implementation.

## Demerits

- Generated meshes cost build time and are stored in the built avatar;
  nothing is shared between two components that generate the same mesh
  unless the product deduplicates.
- The pass sees the avatar at its phase only; a modifier that must read
  another plugin's output has to declare that ordering, and a modifier
  whose input another plugin replaces must read through the registry.
- Preview caching is the author's responsibility: every input the
  computation reads belongs in the cache key or under observation.

## NEVER

- Never mutate a source mesh asset in place; always generate and assign
  a new mesh.
- Never let a per-component problem abort the build; report it at the
  standing severity and skip the component.
- Never implement preview as a separate, cheaper approximation of the
  build computation.
- Never hold build state in statics that survive across builds; state
  lives in the build context.
- Never leave the modifier component on the built avatar.
