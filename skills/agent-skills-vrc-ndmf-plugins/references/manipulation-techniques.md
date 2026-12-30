# Manipulation Techniques Reference

How a plugin makes an avatar change at runtime — objects appearing and
moving, blendshape weights, and shader (material) property values — plus
the static build-time variant. Runtime change is always parameter-driven
and must be generated: there is no runtime code. Two generation routes
exist, and they compose per property, not per product:

- **Reactive route (dependency case 2).** Emit a Modular Avatar (MA)
  Reactive Component describing the desired end state; MA compiles
  reactive components into animation during its Transforming passes,
  arbitrating when several components touch the same property — except
  its mesh-processing members (ModularAvatarMeshCutter;
  ModularAvatarShapeChanger with change type Delete), which MA
  evaluates during the same processing and bakes into the mesh: they
  do not switch at runtime. A reactive component applies its effect
  while it is active — activation follows the active state of the
  GameObject it sits on, as driven by menus and animations; for the
  mesh-processing members, the state resolved at build and in preview
  is what is baked in — and every reactive component carries an
  Inverted option that flips that. The base class is not publicly
  extensible (Modular Avatar Integration), so the built-in components
  below are the vocabulary.
- **Manual route (both cases).** Generate AnimationClips holding the
  property bindings below, and drive them with the layer/state pattern
  or a Direct Blend Tree layer (Animator Generation) — blend trees
  also carry the discrete values there. A manually generated layer's
  conditions can also follow a GameObject's active state, through a
  tracked proxy parameter (Reactive Tracking). A layer that follows
  activation this way remains the manual route: the controller is one
  the plugin generated itself. The
  plugin owns arbitration: two layers animating the same property fight,
  and layer order decides the winner.

Static manipulation is the third option for changes that do not need a
parameter. It has two shapes: the plugin's own directive component,
whose settings its pass applies to the build-time clone (P-19) — the
pass edits the clone directly (activate, reparent, delete, replace
materials, edit assets) — and, in dependency case 2, an existing
Modular Avatar directive component the plugin emits and configures
(ModularAvatarBoneProxy, ModularAvatarMeshSettings,
ModularAvatarScaleAdjuster), whose transformation Modular Avatar's
own passes apply. Either way the result is fixed at build time and
nothing switches at runtime. A directive component's design states
its scope and nesting rule: which objects an instance affects (its
own object, its descendants, or what its ancestors carry), and when
instances nest, which one wins (nearest ancestor, a cascade, or
nesting rejected). A design without a nesting rule is incomplete.

## Direct editing and the framework surface

Editing mesh data (vertices, normals, UVs, blend shape frames, bone
weights and bind poses), texture pixels, or a cloned material's values
has no Non-Destructive Modular Framework (NDMF) or Modular Avatar API.
The framework surface for such work is the two NDMF services and the
Modular Avatar components named here; the data editing itself is Unity
API work on the cloned asset.

- NDMF: register the replacement with ObjectRegistry and persist
  created assets through the build's asset saver (Framework;
  Converting shared assets in a pass). Nothing in NDMF reads or
  writes mesh, texture, or material data.
- Modular Avatar's manipulation components are the case 2 route.
  ModularAvatarMeshCutter removes the vertices its built-in filters
  select (by axis, bone, mask texture, blend shape, or UV tile)
  during reactive processing; the filtering internals are internal
  to Modular Avatar, so a plugin emits the component and does not
  register filters of its own. ModularAvatarBoneProxy retargets the
  bone a binding follows. ModularAvatarMeshSettings sets a mesh's
  root bone and bounds. Material changes use the material reactive
  components (Modular Avatar Integration).

## Converting shared assets in a pass

P-18 in the Procedure Index runs this section, with Direct editing
and the framework surface above, as a procedure.

The recurring shape of a conversion pass (a material swap is the
common case). The author's asset is never edited: it is cloned
first. An asset the build itself generated is temporary and may be
edited in place instead of cloned; the framework's
IsTemporaryAsset check distinguishes the two.

- Collect every distinct original across BOTH live references
  (renderer materials, component fields) and animation curves, in one
  de-duplicating cache keyed by the original object, so the same
  original always maps to the same clone. Then clone, change the
  clone, and rewrite every reference through that one mapping;
  register each replacement with the ObjectRegistry when another
  pass may already hold the original (P-18).
  Rewriting only the live values leaves the animated overrides
  pointing at the original, and the avatar snaps back the first time
  such an animation plays.
