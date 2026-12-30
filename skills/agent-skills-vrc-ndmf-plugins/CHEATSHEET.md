# Non-Destructive Modular Framework (NDMF) Plugin Cheatsheet

Quick reference. This file is the canonical home of three things: the
plugin skeleton, the assembly tables, and the package.json tables.
Everything else here is a pointer to the reference that owns the fact —
facts are maintained in one place only. The reasoning and the failure
modes are in [SKILL.md](SKILL.md); signatures are those of the
versions listed there. For task-first lookup, grep
`references/procedure-index.md` — one entry per build task, with the
steps and the traps.

## Plugin skeleton

```csharp
using nadena.dev.ndmf;
using UnityEngine;

[assembly: ExportsPlugin(typeof(MyPlugin))]

public class MyPlugin : Plugin<MyPlugin>
{
    public override string QualifiedName => "my-package-name";
    public override string DisplayName => "My Plugin";

    protected override void Configure()
    {
        InPhase(BuildPhase.Generating)
            .BeforePlugin("nadena.dev.modular-avatar")
            .Run("MyPass", Pass);

        InPhase(BuildPhase.Transforming)
            .Run(new ApplySettingsPass());
    }

    void Pass(BuildContext ctx)
    {
        var components = ctx.AvatarRootObject
            .GetComponentsInChildren<MyComponent>(true);
    }
}

class ApplySettingsPass : Pass<ApplySettingsPass>
{
    protected override void Execute(BuildContext ctx) { }
}
```

Inside the pass, in order: sanitize the found components; resolve
their parameter types through ParameterInfo; generate; merge; then remove
the component instances — every instance found, including ones that
failed validation (P-20).

## Phases in order

Phase order and each phase's intended use: Framework (Phases and
ordering). Generating output for Modular Avatar goes in Generating,
before MA.

## Assemblies: asmdef and assembly-info

The asmdefs carry the Editor/player boundary, the assembly identity that
InternalsVisibleTo and versionDefines address, and the package's explicit
reference graph; Framework (Package and assembly shape) states the
consequences of skipping them. One asmdef per assembly. The minimum split is Runtime / Editor; split
further only when a part needs its own references or visibility (for
example parameter providers in their own Editor assembly, or a separate
assembly for shared collections/utilities). Every asmdef also gets a
.meta, like every other file. An asmdef reference is not
conditional: a reference to an assembly that is not installed fails
compilation of the whole referencing assembly, and #if cannot gate a
reference; optional integrations are separated into their own
assembly instead (P-22).

| Assembly | References |
| --- | --- |
| Runtime | VRC.SDKBase, VRC.SDK3A |
| Editor | Runtime, nadena.dev.ndmf, nadena.dev.ndmf.vrchat, nadena.dev.modular-avatar.core (case 2 only), VRC.SDKBase, VRC.SDK3A |

An optional Modular Avatar integration in a case-1 plugin does not
add the MA reference to the Editor row: its types live in a separate
Editor assembly gated by defineConstraints (P-22).

asmdef fields that matter:

