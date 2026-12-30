# Non-Destructive Modular Framework (NDMF) Framework Reference

Facts are those of NDMF 1.15.* (package nadena.dev.ndmf). Re-verify
against the installed version before relying on a signature: its API
surface moves between versions.

## Plugin discovery and identity

- A plugin is published with an assembly attribute:
  `[assembly: ExportsPlugin(typeof(MyPlugin))]`.
- The plugin class derives from `Plugin<T>` where T is the class itself, and
  implements `protected override void Configure()`.
- `QualifiedName` defaults to `typeof(T).FullName` (the override decision
  is SKILL.md, Naming) and `DisplayName` defaults to the QualifiedName.
  Other plugins order against the QualifiedName string.
- `Configure()` is the only place `InPhase(...)` may be called; NDMF throws
  if it is called elsewhere.

## Phases and ordering

Built-in phases run in this order:

| Phase | Intended use (per the NDMF source comments) |
| --- | --- |
| FirstChance | Runs before platform initialization, for plugins that must run before everything else; EditorOnly objects are not yet removed in this phase |
| PlatformInit | Platform setup before everything |
| Resolving | Very early processing of components and avatar state, before large-scale changes; Modular Avatar (MA) resolves serialized references and clones controllers here. NDMF's built-in pass also removes EditorOnly objects in this phase |
| Generating | Generate components that later plugins consume. A pass that creates components or merge requests for Modular Avatar belongs here |
| Transforming | General-purpose avatar transformations; most of Modular Avatar's logic runs here |
| Optimizing | Pure optimizations that must run late |
| PlatformFinish | Platform-specific cleanup and validation after optimization (for example parameter-limit validation) |

- Declare a pass as `InPhase(BuildPhase.Generating)` and constrain it with
  `.BeforePlugin("nadena.dev.modular-avatar")` or `.AfterPlugin(...)`, by
  qualified-name string or by plugin type, then register the work in one
  of two forms: `.Run("Display name", Pass)` where Pass is an
  `Action<BuildContext>`-shaped method, or `.Run(new MyPass())` where
  MyPass is a `Pass<MyPass>` subclass whose work is its
  `protected override void Execute(BuildContext)`. A class pass carries
  its own display name and declares the extension contexts it needs
  with `[DependsOnContext(typeof(...))]` on the class; NDMF activates
  those contexts before Execute runs. BeforePlugin and AfterPlugin are
  ordering constraints within one phase: they order against passes in
  the same phase only, so a constraint against a plugin whose work runs
  in another phase is expressed by the phase choice itself.
- Ordering constraints are the contract between plugins. If a pass produces
  something another plugin consumes (a component, a merge animator, a
  parameter), the producer must be ordered before the consumer; an unordered
  pass that depends on another plugin's output is a latent silent failure.
- Passes from many plugins share each phase. Do not assume a pass sees the
  avatar as the author left it; earlier passes may already have cloned,
  renamed or removed objects. Resolve objects through the BuildContext
  (below) rather than caching scene references across passes.

## Platform declaration

A plugin runs on the VRChat avatar platform only by default.
Declaring otherwise is explicit: `[RunsOnAllPlatforms]` on the
plugin class runs it on every platform Non-Destructive Modular
Framework (NDMF) knows, and `[RunsOnPlatforms(...)]` names the
platforms by their qualified names (`WellKnownPlatforms` holds
the known constants, including the generic platform). The two
attributes must not be combined; NDMF rejects a plugin or a
pass carrying both. The same declaration exists per pass
(class passes only — an attribute needs a class to attach to),
and a sequence can be scoped with `OnPlatforms(...)` or
`OnAllPlatforms(...)`. Precedence, from strongest: the pass
attribute, then sequence scoping, then the plugin attribute.
The platform a build actually runs for is
`BuildContext.PlatformProvider` (`INDMFPlatformProvider`); a
pass that behaves differently per platform reads it from
there rather than assuming VRChat.
The failure mode is silent: a plugin without a declaration
simply does not run on a generic-platform build, with no error
naming the missing attribute.

