# Template: Compiled-size patterns in the insert file

## When it applies

A custom feature evaluates in the fragment shader through
`custom_insert.hlsl`. The insert file is substituted into every pass
of every container in the family, so the evaluation's compiled size
is paid once per program. Helper functions are inlined: every
instruction in a helper lands at each call site, and call sites
inside a loop or a per-fragment hook body make that body most of the
program. Three things decide how large it gets: the arithmetic
itself, duplicated instruction sequences, and control-flow
scaffolding (compares, branches, block boundaries).

Each chapter below is one pattern. The code is split completely
into the anti-pattern and the pattern, as separate blocks. After
the pair, the chapter states what the pattern buys (its merit),
what it costs and where it applies (its demerit and range), and the
anti-pattern as a Never. The fragments are slices of one running
example — a distance-attenuated field with two modes and a short
step loop — in the order the assembled evaluation introduces its
values. The chapters are independent; the last one gives the order
to apply them in.

## Requirements

- The feature's properties are declared in
  `lilCustomShaderProperties.lilblock` with their
  `LIL_CUSTOM_PROPERTIES` counterparts (Properties).
- The entry function is called from a fragment hook in the forward
  pass (for example `BEFORE_MAIN`); the insert file itself only
  defines the functions.

## Compute shared values once, in the caller

A value derived in two or more places in the hot region is computed
once, by the caller, and passed to the helpers as an argument. The
compiler's common-subexpression elimination works within a block;
it does not merge identical computations sitting in separate
functions or branch bodies, so the sharing has to be structural.
When the squared length already exists, normalisation is a multiply
by its `rsqrt`, not a second length-and-divide.

Anti-pattern — every helper re-derives the same values from the
same inputs:

```hlsl
// [Shader: fragment]
float CustomFieldAttenuation(float3 worldPos)
{
    float3 dir = _CustomFieldCenter.xyz - worldPos;
    float sqDist = dot(dir, dir);
    // falloff from sqDist
}
float3 CustomFieldDirection(float3 worldPos)
{
    float3 dir = _CustomFieldCenter.xyz - worldPos;
    return dir * rsqrt(dot(dir, dir));
}
```

Pattern — the caller derives them once and passes them in:

```hlsl
// [Shader: fragment]
float3 dir = _CustomFieldCenter.xyz - fd.positionWS;
float sqDist = max(dot(dir, dir), 1e-6);
float3 dirN = dir * rsqrt(sqDist);
float atten = CustomFieldAttenuation(sqDist);
```

- **Merit** — the duplicated instruction sequences disappear at
  every call site in the hot region. Duplication is usually the
  largest of the three size sources, so this pattern usually buys
  the most.
- **Demerit and range** — the helper stops being self-contained:
  its parameters encode a caller contract (this distance is already
  clamped, this direction is already normalised), and a caller that
  passes raw values fails silently. The pattern applies where a
  value is derived in two or more places in the hot region;
  single-use helpers are outside its range and stay as they are.
- **Never** — never re-derive, inside a helper, a value the caller
  already derived from the same inputs.

## Hoist a shared evaluation above the branch

An evaluation every mode performs is done once, before the mode
selection, and its result is passed in. Data fetches follow the
same rule: a texture read or uniform element that several modes
each perform is read once, before the branch.

Anti-pattern — each mode body performs the evaluation and the
fetch itself:

```hlsl
// [Shader: fragment]
// inside CustomFieldModeA, and again inside CustomFieldModeB
float atten = CustomFieldAttenuation(sqDist);
float mask = tex2D(_CustomFieldMask, fd.uv0).r;
```

Pattern — evaluated and read once, above the branch:

```hlsl
// [Shader: fragment]
float atten = CustomFieldAttenuation(sqDist);
float mask = tex2D(_CustomFieldMask, fd.uv0).r;
float body;
if (_CustomFieldMode > 0.5) body = CustomFieldAccumulate(dirN, atten, mask);
else body = CustomFieldAccumulate(-dirN, atten, mask);
```