- The animation side goes through the animator-services layer:
  activate AnimatorServicesContext ([DependsOnContext] on the pass,
  or ActivateExtensionContextRecursive when a context is built by
  hand) and use AnimationIndex.RewriteObjectCurves with the same
  mapping for object-reference curves. Numeric properties are float
  curves, which RewriteObjectCurves does not touch; a value the pass
  forces that a float curve also drives needs the curve neutralized
  through VirtualClip, or the animator keeps overriding it.
- A clone of a Material Variant is still a variant: changes the
  variant system locks (such as the shader) are silently ignored on
  it. Clear the clone's parent first, which bakes its resolved
  values into a standalone material, then change it.
- Assigning Material.shader resets the material's renderQueue to
  the new shader's default; copying the material carries the queue
  over — the reset happens at the assignment, not at the copy.
  Code that reassigns a shader and must keep a customized queue
  reads the queue before the assignment and writes it back after
  it. When the queue is the source shader's own default there is
  nothing to restore: writing the read value back would pin it as
  an explicit override on the new shader.
- Never round-trip a property through a getter that resolves several
  underlying states into one value in order to "preserve" it across
  a change (Material.renderQueue is the standard example): the
  resolved value comes back as an explicit override and silently
  replaces what the new configuration would have chosen. The copy
  constructor already carries the real override state, including
  "no override".

## Objects

| Technique | Binding / component | Notes |
| --- | --- | --- |
| Toggle active state | Reactive: ModularAvatarObjectToggle, one entry per object with its desired active state. Manual: a float curve on the GameObject, property `m_IsActive` | Define the property in every state of the controlling layer; a state that does not animate it inherits whatever another layer last set |
| Enable/disable a component | Manual: a float curve on the component's object, type = the component type, property `m_Enabled` | Works for renderers, lights, constraints, audio sources; the component keeps existing, only its enabled flag moves |
| Move an object | Reactive: ModularAvatarReactiveMove | While active, moves the object under a target parent with a position offset; combine with ObjectToggle patterns rather than animating transforms by hand |
| Scale compensation | ModularAvatarScaleAdjuster (not reactive) | Bakes a scale correction at build time; a static manipulation, listed here because authors reach for it alongside toggles |
| Remove geometry | Reactive: ModularAvatarMeshCutter | Build-time mesh processing while active, not an animation |

## BlendShapes

| Technique | Binding / component | Notes |
| --- | --- | --- |
| Set a weight while active | Reactive: ModularAvatarShapeChanger, one entry per shape (renderer, shape name, change type Set, target value). Manual: a float curve on the SkinnedMeshRenderer, property `blendShape.<ShapeName>` | Weights run 0..100, not 0..1 — the most common unit mistake in generated clips. The component also carries a Threshold used when the controlling value is analog |
| Delete a shape while active | ShapeChanger with change type Delete | Build-time mesh processing: the shape is removed from the mesh, not animated to zero |
| Mirror another mesh's shape | ModularAvatarBlendshapeSync: a reference mesh + shape name bound to a local shape, with an optional remap curve | For outfits and add-ons that must follow the base body's expressions; MA evaluates the binding during the build |

Shape names are per-mesh: the same name on a different renderer is a
different binding, and a name that does not exist on the target mesh
generates a curve that silently does nothing. Validate names against the
target mesh's actual blendshape list during the pass and report misses
through ErrorReport.

## Shader parameters (material properties)

A shader parameter is animated through the renderer that uses the
material, never through the material asset itself:

| Technique | Binding / component | Notes |
| --- | --- | --- |
| Animate a float/color/vector property | Manual: a curve on the renderer's path, type = the renderer's type, property name `material.<PropertyName>`; colors and vectors animate per component (`material.<PropertyName>.r`, `.g`, `.b`, `.a`) | The property name must match the shader's declared property exactly, including the leading underscore. Driven by a state (on/off values) or by a blend tree over a float parameter for continuous control — the pattern menu generators use for radial-driven shader values |
| Set a material while active | Reactive: ModularAvatarMaterialSetter, one entry per object (object, material slot index, material) | Slot-level replacement; the rest of the renderer's materials are untouched |
| Swap materials while active | Reactive: ModularAvatarMaterialSwap, a root object plus from→to material pairs | Every occurrence of the From material under the root is replaced |