## BuildContext

The pass receives a `BuildContext` with, among others:

| Member | Use |
| --- | --- |
| AvatarRootObject / AvatarRootTransform | The avatar being built; the root for component collection and relative paths |
| ObjectRegistry | Tracks object identity across cloning and replacement |
| GetState<T>() | Per-build state shared between a plugin's own passes |

- When a pass replaces an object with a clone or a generated object,
  `ObjectRegistry.RegisterReplacedObject(old, new)` records the
  replacement so a later pass or error reporting that still holds
  the original can resolve it; register when such a holder may
  exist (P-18). Use
  `ObjectRegistry.GetReference(obj)` when a stable reference is needed for
  errors or for state.
- Extension methods in `nadena.dev.ndmf` (and the VRChat extensions in
  `nadena.dev.ndmf.vrchat`) add avatar-specific accessors on BuildContext;
  check the installed source for what exists before writing a helper.
- Generated assets that end up referenced by the avatar are persisted
  automatically when the build finishes; an explicit
  `AssetSaver.SaveAsset(obj)` call is needed only when the object must
  already be persistent before the build ends, when it is
  intentionally not reachable from the avatar, or when it is
  reachable only through an edge the reachability traversal does
  not follow — an AnimationEvent's object argument, or a
  Material's shader or parent. Do not call it
  reflexively: it does not repair an object nothing references.
  The full entry-point and serialization picture is Manual Bake
  and serialization, below.
- Cross-pass data of the plugin's own belongs in GetState<T>() with a
  plugin-specific state type, not in lambda captures or statics
  (NDMF best practices).

## Manual Bake and serialization

The pipeline is run through a small set of entry points,
under different conditions. The programmatic entries are:

- `AvatarProcessor.ManualProcessAvatar(obj, platform)` clones the
  avatar, offsets the clone forward, redirects generated assets
  to `Assets/ZZZ_GeneratedAssets`, and runs every phase. An
  exception thrown inside a pass does not reach this entry: the
  pipeline captures it per pass, reports it through ErrorReport
  as an InternalError, and the build continues with the clone
  kept. Only an exception outside a pass body — in entry setup,
  extension activation, or the finish step — propagates, and
  then the clone is destroyed and the exception rethrown. A
  caller therefore cannot use a thrown exception, or its
  absence, to tell whether a pass failed; the reports say that.
  The platform defaults to the current ambient platform.
  `OnManualProcessAvatar` fires after a successful manual build
  and at no other time, so post-processing hung on that event
  runs for a manual build and never for an automated one.
- `AvatarProcessor.ProcessAvatar(root, platform)` is the
  automated entry: it processes the object itself, and
  generated assets go to a temporary root. Deleting that root
  is a separate `CleanTemporaryAssets` call by the caller,
  not part of ProcessAvatar. An avatar already marked
  processed is an error in this two-argument form; the
  one-argument form returns silently instead. The
  already-processed mark itself is only set while playing.
- Modular Avatar (MA)'s "Manual bake avatar" menu is a thin
  wrapper over the first entry: it validates the selection with
  `CanProcessObject` and calls `ManualProcessAvatar`, but with
  the platform fixed to `AmbientPlatform.DefaultPlatform`
  rather than the current ambient platform. The two differ only when
  ManualProcessAvatar is called from inside an
  `AmbientPlatform.Scope` for another platform.
- `ProcessAvatarUI` is obsolete and does not handle platforms
  correctly; new code does not call it.

Neither programmatic entry goes through the VRCSDK
preprocessor chain (VRChat build context, below): nothing
hooked between the two NDMF callbacks runs, and the phases
run as one block. The chain is entered only by a VRChat build
or by entering Play mode, which invoke the pipeline through
the preprocess callbacks; the single-step build debugger
(Debugging) runs it step by step against its own clone. A
defect that reproduces in a VRChat build or in Play mode but
not through a programmatic entry, or the reverse, is first a
call-path difference, not a pass difference.