- **Merit** — one emitted copy of the shared evaluation, and of the
  shared fetch, instead of one per mode body.
- **Demerit and range** — the hoisted work now also runs for items
  a later, mode-specific cull would have skipped. Placement is
  below every cull that is common to all modes, and above only the
  divergent remainder; hoisting above a mode-specific cull buys
  size with wasted work on the culled items, and is a deliberate
  trade when it is made.
- **Never** — never repeat the same evaluation, or the same fetch,
  inside each mode's own body.

## Cull once, at the entry

The rejection tests sit in one combined early-out in the function
the hook calls, before any helper runs. Sequential culls with
nothing between them merge into one condition. A cull that applies
to only some modes keeps its condition explicit at the shared site,
so the set of culled modes is readable from the condition itself
rather than from which function happens to contain the test.

Anti-pattern — the same rejection test repeated inside each helper,
one branch scaffold per helper:

```hlsl
// [Shader: fragment]
float CustomFieldAccumulate(float3 dirN, float atten, float mask)
{
    if (_CustomFieldStrength <= 0.0) return 0.0;
    // accumulation
}
float CustomFieldModulationLerp(float3 dirN)
{
    if (_CustomFieldStrength <= 0.0) return 1.0;
    // modulation
}
```

Pattern — one combined early-out at the entry:

```hlsl
// [Shader: fragment]
void ApplyCustomField(inout lilFragData fd)
{
    if (_CustomFieldStrength <= 0.0 || _CustomFieldSteps <= 0) return;
    float3 dir = _CustomFieldCenter.xyz - fd.positionWS;
    if (dot(dir, dir) > _CustomFieldRange * _CustomFieldRange) return;
    // the evaluation below runs only for fragments that pass both tests
}
```

- **Merit** — the program carries one branch scaffold instead of
  one per helper, and the helpers carry no rejection tests of their
  own.
- **Demerit and range** — culls merge into one condition only when
  nothing with side effects sits between them; a cull that must run
  after a computation (the distance test above needs `dir` first)
  keeps its own return.
- **Never** — never repeat the same rejection test inside each
  helper.

## Fold a common factor in once

A factor that multiplies every accumulation term is folded into the
source value once, before the accumulation.

Anti-pattern — every accumulation term multiplied by the same
factors:

```hlsl
// [Shader: fragment]
for (int i = 0; i < _CustomFieldSteps; i++)
{
    acc += CustomFieldDensity(dirN * ((float)i / (float)_CustomFieldSteps)) * atten * mask;
}
```

Pattern — the factors folded into the base value once:

```hlsl
// [Shader: fragment]
float CustomFieldAccumulate(float3 dirN, float atten, float mask)
{
    float base = atten * mask;
    float acc = 0.0;
    for (int i = 0; i < _CustomFieldSteps; i++)
    {
        acc += base * CustomFieldDensity(dirN * ((float)i / (float)_CustomFieldSteps));
    }
    return acc / (float)_CustomFieldSteps;
}
```

- **Merit** — the factor's multiplies are paid once instead of once
  per accumulation term, at every site in the inlined region.
- **Demerit and range** — folding regroups the multiplication, so
  the result differs from applying the factor per term in the last
  bits: a visual equivalent, not a bit-identical one. The pattern
  applies to a factor common to all terms of one accumulation; a
  factor that varies per term is outside its range.
- **Never** — never multiply the same factor into each accumulation
  term separately.

## Merge near-duplicate modes with a neutral factor

Two modes whose bodies are identical except that one applies an
extra modulation are merged: the shared body is evaluated once and
multiplied by the factor, with the factor at its neutral value 1 on
the mode that lacked the modulation.

Anti-pattern — the body emitted on both branches, differing only
in the modulation multiply:

```hlsl
// [Shader: fragment]
float body;
if (_CustomFieldUseModulation > 0.5)
{
    body = CustomFieldAccumulate(dirN, atten, mask) * CustomFieldModulationLerp(dirN);
}
else
{
    body = CustomFieldAccumulate(dirN, atten, mask);
}
```

