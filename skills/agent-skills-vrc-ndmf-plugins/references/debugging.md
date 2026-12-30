# Debugging Reference

How to find where a build goes wrong. Non-Destructive Modular Framework (NDMF)'s and Modular Avatar's
documentation name the tools below but give no triage procedure;
this file is the procedure-shaped summary; tool facts are those of
the pinned NDMF version (SKILL.md, Sources). Diagnosis happens in the reader's Unity Editor;
anything that needs it stays unconfirmed until run there (P-24).

## Inspect a finished manual build

`AvatarProcessor.ManualProcessAvatar` runs the full pipeline and
leaves the generated assets on disk; `AvatarProcessor.ProcessAvatar`
runs the same pipeline against a temporary container, whose
generated assets are deleted only by a separate
CleanTemporaryAssets call, not by ProcessAvatar itself. The entry points differ in platform
resolution, asset-editing scope, and whether the VRCSDK
preprocessor chain runs at all (Framework, Manual Bake and
serialization): a manual build that looks correct does not
clear the automated path. For "the output is wrong, show me the output",
run the manual build and inspect the persisted controllers, clips
and the avatar clone. The ObjectRegistry (Framework, BuildContext)
traces a generated object back to the author's original when an
error or an unexpected replacement needs provenance.

## Step through the pipeline: the single-step debugger

NDMF 1.14.1 and later ship a single-step build debugger (Tools >
NDM Framework > Debug Tools > Single-step build). It decomposes
the build into one step per pass execution and per extension-context
activation, and runs them against a clone of the target avatar, so
the intermediate hierarchy and assets can be inspected after each
step. Use it when the question is WHEN in the pipeline a defect
appears — before or after another plugin's pass, or while a
particular extension context is active — rather than what the
final output is.

Two behaviours to know before relying on it:

- Step Back is not an undo. Passes are not guaranteed reversible,
  so stepping back discards the clone and replays every step from
  the start; a pass with side effects outside the avatar (file
  writes, shared state) runs those effects again.
- Stop and Keep Clone leaves the clone in the scene at the step it
  reached, for inspection after the session ends. Closing the
  window discards the session; the window offers to resume if the
  pass list still maps the recorded step uniquely.

## Ordering problems

When a pass behaves differently in a VRChat build or in Play mode
than in a plain NDMF build, check the split VRCSDK pipeline first
(Framework, VRChat build context): another preprocessor in the
chain (VRCFury is the common case) may run between the Transforming
and Optimizing phases, and Play mode goes through the same chain.

## Route the output of a diagnosis

While diagnosing a build, the two output channels have different
jobs. The build report is a set of claims about the author's
configuration: every entry spends the reader's attention, and a
report that lists things that are not problems stops being read,
so it carries only the defects the product actually claims (Error
Reporting). Diagnostic detail — traces of what a pass saw and
did, and records that claim nothing about the configuration —
goes to the Unity console log instead. This routing is a
diagnosis-time practice for development, not a reporting policy
for the shipped product; it is also the boundary of the Debug.Log
prohibition (SKILL.md NEVER #1), which forbids the log as the
channel for reporting a build problem to the author, not as a
diagnostic trace while developing.

## Design the debug log before the failure report

A pass or tool runs on the author's avatar, in the author's
project, on inputs the developer does not have. When it fails
there, the report is the only evidence, so its debug log is
designed before the first failure report, not fields added in
reaction to one: a field added after a report
arrives one round trip at a time, and the reporter repeats the
same reproduction for every field that was not designed in
advance. The log is a third channel beside the build report and
the console: written to one file the reporter sends as the whole
submission, enabled by the author when a report is needed, and
never the channel that reports a configuration defect (Error
Reporting). Decide
what to verify first, from each viewpoint, and give every
failure mode evidence that separates it from the others:

- Result: wrong, incomplete, or different from the reference.
- Time: slow overall, slow in one stage, slow only for later
  items, slow only with a setting on.
- Accumulation: retained data, cache, or memory growing per
  item or per run.
- Stall: never completes, blocks the Editor, or waits on a
  dialog.
- State: stale cache, retained data from a previous input,
  output not updated when the input changed, output overwritten
  when it did not.
- Silence: fallback taken, input rejected, or work skipped
  without a record.
- Environment: version, platform, parallelism, scale, or input
  size changing the behaviour.
- Evidence itself: premises missing from the report, records
  lost when the run does not complete, or a log that cannot be
  analysed without reading all of it.

The log form that carries that evidence:

- A header per run with every premise: plugin, NDMF, Modular
  Avatar and VRChat SDK versions, Unity version, platform, the
  entry point taken (manual build, automated build, Play mode,
  tool window), the component settings, and the input sizes the
  numbers below are read against.
- Stages split at candidate-cause boundaries, each recording
  start, end, and elapsed time, and the resource delta across
  its boundary when resource use is a candidate cause. A
  stage-start record is written and flushed before the stage
  runs, so a stall leaves the last position reached; a stage
  that can run long emits a heartbeat with the current stage,
  elapsed time, and iteration counters.
- One typed record per line with a named event, so records are
  selected mechanically, and a summary record at the end of a
  completed run: route taken, total time, the longest stages,
  counts by event, and anomaly maxima. Analysis starts from the
  summary, the header, and the tail.
- Anomalies as numbers: counts of out-of-range results,
  rejected inputs, and fallbacks taken and why. Where the
  question is whether two runs produced the same result, the
  identity of the result is a signature over the full output,
  judged by the signature and not by appearance. Where a cache
  decides whether work is skipped, its key is verified in both
  directions: it changes for every change that affects the
  result and does not change for changes that do not.

A failure mode with no separating evidence in this form is an
incomplete design: add the record before shipping, because
after the report arrives the only remaining move is another
round trip.
