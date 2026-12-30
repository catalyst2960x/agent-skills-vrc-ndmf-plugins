# Test Infrastructure

The shared base every test class in a plugin's test assembly
derives from. The base exists so that a case states only its
own preconditions and assertions: creating the avatar, running
the build, capturing the reports, and finding the generated
output are the same in every case. The worked code is the
test-base template; this reference states the
rules the code follows.

## The test assembly

Tests are NUnit editor tests in an Editor-only assembly, compiled
under UNITY_INCLUDE_TESTS, referencing Non-Destructive Modular Framework (NDMF), the plugin's runtime and editor assemblies, and
Modular Avatar when the plugin is dependency case 2. A dependency case
1 plugin's test assembly references neither Modular Avatar assembly;
the base and cases are otherwise the same, and no case may premise
Modular Avatar's presence. Tests that build VRChat fixtures also
reference the SDK assemblies — VRC.SDK3A, VRC.SDK3A.Editor,
VRC.SDKBase, and VRC.SDKBase.Editor — the form Modular Avatar's own
test assembly uses. The SDK types themselves ship as precompiled DLLs
in the SDK package, so the assembly definition keeps
overrideReferences off; turning it on without enumerating the SDK DLLs
leaves the SDK types unresolved in the tests while the product code
still compiles. In a distributed package, the test folder's name
carries a trailing `~` so Unity does not import it into a user's
project; the adopting project links or copies the folder in for its
own development.

## Tracked cleanup

Every Unity object a test creates — GameObjects, controllers,
materials, the built avatar itself — is registered with the
base as it is created. Teardown destroys every registered
object and deletes the temporary asset folder the direct
contexts write into. A test never cleans up after itself by
hand, and never relies on the next test tolerating its
residue: isolation is what makes a failure attributable to the
case that produced it.

## The minimal avatar