The shader side has its own requirements. The property must be
declared in the shader's Properties: a name with no declaration cannot
be bound. A tool that enumerates a shader's properties (ShaderUtil)
works from the ShaderPropertyType set — Color, Vector, Float, Range,
TexEnv, Int: the texture member is TexEnv, and an integer property is
Int. A `[HideInInspector]` property can be driven — visibility and
driving are unrelated — and the general form hides properties that
only tools and clips touch. When a property is not driven, its value
is the one stored in the material (or the Properties default if none
is stored). A texture's transform is driven through the components of
`material.<texture name>_ST`: `.x` and `.y` are the scale, `.z` and
`.w` the offset. Swapping the texture itself is an object-reference
curve on `material.<name>`, not float curves: it replaces the
reference rather than interpolating a value.

A driven value is not written into the material object: it is
applied through the renderer's property block, so a readback of
a driven value reads the renderer's property block
(GetPropertyBlock), never the material. Sampling a clip in Edit
mode (AnimationClip.SampleAnimation) does not apply material
curves, so it cannot be used to tell whether a material binding
is present.

The binding is per renderer, but a plain property's value is per
material: two renderers sharing the material show the same value.
Per-renderer values need the shader to read the property as an
instanced property — the name declared in Properties and also in
an instancing buffer (`UNITY_DEFINE_INSTANCED_PROP`), read
through `UNITY_ACCESS_INSTANCED_PROP`, with the shader compiled
for instancing (`multi_compile_instancing`). The clip binding is
unchanged; the values separate per renderer because of how the
shader reads them.

Two conditions decide whether a generated material animation works at
all. First, the animated material must be the avatar's own: if the
same material asset is shared with other objects or other avatars, the
animation still binds per renderer, but build-time material processing
by other plugins may clone it — resolve the material through the
ObjectRegistry at generation time rather than caching the asset.
Second, nothing about a shader parameter is synced by itself: sync is
inherited from the animator parameter driving the state or blend tree,
so the driving parameter's declaration (Expression Parameters and
Expressions Menu) is part of the design.

Modular Avatar has no general-purpose reactive component for arbitrary
shader properties in the pinned version; continuous shader control is
manual-route work. What the reactive route covers is material set and
swap, above.

## Textures generated or read in a pass

A pass that generates a texture writes pixels into a new
Texture2D and calls `Apply()` before anything samples it:
without Apply the GPU copy is stale and the rendered result
shows the texture's previous contents, with no error. The
mipmap form of Apply decides whether the generated texture has
mipmaps; a texture sampled at distance without them shimmers,
and generating them for a texture only ever sampled at full
resolution wastes the memory. The final Apply takes
`Apply(updateMipmaps, makeNoLongerReadable)`; the second
argument releases the CPU copy when nothing reads the pixels
again, and setting it before a later read in the same pass
makes that read fail.

Reading an existing texture's pixels requires it to be
readable. A non-readable texture read directly returns nothing
useful; the route is a GPU copy — blit it into a RenderTexture
and read that back. The RenderTexture's colour space must
match the source texture's: a mismatch converts the values
during the copy, so the pixels read back are not the pixels
stored, and writing them into a generated texture shifts every
colour with no error anywhere. The same match applies in
reverse when a generated texture is written from read-back
data.

Never change `TextureImporter.isReadable` inside a pass to
make a texture readable. The importer setting belongs to the
author's asset: flipping it reimports the asset, persists the
change into the author's project, and races the asset-editing
scope the build is running under (Framework, Manual Bake and
serialization). ## Choosing per property

Decide per manipulated property, and record the choice: reactive when a
built-in component expresses the end state exactly (toggle, shape set,
material set/swap), because MA then owns arbitration, preview, and the
generated layers; manual when the value is continuous (a dial sweeping a
blendshape weight or a shader float), when the target is a component's
enabled flag, or in dependency case 1 where reactive components do not
exist. Mixing routes on the same property double-drives it — the manual
layer and MA's generated layer both write it, and the result depends on
layer order, which neither side documents as a contract.
