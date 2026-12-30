# Template: PlayMode cases

## When it applies

A plugin whose output has runtime behaviour an editor test
cannot observe — a state machine that must actually run, a
behaviour that fires on state entry — carries a small
PlayMode final check over the editor cases: the built
structure enters play mode, a parameter is driven, and the
running animator's state is asserted. What only the VRChat
client shows (synchronization, remote appearance) stays
outside every test; this check covers the local runtime
only, and it is not part of the suite's completion
condition (PLAT-03).

The controller under test is the product's built output: the
fixture avatar is built through the manual build entry
before PlayMode, and the built avatar's FX controller is
what runs. A hand-built controller verifies the fixture, not
the product, and detects no product defect. The samples run
against a document-local stand-in, `EntryRecorder`, a state
machine behaviour the product's generated state carries,
recording the name of each state it enters into a static
list; BuildTwoStateController stands in for the built
controller's shape only, so the skeleton as written verifies
the driving form, not the product. A case that counts as the
final check replaces that stand-in with the built avatar's
FX controller; left as a hand-built controller, it detects
no product defect and is not PLAT-03. The test
assembly for PlayMode tests references the same assemblies
as the editor tests and runs under the PlayMode test
runner; the cases carry no test base, because the avatar is
assembled in play mode.

## Skeleton

```csharp
// [PlayMode: unit tests]
// Stand-ins to implement (document-local; contracts in the introduction): EntryRecorder
using System.Collections;
using NUnit.Framework;
using UnityEditor.Animations;
using UnityEngine;
using UnityEngine.TestTools;

public class PlayModeTests
{
    // PLAT-03 (platform and runtime): driving the condition parameter moves the running animator
    // to Active, and the state's behaviour fires on entry.
    [UnityTest]
    public IEnumerator DrivenParameterEntersTheActiveState()
    {
        var root = new GameObject("Avatar");
        var animator = root.AddComponent<Animator>();
        animator.runtimeAnimatorController = BuildTwoStateController();
        EntryRecorder.Entered.Clear();

        yield return null;
        Assert.IsTrue(animator.GetCurrentAnimatorStateInfo(0).IsName("Idle"));

        animator.SetFloat("NDMFComponent/Active", 1f);
        yield return null;
        yield return null;

        Assert.IsTrue(animator.GetCurrentAnimatorStateInfo(0).IsName("Active"));
        CollectionAssert.Contains(EntryRecorder.Entered, "Active");

        Object.Destroy(root);
    }

    static AnimatorController BuildTwoStateController()
    {
        var controller = new AnimatorController();
        controller.AddParameter("NDMFComponent/Active", AnimatorControllerParameterType.Float);
        controller.AddLayer("PlayMode");
        var machine = controller.layers[0].stateMachine;
        var idle = machine.AddState("Idle");
        var active = machine.AddState("Active");
        active.AddStateMachineBehaviour<EntryRecorder>();
        var forward = idle.AddTransition(active);
        forward.AddCondition(AnimatorConditionMode.Greater, 0.5f, "NDMFComponent/Active");
        machine.defaultState = idle;
        return controller;
    }
}
```
