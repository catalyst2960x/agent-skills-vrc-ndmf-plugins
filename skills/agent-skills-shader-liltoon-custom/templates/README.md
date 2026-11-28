# Templates

Worked sample code for the forms the references describe. Each file
is self-contained: the situation it applies to, what it requires,
then the code, tagged at the top of the block with where the code
runs. The code is the form the mechanism takes in shipped work,
trimmed to the mechanism.

| File | Content |
| --- | --- |
| [custom-inspector.md](custom-inspector.md) | A derived custom inspector with one section: the language-initialisation guard in `LoadCustomProperties`, the section menu (copy, paste, paste with texture, reset, manual) reading and writing through the Material, the feature toggle drawn from the Material's value, and the property rows drawn through the label routes that switch to the property name on Alt |
| [compiled-size.md](compiled-size.md) | The compiled-size patterns for a fragment evaluation in `custom_insert.hlsl`, chaptered with code: shared values computed once, a shared evaluation hoisted, culls combined at the entry, a common factor folded in once, modes merged with a neutral factor, the loop bound in the condition, light branches flattened |