`AssetDatabase.StartAssetEditing` scope differs by entry. A manual
build wraps the whole pipeline, the finish step, and the completion
event in StartAssetEditing. An automated build does not wrap the
pipeline: StartAssetEditing appears only inside `SerializationScope`,
inside the batch form `IAssetSaver.SaveAssets`, and while the
AssetSaver itself is constructed at the start of the build. A pass is
therefore written to the automated scope, which is the narrower one:
nothing in a pass may assume that an asset written earlier in the same
pass is already imported.

Consequences inside a pass:

- `AssetDatabase.CopyAsset` followed by `LoadAssetAtPath` can
  return null: the copy's import is deferred while asset
  editing is batched, so the path does not resolve yet. Create
  the object in memory with `Object.Instantiate` instead.
  Instantiate is a shallow copy for graph assets — an
  AnimatorController's states and clips are shared with the
  original — so a pass that edits the graph clones the graph
  explicitly rather than relying on Instantiate.
- On a VRChat build the context is serialized once mid-build,
  right after Transforming, in addition to the end-of-build
  serialization; assets reachable from the avatar at that
  point become persistent then. `SaveAsset` is for the cases
  listed under BuildContext, not a routine step.
- `BuildContext.OpenSerializationScope()` batches asset
  editing for a stretch of saves. It is an optimization, never
  a correctness condition: nested scopes share one
  StartAssetEditing, and only the outermost scope's Dispose
  stops editing.
- Generated assets from a manual build persist under
  `Assets/ZZZ_GeneratedAssets/<filtered avatar name>` — the folder
  name is the avatar name with characters that are not valid in an
  asset path filtered out, so two avatars whose names filter to the
  same string share one folder. The AssetSaver deletes and recreates
  that folder when it is constructed, but only when the folder's
  `_assets` subfolder exists as a valid asset folder; a folder left
  without it — by a manual cleanup, or by an interrupted build — is
  not deleted, and its stale contents remain alongside the new output.
  `CleanTemporaryAssets` deletes the current temporary root (the
  automated root, unless a scope redirected it) and does not touch the
  manual folder.
- A pass may process another avatar nested inside its own run
  through `ProcessAvatar`; `OverrideTemporaryDirectoryScope`
  redirects where that nested build's generated assets land,
  and the already-processed mark prevents the same avatar
  being built twice while playing. Asset editing is global
  Editor state, so a nested build runs inside whatever
  StartAssetEditing scope the outer entry established; the
  nested entry does not reset it.

## Package and assembly shape

The assembly and package layout — the Runtime/Editor split, the asmdef
fields and reference lists, assembly-info, and the two cases'
package.json dependencies — is specified in CHEATSHEET (Assemblies;
package.json).

Why the asmdefs are load-bearing, not ceremony. Without them, Unity folds
the package's scripts into the predefined assemblies, and four things the
rest of this skill depends on stop existing:

- **The Editor/player boundary.** includePlatforms = Editor on the Editor
  asmdef is the guarantee that build-pass and inspector code — which
  references UnityEditor and NDMF's editor APIs — never enters the player
  build the user uploads. Folder-name conventions are not a guarantee a
  distributed package can rest on.
- **Assembly identity.** Three mechanisms address assemblies by name:
  InternalsVisibleTo grants (P-01), define-constraint gating of
  optional integrations (P-22), and test assemblies referencing the product. All
  three are impossible without named assemblies.
- **An explicit reference graph.** The asmdef references list is the
  assembly-level form of the dependency closure (P-24): in the predefined
  assemblies every script sees every other script, so a reference the
  package does not declare compiles at home and fails in a user's project.
