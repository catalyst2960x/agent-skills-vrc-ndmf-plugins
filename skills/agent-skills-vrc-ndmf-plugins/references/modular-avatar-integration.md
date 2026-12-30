# Modular Avatar Integration Reference

For products in dependency case 2, where Modular Avatar (MA) is a
requirement and not merely a merge target. Three distinct kinds of access
exist: emitting MA components for MA to process, cooperating with MA's
Reactive Components, and matching MA's editor preview. Modular Avatar
facts are those of the pinned version (SKILL.md, Sources).

## Emitting Modular Avatar components from code

A plugin whose output is expressed as MA components gains MA's processing
for free, at the price of the ordering contract: the components must exist
before the MA passes that consume them, so emission happens in Generating,
ordered BeforePlugin("nadena.dev.modular-avatar") (see Framework).

The implementation route this skill describes is the direct component
APIs: AddComponent<ModularAvatarMergeAnimator>() etc., setting the
serialized fields (animator, layerType, pathMode,
matchAvatarWriteDefaults, deleteAttachedAnimator on MergeAnimator). The
plugin owns every field, and Modular Avatar itself is the only dependency
involved.

What a complete code-driven emission sets, per component type:

- ModularAvatarParameters: one entry per parameter the product
  introduces — nameOrPrefix, the syncType (which also fixes the synced
  value type), localOnly and saved as designed, an explicit default
  value when the design needs one (what an entry without one falls
  back to: Writing parameters), and, when the design uses them,
  remapTo, the Animator Only and Prefix entry kinds, bitWidth,
  representation, the lerp duration with useCustomLerpDuration, and
  hasExplicitDefaultValue when the explicit default is 0 — without the
  flag a default of 0 is indistinguishable from no default, and a lerp
  duration set without useCustomLerpDuration has no effect. Leaving
  the settings at their defaults when the design needs non-default
  sync or persistence is a silent bug. Entry semantics: Expression
  Parameters and Expressions Menu (Writing parameters).
- ModularAvatarMergeAnimator: the generated controller, the target layer
  type, the path mode, relativePathRoot when the path mode is
  Relative, mergeAnimatorMode, layerPriority, and the
  write-defaults matching flag.
- ModularAvatarMenuItem: set the fields of its PortableControl,
  which is a PortableMenuControl (icon, control type — toggle,
  button, radial, and the other SDK menu control types —
  parameter, value, sub-menu, labels, and the sub-parameters a
  puppet binds); the display name is not a PortableControl field
  but the component's label. The MenuSource field (a
  SubmenuSource: child items or a menu asset; another object's
  children is the separate menuSource_otherObjectChildren
  field), the label (empty is meaningful: Writing menus), and the
  automatic-creation flags isSynced, isSaved, isDefault, and
  automaticValue (Writing menus, Automatic parameter creation). A
  toggle and a button over
  the same parameter differ only in the control type and value semantics,
  so build both from one description rather than duplicating the wiring.
- ModularAvatarMenuGroup: a container with no control of its
  own, and a targetObject naming where its items are installed;
  the ModularAvatarMenuItems on its child GameObjects are
  installed into the menu the group itself is installed into.
  It groups several generated controls under one GameObject
  without a submenu or a menu asset.

Reading MA state: prefer the framework surfaces over MA internals —
ParameterInfo (Parameters) for parameters, and the components
themselves for configuration. MA renames and reorganizes during its own
passes; anything read after MA has run must be resolved through the
BuildContext/ObjectRegistry, not through references captured earlier.

Bone correspondence across Modular Avatar: bone composition differs
before MA runs and after MA Bake. Match in this order: identical
Transform; hierarchy path from rootBone; trailing hierarchy
including the parent bone name, with any `$` suffix removed from
bone names; name alone only when unique on both sides. A clothing
bone that is the identical Transform of a body bone is never
matched to a different body bone.

Mesh-changing pass order: whether a later pass must see the
subdivided mesh decides the order. A subdivider runs before
Modular Avatar and BlendShape transfer so later passes see the
refined mesh; a shape generator that reads the merged armature
runs after Modular Avatar.

## Reactive Components

MA's reactive system turns declarative components into generated
animation at build time; its mesh-processing members are instead
evaluated into the mesh during the same processing (Manipulation
Techniques). For the per-target techniques (objects, blendshapes,
shader parameters) and the choice between emitting a reactive
component and generating the animation manually, see Manipulation
Techniques. The base type is `ReactiveComponent : AvatarTagComponent`
(Modular Avatar Runtime/ReactiveComponent.cs); the built-in concrete
components include ModularAvatarObjectToggle,
ModularAvatarShapeChanger, ModularAvatarMaterialSetter,
ModularAvatarMaterialSwap, ModularAvatarMeshCutter and
ModularAvatarReactiveMove.

The tracking that drives these components — a parameter that
follows an object's active state — is Modular Avatar's internal
service and not public. A plugin that needs the same input without
emitting reactive components provides its own tracking (Reactive
Tracking): its component is then a generator of its own animator
output, not a reactive component, and MA's reactive system neither
analyzes nor drives it.

Rules for a plugin working alongside or on top of them:

- If the effect a product wants is exactly what a reactive component
  expresses (toggle an object, change a shape key, swap a material), emit
  the reactive component instead of hand-building layers and clips. MA
  generates, optimizes and previews it; a hand-rolled equivalent duplicates
  all three and drifts from MA's behaviour.