The base builds a minimal avatar in code: an Animator and an
avatar descriptor on the root, the descriptor's playable
layers populated, the FX layer carrying an empty controller
for the plugin to merge into, and an empty Expression
Parameters asset. Platform variants (a VRChat descriptor, or
NDMF's avatar root for a generic platform) are produced by the
same builder with the platform named. A case that needs a
realistic avatar shape loads a prefab fixture instead; common
fixtures live in one folder next to the tests.

The descriptor's specialAnimationLayers is populated in the
minimal avatar with the Sitting, TPose, and IKPose entries,
even when no case uses them. The failure it prevents is at
controller commit, not at deactivation: committing iterates
the array without a null check, so a null array throws
inside the build and surfaces as a build error in every case
rather than as a fixture defect in one. An empty array does
not throw there, but it is not equivalent: entries the array
does not carry are never committed, and an entry present
with isDefault false and no controller is filled from the
SDK's fallback controller for its type, which makes the
fixture's contents depend on the installed SDK's samples.
An asset a fixture's state behaviour references — an audio
clip, for example — is created as a persisted asset in the
suite's temp asset folder, not as an in-memory object: the
build copies an in-memory object, so the built behaviour
references a different instance, while a persisted asset
reaches the built avatar as the same instance.

## The two build entries

A direct BuildContext runs one pass in isolation over the avatar
object itself: the constructor does not clone the object, so the pass
mutates the fixture it is given. Construct the context, activate the
extension contexts the pass reads — ActivateExtensionContextRecursive
where the context has dependencies of its own, as
AnimatorServicesContext does — and invoke the pass. Non-Destructive
Modular Framework (NDMF) gives no public way to run a pass:
Pass<T>.Execute is protected and the interface NDMF calls it through
is internal, so a pass that is tested in isolation carries a one-line
shim, internal void RunForTest(BuildContext context) =>
Execute(context);, exposed to the test assembly with
InternalsVisibleTo. The shim exists only for cases that test a single
pass: isolating one pass's transformation from every other registered
plugin, reading an exception's stack trace directly instead of through
an error report entry, and running many input variations without
cloning or persisting generated assets. Calling Execute through the
shim skips NDMF's per-pass wrapper, so ordering, plugin discovery,
interaction with other passes, and the conversion of exceptions into
error reports are not verified here; those claims belong to the full
pipeline below. The avatar root given to the constructor is a plain
scene GameObject, not a prefab instance, which the constructor
rejects. A case that compares a direct pass against a full build uses
two fixture avatars; running the pipeline on the object a direct pass
already mutated compares against changed input. It exists only on a
class pass; an inline pass declared in Configure has nowhere to put
it, so a pass that needs isolation is a class pass. Reports made
during a direct run carry no plugin or pass name, so a direct case
asserts severities only, not report identity (ERR-02 belongs to the
pipeline). Wrapping the direct run in CaptureErrors converts a thrown
exception into an InternalError report and gives up the stack trace; a
case claims the trace or the severities from one run, not both.
Extension contexts the case activated are finished by the case: a
virtual controller's edits commit when its context deactivates, so a
direct case that reads generated output from the avatar, rather than
from the virtual controller, deactivates the context first, or the
output it asserts on is not there yet. Constructing the BuildContext
itself has side effects the fixture accounts for: it adds the
framework's avatar root component where the platform needs one,
creates the generated-assets folder for the avatar name and deletes a
same-named folder's previous contents, and rejects a root whose
descendants include a prefab instance it cannot copy.

The full pipeline runs through NDMF's manual build entry
(AvatarProcessor.ManualProcessAvatar), which clones the
avatar, runs every phase with every registered plugin, and
returns the built avatar. This entry serves the integration
cases: ordering against Modular Avatar and Avatar Optimizer,
and restructuring by other systems, are visible only here.
The built avatar is registered for teardown like any other
created object. The entry's side effects are part of the
fixture contract: the clone is offset forward from the source,
generated assets persist under
Assets/ZZZ_GeneratedAssets/<avatar name> and teardown deletes
them, and OnManualProcessAvatar fires — a case asserting no
residue accounts for all three.

## Framework defaults in fixtures

A case is designed around the frameworks' default
behaviour, never around disabling it: turning a default off
to make a case pass changes the environment the product
runs in, and the case stops measuring the product. Where a
claim does not hold against a default behaviour, the claim
narrows to the range where it does, or the fixture is
designed so the behaviour sits in the same position in
every build the case compares.

The comparison form this decides is the before/after
difference: other systems insert layers by placement rules
of their own — Modular Avatar's MMD support, for one,
decides its insertion from the first three FX layers — so a
difference between two builds attributes an insertion to
the plugin whenever the rule fires in only one of them. An
author FX with three real layers places the generated
layers outside the first three in both builds, the
insertion fires alike in both, and the difference is the
plugin's contribution. Fixtures also premise nothing on
what the pipeline removes: an empty layer, and a generated
controller's default Base Layer, do not remain in the built
FX.

Survival is part of fixture design for the same reason:
Modular Avatar's garbage-collection pass removes GameObjects
that carry no real component, no animation reference, and no
humanoid bone role — active plain objects included, not only
inactive ones or marker-only holders. An object a case
expects to find on the built avatar carries a real
component, so the pass keeps it; a case never asserts the
survival of a plain fixture object as evidence the plugin
preserved it. and an assertion that a
generated holder is gone is made as component absence
across the whole built avatar, not by looking the holder
up — an object the pass collected and an object the plugin
never made are the same lookup result, and only the
absence form separates a defect from the collection.

## Capturing reports

Reports made during an action are captured with
ErrorReport.CaptureErrors, the framework's test-intended capture API:
it runs the action inside a report scope and returns the ErrorContext
list. Assertions read ErrorContext.TheError.Severity. The severity
contract a case fixes: Information for a required input that is not
set, NonFatal for a set-but-invalid value and for contention, and no
Error from the plugin in any case. Message text is a localization
surface and is not asserted.

The captured context exposes the error itself, the
reporting plugin, the pass name, and the extension context
— and nothing else. Context objects attached when the
problem was reported appear in the build report window but
are not retrievable from the captured context, so a case
identifies a report by its plugin and pass name, never by
a context object. The message (IError.ToMessage()) serves
diagnostics — assertion failure text — not assertions.

A case that asserts on output reads the reports first in
one specific way: no captured report is an Error or an
InternalError. CaptureErrors converts an exception thrown by
a pass into an InternalError report, so an Error-only check
lets a throwing pass through. That
pre-check separates a pass that threw from a generation
that reported and skipped by design, and the existence
assertions after a build carry the report summary as their
message — a skipped generation's reason is in the reports,
and an existence failure without them sends the triage back
to the beginning.

## FX inspection

Assertions read the built avatar, not the scene. The FX controller is
reached through the built descriptor's playable layers; within it,
layers, states, and clips are found by name. Presence and absence have
dedicated helpers in the base, for layers and for states, so a case
never consumes the nullable layer finder itself, and a missing state
fails with the states present rather than as a null reference
downstream. Where a mismatch's diagnostic is the collection itself —
the reports behind a count, the layers behind a naming claim, the
transitions behind a condition — the assertion carries that
collection's summary as its message. An assertion compares values, not
presence: a layer's defaultWeight, a curve's binding (path, type,
property) and its key values, a transition's condition modes and
thresholds, a controller parameter's name and type. A generated layer
serialized at weight 0, or a clip whose curve carries the wrong value,
is a defect these comparisons exist to catch. An expected binding path
is resolved from the built hierarchy, from the object's real names:
restructuring renames what it moves, so a path written from the scene
side asserts against a name the built avatar does not carry.

A material a clip writes is identified by its values, not
by reference. The build copies a material that is not a
persisted asset along with the clips that reference it, so
the material on the built avatar is a distinct instance
carrying the same values, and a reference-equality
assertion fails on a correct build. The fixture
differentiates materials by a value property — a colour —
and the assertion reads that property. A value a clip
drives on a material is read from the renderer's property
block: material curves are applied through the block, not
written into the material object.

Identity across the build is asserted by instance ID, not by
reference. An object the build does not copy — a surviving
state behaviour, for example — is the same native object on
the built side but can arrive as a different managed wrapper,
so NUnit's AreSame fails on a correct build. The assertion
compares GetInstanceID values, with which Unity's own
equality agrees:
Assert.AreEqual(expected.GetInstanceID(),
actual.GetInstanceID()).


## Verifying a case

A case is verified, not merely passing, when all of these hold:

- It fails under perturbation. For a regression case, reverting the
  fix makes it fail; for a new case, perturbing the designed
  behaviour in a scratch copy — the designed value, the threshold,
  the generation itself — makes it fail at the assertion that
  carries its claim, not in the fixture, the build, or teardown.
  Perturbing the fixture instead shows nothing about detecting the
  defect, and a case that fails in its setup "detects" every defect
  and therefore none.
- Its expectations are re-derived: every expected value traces to
  the designed behaviour or to an enumerated fixture input, never
  to the build's current output.
- It gives the same verdict alone, in the full suite, and on a
  second run.
- Its subject is real: an integration claim ran the real pipeline,
  and every stand-in in the fixture acts under the contract its
  template states.
- It states its fixture, its build, and its assertions, and
  nothing else; logic beyond that belongs in the base or in the
  product.

## Running the tests

Requirements: Unity 2022 LTS with the Test Framework (the
test assemblies reference UnityEngine.TestRunner and
UnityEditor.TestRunner, and nunit as a precompiled
reference); the plugin's dependency set installed in the
project — NDMF, and for dependency case 2 also Modular
Avatar and the VRChat SDK that the fixtures build against
(Avatar Optimizer only for the case whose fixture is an
optimized build); and the test folder imported, under a
name Unity imports.

A folder whose name ends in `~` is not imported at all: its
scripts do not compile, its assembly does not exist, and
the Test Runner shows nothing for it. The suite is
distributed in that disabled form — the folder ships as
`UnitTests~` — or is not distributed at all. Placing it
under an imported name is each project's own operation;
the run below presupposes it has been done.

A test assembly in a package the project installs is invisible
to the Test Runner until the package is listed in the project
manifest's `testables`. The symptom is an assembly that
compiles and a runner that shows nothing for it, with no error
naming the manifest. The adopting project adds the package
name to testables alongside importing the test folder.

An
unsaved scene blocks the domain reload the runner performs
between edit and play phases, and the run stalls or aborts
before any case executes; scenes are saved, or the run is made
from a state with no unsaved scene, before the suite starts. A
domain reload during a run — from a script change or a package
operation — invalidates the run in progress; its results are
discarded and the suite is run again from the start, never
resumed.

In the editor, the tests run from the Test Runner window
(Window, General, Test Runner): the EditMode tab for the
editor tests, the PlayMode tab for the PlayMode final check
(PLAT-03), which is outside the suite's completion
condition. The
runner lists tests by assembly, class, and method; a run
can cover the whole assembly or a selection. The base
verification cases run first (T-01), then the full suite
(T-10). An assembly that does not compile appears in the
runner not at all, so compile errors are cleared before the
runner's state means anything.

The same run is available from the command line in batch
mode (`-runTests` with `-testPlatform EditMode` or
`PlayMode` and `-testResults` naming an XML file), which is
the form CI uses; the editor window and the command line
run the same assemblies and report the same results.

## What the tests cannot see

The build output is static. Whether a contact drives a toggle
in the client, whether a clip plays, and which state a running
Animator is in are runtime facts with no representation in the
built assets, and no case asserts them. A case's expected
result is always decidable from the built avatar and the
captured reports; anything beyond that is manual verification,
recorded as out of scope rather than approximated by a proxy
assertion.