- **Compile scope.** Importers of the package recompile only the changed
  assembly and its dependents, not the whole predefined assembly; on the
  large avatar projects this plugin targets, that is the iteration cost.

The asmdef name is also a compatibility surface: other assemblies
reference it and InternalsVisibleTo grants name it, so renaming one after
release breaks dependents. Choose names once, as deliberately as
parameter names. Leaving autoReferenced at its default (true) on
the Editor asmdef makes every assembly in the user's project reference
the plugin's editor code — set it false.

- The component itself is `MonoBehaviour, IEditorOnly`: configuration
  only, no runtime behaviour. Two different removals apply to two
  different things, at different times:
  - NDMF's own removal runs early in Resolving, before Generating,
    and destroys GameObjects tagged "EditorOnly"; it does not look
    at components. A component on a tagged GameObject is destroyed
    with it and cannot be collected by a Generating pass; a
    component on an untagged object is untouched by it, which is
    why a Generating pass can collect the component there.
  - Components implementing IEditorOnly are removed by the VRChat
    SDK, after the NDMF optimize hook: the SDK's
    RemoveAvatarEditorOnly follows the -1025 callback that runs
    Optimizing through PlatformFinish. A plugin whose component must not be
    visible to an Optimizing-phase processor removes it itself
    before then (Avatar Optimizer Compatibility, Route 1).
  NDMF's own `INDMFEditorOnly` is the portable form of the marker: it
  derives from IEditorOnly only when the VRChat SDK is present and
  is a no-op marker otherwise, for component source that must also
  compile in projects without the SDK.
- package.json lists NDMF directly even when Modular Avatar would bring
  it transitively, because the plugin compiles against NDMF itself.

## Preview system

Separate from the build pipeline, NDMF runs a preview system in the
editor (namespace nadena.dev.ndmf.preview). The filter contract, the
decision order for a product's preview story, and shadow bones are
specified in Preview; which Modular Avatar components ship preview
filters of their own is Modular Avatar Integration (Preview). The
procedure is P-21.

## VRChat build context

For VRChat avatars, NDMF's BuildContext carries the avatar descriptor:
read it through the VRChatAvatarDescriptor() extension method. The older
AvatarDescriptor property on BuildContext is marked obsolete in favour of
that extension; new code uses the extension.