Pattern — one body, the factor at its neutral value on the mode
without the modulation:

```hlsl
// [Shader: fragment]
float modFactor = _CustomFieldUseModulation > 0.5 ? CustomFieldModulationLerp(dirN) : 1.0;
float body = CustomFieldAccumulate(dirN, atten, mask);
float result = body * modFactor;
```

- **Merit** — one of the two emitted bodies disappears.
- **Demerit and range** — the merged path routes results through
  temporaries even on the mode that used to accumulate directly,
  which costs register pressure. The merge pays when the duplicated
  body is large; a body of a few instructions is outside its range.
- **Never** — never keep two copies of a body that differ only in
  whether a modulation is applied.

## Put the loop bound in the condition

The runtime bound goes in the `for` condition, not in a test inside
a loop that iterates to the compile-time maximum.

Anti-pattern — iterate to the compile-time maximum and test the
runtime bound inside:

```hlsl
// [Shader: fragment]
[loop]
for (int i = 0; i < CUSTOM_FIELD_MAX_STEPS; i++)
{
    if (i < _CustomFieldSteps) { /* body */ }
    else { break; }
}
```

Pattern — the bound in the condition:

```hlsl
// [Shader: fragment]
[loop]
for (int i = 0; i < _CustomFieldSteps; i++)
{
    // body
}
```

- **Merit** — in a loop in the forward fragment body, the range
  this pattern applies to, the inner branch scaffold and the
  per-iteration test disappear.
- **Demerit and range** — outside that range the trade reverses:
  the insert file is substituted into every pass of every
  container, including shadow, depth, meta and the family's other
  containers, which the author does not control, and a
  runtime-bounded loop that lands in such a pass can be unrolled or
  flattened into a larger program. Where a loop must stay bounded
  in every pass it can land in, a compile-time limit with `[loop]`
  bounds the worst case instead.
- **Never** — never iterate to the compile-time maximum and test
  the runtime bound inside the loop.

## Flatten only light branches

A branch whose body is a few arithmetic instructions becomes a
select, with no branch scaffold.

Anti-pattern, first form — a branch kept around a body of two or
three scalar instructions:

```hlsl
// [Shader: fragment]
float w;
[branch]
if (atten >= 0.5) w = 1.0;
else w = atten * 2.0;
```

Pattern — a select:

```hlsl
// [Shader: fragment]
float w = atten >= 0.5 ? 1.0 : atten * 2.0;
```

Anti-pattern, second form — the reverse mistake: a branch whose
body runs a march is flattened, so the march executes for every
fragment:

```hlsl
// [Shader: fragment]
float acc = CustomFieldAccumulate(dirN, atten, mask);
float result = atten > 0.0 ? acc : 0.0;
```

Pattern — the branch stays around the expensive body:

```hlsl
// [Shader: fragment]
float result = 0.0;
if (atten > 0.0) result = CustomFieldAccumulate(dirN, atten, mask);
```

- **Merit** — the branch scaffold around a trivial body disappears.
- **Demerit and range** — flattening trades a branch for
  always-executed work, so it pays only when the body is a few
  arithmetic instructions. The test is the body's cost, not the
  branch's shape.
- **Never** — never flatten a branch whose body samples a texture
  or runs a march; the expensive work would execute for every
  fragment, including the ones the branch existed to skip.

## What does not reduce compiled size

- Fewer source lines, shorter identifiers, removed comments. None
  of these reach the compiler's output.
- Splitting or merging files. Organisation affects maintenance,
  not the inlined result.
- Micro-optimising a computation that appears once, outside the hot
  region, while a duplicated computation inside it stands.

## Order of application

1. Find the hot region: the hook body or loop the helpers inline
   into.
2. List what is computed more than once inside it, across modes and
   helpers, and share those first; duplicated sequences are usually
   the largest of the three sources.
3. Then remove scaffolding: shared culls to the entry, loop bounds
   into conditions, trivial branches flattened.
4. Judge the result by compiled size and variant count, never by a
   source-line delta.