| Field | Setting |
| --- | --- |
| name | Stable and unique; other asmdefs reference this name. Do not rename after release |
| includePlatforms | Editor assemblies: ["Editor"]. Runtime assemblies: empty (all platforms) |
| autoReferenced | false for Editor/plugin assemblies, so player builds never pull them in |
| rootNamespace | The product's root namespace, so new files start in it |
| versionDefines | Define a symbol when another package of a given version range is installed (NDMF's own asmdef defines its Modular Avatar integration symbol this way). This is how optional-integration code compiles in dependency case 1 yet uses case-2 APIs when present: gate the code with the symbol, never with a hard reference |

assembly-info (a file named AssemblyInfo.cs or assembly-info.cs inside
the assembly's folder) holds the assembly-level attributes that have no
other home:

- `[assembly: InternalsVisibleTo("...")]` — grants the product's own test
  assembly, and any sibling assembly of the same product, access to
  internal types. NDMF grants its unit-test assembly and its VRChat
  assembly this way. Without the grant, tests and sibling assemblies see
  only public API, and internal helpers get promoted to public just to be
  reachable — the visibility smell this file exists to prevent. The name
  in the grant must match the target assembly's asmdef name exactly.
- `[assembly: ExportsPlugin(typeof(...))]` is also an assembly attribute:
  it lives in the plugin's file or in assembly-info — pick one place and
  keep every assembly attribute there.

Tests get their own Editor asmdef referencing the product assemblies
(with the test-assemblies option enabled for that asmdef), and each
tested assembly grants InternalsVisibleTo to the test assembly's name.

Component: MonoBehaviour + IEditorOnly. Editor-only code in a Runtime type:
`#if UNITY_EDITOR`.

## package.json dependencies — the two cases

Case 1, NDMF only:

```json
"vpmDependencies": {
  "com.vrchat.avatars": "3.5.x",
  "nadena.dev.ndmf": ">=1.8.0 <2.0.0-a"
}
```

Case 2, NDMF + Modular Avatar:

```json
"vpmDependencies": {
  "com.vrchat.avatars": "3.5.x",
  "nadena.dev.ndmf": ">=1.8.0 <2.0.0-a",
  "nadena.dev.modular-avatar": ">=1.9.10 <2.0.0-a"
}
```

The lower bounds above are the minimum shape, not a promise:
raise each bound to the floor of the newest API the plugin
actually uses (Framework, Version floors), and to what the
declared Modular Avatar range itself requires of NDMF. A plugin
using SDK 3.10.6-or-later parameter fields or 3.11.0 matching
declares that SDK floor instead of 3.5.x; Modular Avatar
gates 3.11.0 matching on the 3.11.0-beta.1 define, so a
range that must include the beta says so. The same raising applies
to Modular Avatar APIs newer than the 1.9.10 shape —
ReactiveMove and the advanced Expression Parameter fields
(1.19.0), Mesh Cutter (1.14.0), Material Swap and the
ShapeChanger threshold (1.13.0) — whose floors are read from
MA's changelog at declaration time (Framework, Backward compatibility), not from this
table.

Of the framework dependencies, no other appears in either case.
Declare exactly the case the design chose. The com.vrchat.avatars
entry is the platform, not a case: it is identical in both cases,
its version takes the SDK's current Breaking version with x for the
Bump version, and a package that uses the SDK's public APIs declares
it (VRChat Package Manager (VPM) Packaging).

## Pass checklist

Run each item through its procedure; the steps and traps live there.

- [ ] P-04 — components collected (inactive included), arrays sanitized
- [ ] P-05 — parameter types resolved; P-07 in place first when
  the plugin itself generates the parameters being resolved
- [ ] P-06 — every defect reported through ErrorReport at the policy
  severity; no Debug.Log
- [ ] P-08 / P-09 — controller parameters registered; layer and states
  built to the pattern
- [ ] P-12 (case 2) — merge component added before any source removal;
  every found instance removed, failed ones included (P-20)
- [ ] Framework (BuildContext) — replaced objects registered with the
  ObjectRegistry when another pass may hold the original (P-18)

## Pointers to the references that own the facts

- Emitting MA components (case 2) — what a complete emission sets:
  Modular Avatar Integration (Emitting Modular Avatar components).
- SDK state behaviour attachment semantics: Animator Generation
  (Attaching SDK state behaviours).
- Output routes, including the destructive route (editor tooling only,
  never in a build pass): Animator Generation (Output routes).
- Menus and parameters — budget, collision rules, provider requirement,
  menu limits, installer and hierarchy routes: Expression Parameters and Expressions Menu.
- Property bindings for generated clips: Manipulation Techniques.
- Preview — the IRenderFilter contract and the decision order:
  Preview; procedure P-21.
- Audit and delivery: P-24 (Procedure Index).