On a VRChat build, NDMF does not run as one block: it registers two
VRCSDK preprocess callbacks. The first (callbackOrder -11000) runs the
phases from FirstChance through Transforming; the second (-1025, just
before the SDK's RemoveAvatarEditorOnly) runs Optimizing through
PlatformFinish. Anything hooking the VRCSDK chain between those orders
— VRCFury, at about -10000, is the common case — therefore runs
between NDMF's Transforming and Optimizing phases: earlier passes
cannot see its output, Optimizing passes can. Entering Play mode goes
through the same VRCSDK preprocessor chain, so the same split applies
there. The mid-build serialization after Transforming is Manual Bake
and serialization, above.

## Version floors

The APIs in this file are those of NDMF 1.15.*; they arrived
incrementally, and the floors that matter are: ErrorReport and
ObjectRegistry 1.3.0; the preview framework 1.5.0; IAssetSaver and
[DependsOnContext] 1.6.0; AnimatorServicesContext and INDMFEditorOnly
1.7.0; ManualProcessAvatar 1.10.0 and OnManualProcessAvatar 1.10.1;
the single-step build debugger 1.14.1; platform declaration attributes
1.8.0; shadow bones, ObserveDependencies, and the numeric parameter
declaration fields 1.15.0. A floor is stated as the release that
introduced the API; where the verified source is a prerelease of that
release, a project pinned to the prerelease is inside the floor only
if the declared range admits prereleases — a range written `>=1.15.0`
does not admit 1.15.0-beta.5, and a dependency that itself requires
`>=1.15.0-beta.1` sets the effective floor there. A plugin's
declared NDMF range in package.json must not promise a lower bound
below the floor of an API the plugin actually uses; when a project
pins an older NDMF than the skill's verified version, check the
installed source and the NDMF changelog before relying on a named API.

Breaking and behaviour changes that affect the APIs this skill
teaches, by the version that introduced them:

- 1.6.1: `IExtensionContext.Owner`, added in 1.6.0, is removed.
- 1.7.2: `IVirtualizedMotion` moves namespace; code naming the
  old namespace does not compile against 1.7.2 and later, so
  the floor for the new name is 1.7.2.
- 1.14.2: the preview proxy reset expands to a full serialized
  copy of the renderer state each frame; a filter that relied
  on Instantiate-time assignments persisting must re-apply in
  OnFrame (Preview). The re-apply form is correct on earlier
  versions too, so it needs no version gate.
- 1.14.7: ChangeNotifier callbacks take an EntityId; a callback
  written for the earlier signature does not compile against
  1.14.7 and later, so code subscribing to it declares that
  floor or gates the subscription.
- 1.15.0: preview component queries narrow to what the
  ComputeContext actually observed; a filter exception is
  captured and reported instead of breaking the preview
  pipeline; VirtualClip binding is validated.
- Before 1.15.4: an empty RenderGroup returned from
  GetTargetGroups breaks the preview; return no group instead
  of an empty one, which is correct on every version and does
  not depend on where the boundary falls.
- `AvatarProcessor.ProcessAvatarUI` and the BuildContext
  AvatarDescriptor property are obsolete in favour of
  ManualProcessAvatar with an explicit platform and the
  VRChatAvatarDescriptor() extension.

## Backward compatibility

The declared range of each dependency is decided from the APIs
the plugin actually calls. The lower bound is the highest version
floor among them: NDMF floors are above; a Modular Avatar (MA) or
VRChat SDK API's floor is read from that product's changelog for
the version that introduced it. Transitive requirements raise the
effective bound whatever package.json says: a dependency version
that itself requires a newer NDMF than the declared NDMF bound
sets the floor there. Declaring below the floor admits projects
where the plugin does not compile or silently misbehaves.

Supporting a version below an API's floor takes one of three
forms, in this order of preference: raise the lower bound and
drop the older version; gate the newer API behind an asmdef
versionDefines symbol with a fallback correct on the older
version (P-22 for the assembly form); or avoid the API when an
older equivalent exists. A fallback that only compiles is not a
fallback: the older path produces the same build result, or the
difference is reported through ErrorReport from the build, never
from preview, which does not report (Preview). Some APIs have no
fallback form — an interface default method, an attribute, and
shadow bones cannot be gated into an older equivalent — so for
those the choice is raising the bound or not using the API.
Behaviour changes inside the range are handled by the form
correct on every version in it, as with the empty RenderGroup
rule above; version-gate only when no such form exists.

Serialized configuration is part of the compatibility surface.
Adding a field is safe when its default reproduces the previous
behaviour. Renaming or removing a field breaks existing prefabs
and scenes unless the old name stays readable
(FormerlySerializedAs; removing a field outright needs a dummy
field kept for the old data, since FormerlySerializedAs alone
does not preserve it). Inserting an enum value in the middle
renumbers every later value in existing data, a SerializeReference
type rename breaks stored references, and a field whose meaning
changes needs a new field, not a reinterpretation.

The range is verified at its declared lower bound, not only at
the current version: the verification project pins the NDMF, MA,
and SDK lower bounds together, and the plugin compiles and builds
the same result there. Each floor paired with the current
versions of the others is not the matrix — those combinations are
not what the declared range promises, and some cannot exist,
because a current MA can itself require a newer NDMF than the
declared floor. Where the floors together cannot form a project,
the declared range is wrong, not the matrix: a bound rises until
the floor set is a real combination. An untested floor is a
promise package.json makes without evidence.
