# Parameters Reference

The VRChat avatar parameter set as a plugin sees it at build time: how
the parameters declared by every source are aggregated into one view,
and the conversions between the representations of a parameter. Defect
reporting is Error Reporting; the edit-time side is Expression
Parameter Input.

## Getting the build-time parameter set

- Parameters are a Non-Destructive Modular Framework (NDMF) service:
  `ParameterInfo.ForContext(ctx)` (type in `nadena.dev.ndmf`,
  Editor/VRChat/ParameterIntrospection), then
  `GetParametersForObject(avatarRoot)` returns the ProvidedParameters
  that all plugins have declared for the avatar so far.
- Index them by the pair of `Namespace` and `EffectiveName` — the name
  after any renaming earlier passes applied. EffectiveName alone is
  not a unique key: a PhysBones-prefix entry and an Animator entry can
  carry the same name, and collapsing them lets the typeless prefix
  cover the typed entry. Where a name is looked up for type
  resolution, the Animator namespace entry is the one that answers; a
  PhysBones-prefix entry of the same name contributes only its derived
  parameters, never a type for the name itself. If a pair appears more
  than once, keep the first entry: later declarations of the pair
  merge their sync shape into it (WantSynced ORs, IsAnimatorOnly and
  IsHidden AND, the first non-null default stands) rather than
  replacing it. A derived name from SubParameters() expansion
  colliding with an explicitly declared parameter of the same name is
  the same case: whichever the aggregation met first stands, so a
  product does not declare a name inside another component's derived
  family and expect its own type to win. This governs the index used
  for type resolution; a plugin's own generated name colliding with an
  entry of a different type is a separate case (Expression Parameters
  and Expressions Menu, dependency case 1).
- The set holds declared parameters only. VRChat's built-in parameters
  (IsLocal, GestureLeft, IsAnimatorEnabled, and the rest of the platform
  catalogue) are supplied by VRChat at runtime; no provider declares them,
  so they never appear here. Generated output that uses them follows
  Animator Generation (Built-in parameters in generated output).
- Expand the returned entries through `ProvidedParameter.SubParameters()`
  when indexing. An entry in the PhysBones prefix namespace stands for
  the five derived parameters (_IsGrabbed, _IsPosed, _Angle,
  _Stretch, _Squish), and only the expansion carries their names
  and types; the prefix entry itself reports no type. The
  expansion is built from `OriginalName`, so under a renamed
  prefix the derived names keep the pre-rename form unless the
  rename is re-applied to each suffix. SubParameters() decides
  by namespace alone, and a Raycast provider also declares in
  the PhysBones prefix namespace, so expanding a Raycast entry
  through it yields the five PhysBone names, which do not
  exist, and misses the Raycast derived parameters (_Hit,
  _Ratio, _Distance; VRChat Avatar Platform, Raycast). The
  indexer therefore discriminates by the entry's source: an
  entry whose source component is a VRC Raycast is indexed by
  its three derived names from the platform definition, and
  only a PhysBone source is expanded through SubParameters().
- The set is a type source, not a gate: a name absent from it is not
  thereby defective, and no report follows from absence.
- A ProvidedParameter carries its type (`ParameterType`, an
  AnimatorControllerParameterType?). Registering it on a generated
  controller takes an AnimatorControllerParameter built from that name
  and type, with the default carried over explicitly: DefaultValue
  lands in defaultBool, defaultInt, or defaultFloat by type, and a
  conversion that copies only name and type silently resets the
  controller-side default to zero. Construct it directly, in both
  dependency cases. Neither framework provides this conversion, and no
  conversion library is a dependency in either case.
- Which names a component needs: every parameter named by its conditions
  (and pre-conditions when enabled), plus the parameters the product
  defines for its own features. Collect them deduplicated, skipping empty
  names, and register each defined one on the generated controller once.
- A name the plugin's own generated logic reads to drive its
  behaviour — a selector the author names, for example — is a
  stronger dependency than a name a condition references. Where
  the platform defines what happens when the name is not defined
  (a selection falls back to a fixed choice), the design decides
  one of two: the plugin guarantees the definition, declaring the
  name itself with the type and default its logic assumes and
  reusing an existing definition of that name; or the requirement
  and the fallback behaviour are stated as the product's intended
  behaviour. Silent degradation is a defect, not a third option.

## Declaring parameters

A plugin declares the parameters it introduces through an
IParameterProvider, so ParameterInfo can aggregate them with
every other source's. Declaration is introspection only: it
does not add the parameter to the Expression Parameters asset,
which remains the writing side's work (Expression Parameters
and Expressions Menu, Writing parameters).

- The provider is discovered by shape: a public constructor
  taking the source component, on a type implementing
  IParameterProvider for that component type. A provider
  without that constructor is never instantiated and its
  parameters are invisible to ParameterInfo, with no error.
