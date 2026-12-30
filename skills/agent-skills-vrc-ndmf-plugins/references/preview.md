# Preview Reference

NDMF (Non-Destructive Modular Framework) runs a preview system in
the editor, separate from the build pipeline (namespace
nadena.dev.ndmf.preview), that renders avatar effects without a
build. Which Modular Avatar (MA) components ship preview
filters of their own, and what expressing an effect as an MA
Reactive Component inherits, is Modular Avatar Integration
(Preview). The procedure is P-21.

## The preview story decision

Decide the preview story for every visible effect a product
generates (SKILL.md, Design Decisions). In order of preference:
express the effect as an MA Reactive Component and inherit MA's
preview; implement an IRenderFilter for the product's component;
or state explicitly that the product has no preview. "No preview"
is a legitimate choice for non-visual output (audio, parameter
driving), but it must be stated.

## The filter contract

- A preview is an `IRenderFilter`, registered on a pass with
  `PreviewingWith(...)` in Configure. Each filter instance may
  be registered only once, and one instance serves every
  avatar; per-avatar state belongs in the node, not in fields
  on the filter.
- `GetTargetGroups(ComputeContext)` returns the RenderGroups
  (sets of renderers processed together) it wants to affect.
  `Instantiate(group, proxyPairs, context)` returns a
  `Task<IRenderFilterNode>`; the node applies the visual change
  to proxy renderers. `IsEnabled(ComputeContext)` gates the
  filter as a whole. Set `CanEnableRenderers` when the filter
  may enable otherwise disabled renderers, and
  `StrictRenderGroup` when the pipeline must not remove
  disabled renderers from a multi-renderer group.
- Instantiate may change only the mesh, materials, and
  textures of the proxies it is given, creating new instances
  of each; other renderer properties are changed in OnFrame.
  The node's `Refresh(proxyPairs, context, updatedAspects)`
  returns a `Task<IRenderFilterNode>` recreating the node for
  new proxies; returning null asks the pipeline to instantiate
  a fresh node from the filter, and returning the node itself
  keeps it. Refresh must not destroy the original node, and
  resources shared between old and new nodes are released only
  when both are destroyed. The node reports what it changed
  through `WhatChanged` (RenderAspects), which downstream
  nodes use to decide whether to update. Everything the node
  created is destroyed in its `Dispose`.
- Preview code runs outside the build, repeatedly, on the live scene: it
changes only the proxy renderers and materials it is given, never the
author's objects.
- Filters run in the order of the passes they are registered
  on, across phases: a filter registered on a Generating pass
  runs before Modular Avatar's Transforming preview filters
  (the Reactive Component filters among them), and a filter
  registered on a Transforming pass ordered after MA runs
  after them. The registration pass is chosen by what the
  preview must compose with, not by where the build pass
  happens to sit. A preview of the product's own generated
  effect, as generated, registers with the generating pass. A
  preview that must show the effect as it stands after MA's
  reactive components have applied — a shape change or a
  material swap on the same renderer — registers on a pass
  ordered after MA in Transforming; where the product has no
  such pass, that ordering is a pass of its own.

## Silent failures

Each of these produces a preview that does nothing, or the
wrong thing, while raising no error in the product's own code:

- The proxy renderer is re-copied from the original every frame
  before the filter chain runs, so a material assigned only in
  Instantiate or Refresh is reverted on the next frame. A filter
  that swaps materials re-applies the already-computed material
  references in the node's OnFrame; creating material instances
  there is what the OnFrame guidance prohibits, not
  re-assignment. From NDMF 1.14.2 the reset is a full serialized
  copy of the renderer state, so every property the filter
  changes is re-applied per frame, not only materials.
- GetTargetGroups must return only MeshRenderer and
  SkinnedMeshRenderer. If even one returned renderer is a type
  the proxy system cannot replace (ParticleSystemRenderer,
  TrailRenderer, LineRenderer, ...), NDMF discards ALL of the
  filter's groups, for every avatar, with only a console error.
  Filter the renderer list by type before grouping.
- The same renderer returned in two groups discards all of
  the filter's groups, like an unsupported renderer type.
  Grouping partitions the renderers; a renderer matched by two
  rules is assigned to one group by an explicit priority, not
  returned twice.
- An empty RenderGroup breaks the preview before NDMF 1.15.4.
  Return no group for a target with nothing to render; that
  form is correct on every version.
- From NDMF 1.15.0, an exception thrown from GetTargetGroups,
  Instantiate, or Refresh is captured by the pipeline and reported,
  and the filter's preview is absent rather than the pipeline
  breaking. IsEnabled, OnFrame, and OnFrameGroup are not captured that
  way; an exception there is the filter's own failure to handle. A
  missing preview with a console entry naming the filter is the
  captured case.

## Reactivity

