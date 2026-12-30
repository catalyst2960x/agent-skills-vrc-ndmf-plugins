# Template: Platform variant cases

## When it applies

A plugin that runs on more than the VRChat platform carries
these cases: a feature whose mechanism differs per platform
shows the designed form on each platform — the difference
itself is the case — and a platform-filtered component is
effective on its platform and disabled off it. A plugin
scoped to VRChat avatars only does not carry this file.

The samples run against document-local stand-ins:
`NDMFPlatformComponent`, whose contract is animator-driven
on a VRChat avatar (it generates its layer) and statically
applied on a generic avatar (it sets its target's active
state on the built root directly, generating no layer); and
`NDMFVrchatOnlyComponent`, filtered to the VRChat platform
by the plugin's own platform check (it runs on all platforms
and reports Information off VRChat — a plugin that instead
declares RunsOnPlatforms for VRChat only does not run at all
on generic, and its case asserts absence with no report),
which generates its layer there and, off the platform, is
skipped with an Information report. A Modular Avatar
Platform Filter is a different mechanism — it destroys the
filtered object, and mixed include/exclude is an Error from
Modular Avatar — and is not this stand-in. The generic fixture
marks the root with the framework's own avatar root
component (NDMFAvatarRoot, nadena.dev.ndmf.runtime.components)
instead of the VRChat descriptor, and the build is run for
the generic platform explicitly. The root component alone is
not the platform switch: a plugin without a platform
declaration (RunsOnAllPlatforms or RunsOnPlatforms naming the
generic platform) does not run on a generic build at all, so
these cases premise the declaration, and a case for its
absence asserts that nothing ran.

## Skeleton

```csharp
// [Editor: unit tests]
// Stand-ins to implement (document-local; contracts in the introduction): NDMFPlatformComponent, NDMFVrchatOnlyComponent
using System.Linq;
using nadena.dev.ndmf;
using nadena.dev.ndmf.platform;
using nadena.dev.ndmf.runtime.components;
using NUnit.Framework;
using UnityEngine;

public class PlatformVariantTests : PluginTestBase
{
    GameObject CreateGenericAvatar()
    {
        var root = Track(new GameObject("GenericAvatar"));
        root.AddComponent<Animator>();
        root.AddComponent<NDMFAvatarRoot>();
        return root;
    }

    // BASE-03 (the test base) with PLAT-01 (platform and runtime): a layer on VRChat, a static application and no layer on generic.
    [Test]
    public void MechanismTakesItsPlatformForm()
    {
        var vrchat = CreateMinimalAvatar();
        var vrchatTarget = CreateChild(vrchat, "Target");
        vrchatTarget.SetActive(false);
        CreateChild(vrchat, "Platform").AddComponent<NDMFPlatformComponent>().Target = vrchatTarget;

        var generic = CreateGenericAvatar();
        var genericTarget = CreateChild(generic, "Target");
        genericTarget.SetActive(false);
        CreateChild(generic, "Platform").AddComponent<NDMFPlatformComponent>().Target = genericTarget;

        var builtVrchat = Build(vrchat, out _);
        RequireLayer(FindFxController(builtVrchat), "NDMFPlatformComponent [Target]");

        var builtGeneric = Build(generic, GenericPlatform.Instance, out _);
        Assert.IsTrue(builtGeneric.transform.Find("Target").gameObject.activeSelf);
    }

    // PLAT-02: off its platform the component is skipped with an Information report and no output.
    [Test]
    public void PlatformFilterDisablesOffPlatform()
    {
        var vrchat = CreateMinimalAvatar();
        CreateChild(vrchat, "Filtered").AddComponent<NDMFVrchatOnlyComponent>().Target =
            CreateChild(vrchat, "Target");

        var generic = CreateGenericAvatar();
        var genericTarget = CreateChild(generic, "Target");
        genericTarget.SetActive(false);
        CreateChild(generic, "Filtered").AddComponent<NDMFVrchatOnlyComponent>().Target = genericTarget;

        var builtVrchat = Build(vrchat, out var vrchatErrors);
        RequireLayer(FindFxController(builtVrchat), "NDMFVrchatOnlyComponent [Target]");
        Assert.IsFalse(vrchatErrors.Any(e => e.TheError.Severity == ErrorSeverity.Information));

        var builtGeneric = Build(generic, GenericPlatform.Instance, out var genericErrors);
        Assert.IsTrue(genericErrors.Any(e => e.TheError.Severity == ErrorSeverity.Information));
        Assert.IsFalse(genericErrors.Any(e => e.TheError.Severity is ErrorSeverity.Error or ErrorSeverity.InternalError));
        Assert.IsFalse(builtGeneric.transform.Find("Target").gameObject.activeSelf);
    }
}
```