- Do not hand-edit the animations MA generates from reactive components,
  and do not read a reactive component's state after MA's reactive passes
  have consumed it. Treat the components as inputs that exist up to MA's
  Transforming-phase processing.
- Parameter names a reactive component responds to are ordinary avatar
  parameters: the same ParameterInfo validation applies to them as to any
  condition parameter.

## Preview

Modular Avatar's preview is built on the Non-Destructive Modular Framework (NDMF) preview system (Preview): MA ships preview filters
for five of its Reactive Components (ObjectSwitcherPreview for Object
Toggle, ShapeChangerPreview, ReactiveMovePreview, MeshDeleterPreview,
and MaterialSetterPreview, under Editor/ReactiveObjects; Material Swap
and Mesh Cutter have no dedicated filter), registered with
PreviewingWith on its own passes, plus filters for Scale Adjuster,
Blendshape Sync, and Remove Vertex Color. An effect expressed as one
of those components is visible in the editor with no extra work
(Preview, The preview story decision).

The boundary of the inheritance: only what an MA component
expresses is previewed. A transformation the plugin's own pass
performs — a mesh rewrite, a bone change, a generated object —
has no MA filter and needs the plugin's own IRenderFilter or an
explicit no-preview decision. MA's Fit Preview Window and its
menu preview are editor surfaces for the author, not plugin
API, and nothing a plugin emits is previewed through them.

## Generating Modular Avatar components: consumer rules

- A ModularAvatarPlatformFilter the plugin generates in
  Generating or later is silently ignored. MA's
  PlatformFilterPass runs first in Resolving, so a filter
  emitted after that point is never evaluated and the object
  it was meant to remove stays; only a filter emitted in
  Resolving, ordered before MA, is evaluated. Platform-
  dependent removal is done by the plugin's own pass reading
  BuildContext.PlatformProvider (Framework, Platform declaration).
- Every field of a generated MA component is set explicitly.
  AddComponent applies the field initializers; a component
  created in the Inspector can carry different values where the
  editor or a Reset method supplies them, and the difference is
  invisible in code review. A field left at its initializer
  because the design wants the Inspector default is a silent
  defect; the PortableControl of a generated Menu Item is the
  standing example.
- A generated Menu Item that creates its parameter
  automatically declares the parameter's initial value on the
  declaration side: isDefault on the Menu Item fixes the value
  the parameter starts at — the item's own value, or the value
  automaticValue allocates when that is set. When several items
  share the parameter, the allocator takes the first isDefault
  item without automaticValue in hierarchy order; marking more
  than one isDefault does not make the last one win. A non-zero
  default declared on a ModularAvatarParameters entry for the
  same parameter takes precedence over the Menu Item's; a
  declared default of 0 does not override a manual isDefault,
  and for an MA-generated declaration the menu-derived default
  updates the existing declaration instead. Setting only the menu
  control's value changes what selecting the item writes, not
  what the avatar starts with, and the avatar then starts in
  the opposite state from the one the menu shows. This applies
  to the automatically created parameter; a parameter that
  already exists keeps its own default.
- A prefab shipped with the product carries MA version tags
  (MA 1.18.0 and later): the version that last updated the
  prefab and the minimum MA version it requires, recorded on
  its AvatarTagComponents. A prefab authored against a newer
  MA than the product's declared range warns on import in an
  older project. Author shipped prefabs with the oldest MA in
  the declared range, never with a prerelease, and after
  deliberately re-authoring one, refresh the tags through MA's
  Reset version information rather than editing them by hand.
- The width of a parameter a generated Menu Item creates
  automatically is decided by MA, not by the generator: with
  VRChat SDK 3.11.0-beta.1 or later, for an Int parameter the
  allocator starts from the minimum bit width and widens only
  until the largest value any item writes fits; on earlier SDK
  versions an automatically created Int is always 8 bits.
  A generator that needs a specific width declares the
  parameter on a ModularAvatarParameters entry instead of
  relying on automatic creation; a width assumed from the
  number of menu choices, rather than from the values written,
  under-allocates when the values are sparse.
- Reference fields on MA components are AvatarObjectReference,
  not a direct Transform reference: the value carries a
  referencePath relative to the avatar root and a serialized
  targetObject. Construct it from the target GameObject after
  the target is parented under the avatar root, so the path is
  computed from the final hierarchy; constructing it before
  parenting leaves referencePath null, and later parenting does
  not repair it. A set path alone resolves by path lookup; an
  empty path resolves to nothing, with no error at generation
  time.
- Several MA components carry DisallowMultipleComponent. Generating a
  second one on the same GameObject makes AddComponent return null,
  and code that does not check the return value silently emits
  nothing. Before generating, check for an existing component of the
  type and either reuse it or place the generated one on its own
  object; which types carry the attribute is read from the MA source
  at generation time.
- The final name of an internal parameter, and of a parameter
  MA renames automatically, is derived from the hierarchy path
  of the declaring object: the name gains a hash of that path.
  Generated animation and
  generated code never assume the final name; they reference
  the parameter through the declaring component, or declare
  the parameter explicitly with a name the generator owns.
- Which fields differ between the AddComponent and Inspector forms is
  found per component type, by measurement, not by a table kept here:
  create the component once in the Inspector and once with
  AddComponent, and diff the serialized fields. Field initializers run
  in both cases; values an editor or a Reset method supplies run only
  in the Inspector case, which is where the difference comes from. The
  diff does not narrow the rule above: every field is set explicitly,
  because the set of differing fields changes with the MA version, and
  code that sets only the fields a past diff found differing breaks on
  that change.