- Renaming reaches a declaration through RemapParameters, not through
  the declared names: GetSuppliedParameters declares the original
  names and does not consider renames, and a provider that scopes a
  rename — its own subtree's parameters exposed under different names
  outside it — implements RemapParameters to add its mappings to the
  map it is handed, which already carries the mappings effective at
  the parent. ParameterInfo applies the map to each declaration's
  EffectiveName as it aggregates, so consumers and generators use
  EffectiveName, not the original name. An internal parameter's final
  name is the same mechanism from the writing side: the declaration
  carries the original name, and the hash-suffixed final name is known
  only after renaming runs, which is why generated code never assumes
  it (Modular Avatar Integration, consumer rules).
- The set is a snapshot of the moment it is queried. Providers are
  queried over the hierarchy as it stands, so a component another pass
  generates later, or a rename a later pass applies, is absent from a
  set taken earlier; a pass that needs the final set queries it at its
  own point in the pipeline.
- The provider's declaration method is a pure function of the
  component's configuration, shared with the pass that writes
  the parameters as a definition, so the declared set and the
  written set cannot drift apart. The ProvidedParameter
  instances themselves are not shared or reused:
  ParameterInfo rewrites fields such as EffectiveName on the
  instances it aggregates, so each call constructs fresh
  instances from the shared definition. The method is also
  called with no build context for edit-time introspection; a
  declaration that needs a BuildContext cannot be answered
  there.
- From NDMF 1.15.0, a provider whose declaration depends on
  assets or objects other than its source component implements
  `ObserveDependencies(ComputeContext)` to register those
  dependencies, so edit-time parameter views refresh when they
  change. The source component is observed automatically and
  the default implementation is a no-op, so a provider that
  reads only its own component needs nothing.
- The declaration carries the parameter's sync shape, not only
  its name and type: `WantSynced` (default false),
  `IsAnimatorOnly`, `IsHidden`, and `DefaultValue`. Budget
  accounting reads them from the declaration — BitUsage is
  zero unless WantSynced is true and IsAnimatorOnly is false —
  so a provider that declares only name and type is counted as
  spending no synced bits, whatever the writing pass later
  writes into the asset.
- A numeric parameter also declares `NumericBitWidth` (the
  synced bit count, clamped to 2–8; unset means 8),
  `Signedness` (default Signed for Float, Unsigned for Int),
  and `LerpDuration` (clamped to 0–300). The declaration side
  is where these are fixed, because every consumer — budget
  accounting, conflict detection, the writing pass — reads
  them from the declaration. Two declarations of one name with
  different explicit widths or signedness are a conflict, but
  nothing reports it by default: the conflict reaches only the
  onConflict callback of GetParametersForObject, whose default
  is a no-op, and a side that leaves the value unset adopts
  the other side's. A plugin that writes a width only into
  the asset it generates leaves the declaration at full width
  and the budget accounting wrong. On the NDMF side these
  fields are filled only when the VRChat SDK 3.10.6 defines are
  active; Modular Avatar's introspection fills them
  unconditionally, and its writing side is define-gated. On an
  older SDK a declaration read through NDMF alone carries no
  width, signedness, or lerp information.
- Choose the narrowest width that holds the value range the
  design actually uses, including the range the design is
  expected to grow into. Width is spent from the synced
  budget whether or not the values need it, and widening
  later is a parameter-identity change across platform
  uploads (VRChat Avatar Platform, Built-in parameters): the
  widened parameter is a different synced parameter from the
  one earlier uploads carry, so a width chosen for today's
  values alone plans that break. Where widening becomes
  unavoidable, it is a breaking change to the parameter's
  identity, released and communicated as one, not a silent
  adjustment.

## Parameter conversions

The conversions a plugin needs between the three representations of a
parameter (the plugin implements the ones it needs itself — each is
a small type switch, and none of them justifies a dependency):

- ProvidedParameter, or a VRCExpressionParameters entry, → an
  AnimatorControllerParameter with the same name and type (above). A
  ProvidedParameter whose type is null converts as Float.
- Representation conversion is not value conversion. Registering a
  parameter on a generated controller with a type different from its
  source type (the type ParameterInfo reports, or the catalogue type
  for a built-in) does not fail: VRChat converts the value at runtime
  (VRChat Avatar Platform, Parameter Type Conversion), and the
  generated conditions evaluate the converted value — a Float read
  as Int has rounded, an Int read as Bool has collapsed to
  zero/non-zero. Register the type the build-time set reports; a
  mismatch in generated output is a defect, not a conversion to rely
  on. The null-type default above is value-preserving for Int and
  Bool sources; it is not a licence to register Float where the
  source type is known.
- An AnimatorControllerParameter → a VRCExpressionParameters entry, when a
  product writes Expression Parameters (for example when it must declare a
  parameter the avatar does not have yet, in case 2 via Modular
  Avatar's parameter
  component instead).
- Value type ↔ animator parameter type, in both directions: Int, Float and
  Bool map one-to-one; anything else has no animator counterpart and is a
  design error to route here.
- A controller's existing parameters, read back as expression-parameter
  entries, when a pass must reconcile what it generates with what the
  avatar's controllers already declare.