- Reactivity is registered only by queries made through the
  ComputeContext (GetAvatarRoots, GetComponent(s)InChildren,
  Observe). From NDMF 1.15.0 the component queries register
  only what the context actually observed, so a component
  found by a wider query and then read directly is not
  tracked. A lookup done with a plain Unity API inside
  GetTargetGroups is invisible to the pipeline, so later edits
  never recompute the preview. This includes finding the
  filter's own settings component: locate it through the
  context, because the avatar-root list itself does not change
  when a component is added to an existing root.
- Observe is a ComputeContext extension method, called as
  `context.Observe(obj)`. That form registers the object; invalidation
  follows changes recorded in the Undo system, and a change that is
  not recorded does not invalidate. `context.Observe(obj, extract)`
  also re-evaluates the extracted value every frame and invalidates
  when it changes — except for a GameObject, whose extract is not
  re-evaluated per frame; a value read from a GameObject that changes
  without an Undo record is observed through a component or plain data
  instead. Comparison uses the default equality comparer, or a compare
  function passed as the third argument. Choose by how the observed
  value actually changes: a serialized field edited in the Inspector
  is the first form; a value written by other editor code is the
  second. A value the plugin itself publishes for other computations
  is observed through `context.Observe(publishedValue)`, with the same
  extract and compare forms.
- When the extracted value is plain data rather than a Unity
  object — a SerializeReference tree or another data class
  returned by the extract function — invalidation works from
  compared values: the extract returns a snapshot whose
  equality is exact (value equality, or a compare function
  that decides it), or an edit that leaves the compared value
  equal registers as no change and the preview goes stale.
  Returning the live mutable object defeats the comparison,
  because the stored previous value mutates with it.
- A filter whose node clones from source assets observes every
  input of the clone — the target renderers and the source
  material in each of their slots, not only its own component
  and the assets it generated — or an edit to a source material,
  or a material swapped into a slot, leaves the stale clone in
  place. Where a change can reach a source without an observed
  event, key the clone on a fingerprint of its inputs: the
  source's identity and a snapshot of its serialized properties.

## Shadow bones

A filter that changes bones — moving, scaling, or replacing
them — cannot write the author's Transforms, and the proxy
renderers initially share the author's bones. Shadow bones
(NDMF 1.15.0 and later; there is no equivalent before it) give
the filter its own bone Transforms through
`PreviewContext.Instance.ShadowBoneManager`, available only
while a preview pipeline is executing:

- `GetBone(bone)` returns the shadow Transform for a bone,
  shadowing its ancestors as well so the shadow hierarchy
  composes; descendants are not shadowed until requested.
  Request every descendant the effect touches explicitly.
- `ReplaceBone(originalRenderer, original, replacement)`
  substitutes a replacement Transform for one bone of one
  renderer. It may be called only from Instantiate or Refresh,
  and the request must be made again on every Refresh: a node
  that requests once and reuses itself loses the replacement
  when the pipeline rebuilds.
- Pose is written as an absolute Transform state every frame in
  OnFrame or OnFrameGroup, never accumulated onto the previous
  frame's shadow state, because the pipeline resets proxies
  between frames. A relative adjustment is computed from the
  original bone's current state each frame.
- Requesting a shadow also replaces exact matching references
  in renderer proxies — skinned bones and root bone, probe
  anchor, and proxy parent — but only references that were
  present in the original hierarchy. A bone reference the
  filter itself assigned, or changed after that point, is not
  replaced; assign such references from the shadows directly.
- Never destroy or reparent a shadow Transform; the pipeline
  owns its lifetime.

Recipes: shadow a subtree root and pose it to move the subtree; shadow
one bone to move only its weighted vertices; compute a shadow's world
pose from another Transform each frame to snap the bone to it.

## Sharing code with the build

- ObjectRegistry is available in preview only inside
  Instantiate and Refresh, where its scope is active; identity
  resolution written against it is shared within those calls,
  and code that runs in OnFrame or GetTargetGroups does not
  rely on it.
- There is no AssetSaver equivalent in preview: nothing a filter creates
is persisted, so asset-saving steps stay on the build side.
- Do not call ErrorReport from preview. A configuration problem is
  reported by the build; the preview shows the closest renderable
  state or nothing.
- The shared form is a conversion core that takes plain inputs
  and returns plain outputs, called by the pass with
  BuildContext-derived inputs and by the filter with
  context-observed inputs. A core that takes BuildContext
  cannot be called from preview at all.

## Testing a preview

Preview tests drive the filter through a ComputeContext in
EditMode and assert on the node output. Two conditions decide
whether the test means anything: `PropCacheDebug.
InvalidateAllCaches()` runs before the case, so a cached
computation from an earlier case cannot answer for this one;
and the case covers the per-frame behaviour — OnFrame
re-application after a proxy reset, and exclusion of
unsupported renderer types from the target groups — because
those are the failures a single Instantiate assertion cannot
see.
