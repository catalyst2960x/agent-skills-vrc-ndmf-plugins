# Template: Build layer agreement case

## When it applies

Every plugin carries this case once: the same representative
configuration run at the two layers of test — one pass in a
direct BuildContext, and the full pipeline — produces the
same generated output. A divergence between the layers is
itself the finding: ordering or another pass's effect is
changing the result, and the case separates that from a
defect in the pass. Without it, a suite of pass-level cases
can pass while the integrated build differs.

The sample runs against the test base and the schematic
`NDMFComponent`; `NDMFPass` stands for the plugin's
generating pass, invoked directly for the pass-level run.

## Skeleton

```csharp
// [Editor: unit tests]
// Stand-ins to implement (document-local; contracts in the introduction): NDMFComponent, NDMFPass
using System.Linq;
using nadena.dev.modular_avatar.core;
using nadena.dev.ndmf;
using nadena.dev.ndmf.animator;
using NUnit.Framework;
using UnityEditor.Animations;
using UnityEngine;

public class BuildLayerAgreementTests : PluginTestBase
{
    // BASE-04 (the test base): the pass alone and the full pipeline generate the same layer set.
    [Test]
    public void PassAndPipelineAgree()
    {
        // Two fixture avatars: the direct pass mutates the object
        // it is given, so the pipeline run needs its own copy.
        var directRoot = CreateMinimalAvatar("Direct");
        var directTarget = CreateChild(directRoot, "Target");
        var directHolder = CreateChild(directRoot, "Toggle");
        directHolder.AddComponent<NDMFComponent>().Target = directTarget;

        var ctx = CreateContext(directRoot);
        ctx.ActivateExtensionContextRecursive<AnimatorServicesContext>();
        // RunForTest is the pass's own shim (Test Infrastructure,
        // The two build entries); Execute itself is protected.
        var errors = ErrorReport.CaptureErrors(
            () => NDMFPass.Instance.RunForTest(ctx));
        Assert.IsFalse(errors.Any(e => e.TheError.Severity
            is ErrorSeverity.Error or ErrorSeverity.InternalError),
            ReportSummary(errors));
        var merge = directRoot
            .GetComponentInChildren<ModularAvatarMergeAnimator>(true);
        var direct = merge.animator as AnimatorController;

        var pipelineRoot = CreateMinimalAvatar("Pipeline");
        var pipelineTarget = CreateChild(pipelineRoot, "Target");
        var pipelineHolder = CreateChild(pipelineRoot, "Toggle");
        pipelineHolder.AddComponent<NDMFComponent>().Target = pipelineTarget;
        var built = Build(pipelineRoot, out _);
        var pipeline = FindFxController(built);

        CollectionAssert.AreEquivalent(
            direct.layers.Select(l => l.name),
            pipeline.layers.Select(l => l.name));
    }
}
```
