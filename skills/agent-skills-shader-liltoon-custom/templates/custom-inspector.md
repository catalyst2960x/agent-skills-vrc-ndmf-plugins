# Template: Derived custom inspector

## When it applies

A custom shader ships an inspector derived from `lilToonInspector`
with one or more custom sections, and each section carries the stock
section's furniture: a foldout, a section menu (copy, paste, paste
with texture, reset, manual), and a feature toggle that disables the
section's rows. The template's stock implementation draws the
properties but does not carry three forms the furniture needs: the
language load is not guarded against an earlier `LoadCustomLanguage`
call in the session, the menu's own value writes do not reach the
Material when they go through the `MaterialProperty` fields alone,
and a toggle drawn from a `MaterialProperty` shows a value the
Material does not hold. This skeleton carries all three forms.

## Requirements

- The section's properties are declared in
  `lilCustomShaderProperties.lilblock`, the feature toggle among them
  as a dedicated int property with `[MaterialToggle]`, phrased as a
  disable flag in this skeleton.
- The package carries its language file in its Editor folder and
  passes that file's GUID to `LoadCustomLanguage`.
- `ReplaceToCustomShaders` is filled for the package's variant set
  (Custom Inspector: Render-mode switching); the skeleton marks the
  call, the lookup table itself follows the container set.

## Skeleton

```csharp
// [Editor: custom inspector]
using UnityEditor;
using UnityEngine;

public class CustomInspector : lilToonInspector
{
    private MaterialProperty _customDisableFeature;
    private MaterialProperty _customStrength;
    private MaterialProperty _customMask;
    private bool _displayFeature = true;

    private static bool _clipboardFilled;
    private static float _clipboardDisableFeature;
    private static float _clipboardStrength;
    private static Texture _clipboardMask;
    private static Vector2 _clipboardMaskScale;
    private static Vector2 _clipboardMaskOffset;

    protected override void LoadCustomProperties(MaterialProperty[] props, Material material)
    {
        isCustomShader = true;
        ReplaceToCustomShaders();
        isShowRenderMode = !material.shader.name.Contains("Optional");
        if (lilLanguageManager.sRenderingModeList == null) lilLanguageManager.UpdateLanguage();
        LoadCustomLanguage("<language file GUID>");
        _customDisableFeature = FindProperty("_CustomDisableFeature", props);
        _customStrength = FindProperty("_CustomStrength", props);
        _customMask = FindProperty("_CustomMask", props);
    }

    protected override void DrawCustomProperties(Material material)
    {
        EditorGUILayout.BeginVertical(lilEditorGUI.boxOuter);
        _displayFeature = Foldout(GetLoc("sCustomFeature"), "", _displayFeature);
        DrawSectionMenuButton(material);
        if (_displayFeature)
        {
            EditorGUILayout.BeginVertical(lilEditorGUI.boxInnerHalf);
            bool disabled = DrawDisableToggle(GetLoc("sCustomDisableFeature"), _customDisableFeature, material);
            using (new EditorGUI.DisabledScope(disabled))
            {
                lilEditorGUI.LocalizedProperty(m_MaterialEditor, _customStrength, GetLoc("sCustomStrength"));
                m_MaterialEditor.ShaderProperty(_customMask, lilLanguageManager.GetDisplayName(_customMask));
            }
            EditorGUILayout.EndVertical();
        }
        EditorGUILayout.EndVertical();
    }

    private void DrawSectionMenuButton(Material material)
    {
        Rect rect = GUILayoutUtility.GetLastRect();
        rect.x += rect.width - 24;
        rect.width = 24;
        if (GUI.Button(rect, EditorGUIUtility.IconContent("_Popup"), middleButton))
        {
            var menu = new GenericMenu();
            menu.AddItem(new GUIContent(GetLoc("sCopy")), false, () => CopySection(material));
            menu.AddItem(new GUIContent(GetLoc("sPaste")), false, () => PasteSection(material, false));
            menu.AddItem(new GUIContent(GetLoc("sPasteWithTexture")), false, () => PasteSection(material, true));
            menu.AddItem(new GUIContent(GetLoc("sReset")), false, () => ResetSection(material));
            menu.AddItem(new GUIContent(GetLoc("sOpenManual")), false,
                () => Application.OpenURL(GetLoc("sManualURL") + "<anchor of the closest stock section>"));
            menu.ShowAsContext();
        }
    }

    private void CopySection(Material material)
    {
        _clipboardDisableFeature = material.GetFloat(_customDisableFeature.name);
        _clipboardStrength = material.GetFloat(_customStrength.name);
        _clipboardMask = material.GetTexture(_customMask.name);
        _clipboardMaskScale = material.GetTextureScale(_customMask.name);
        _clipboardMaskOffset = material.GetTextureOffset(_customMask.name);
        _clipboardFilled = true;
    }

    private void PasteSection(Material material, bool withTexture)
    {
        if (!_clipboardFilled) return;
        _customDisableFeature.floatValue = _clipboardDisableFeature;
        WritePropToMaterial(material, _customDisableFeature);
        _customStrength.floatValue = _clipboardStrength;
        WritePropToMaterial(material, _customStrength);
        if (withTexture)
        {
            _customMask.textureValue = _clipboardMask;
            _customMask.textureScaleAndOffset = new Vector4(
                _clipboardMaskScale.x, _clipboardMaskScale.y,
                _clipboardMaskOffset.x, _clipboardMaskOffset.y);
            WritePropToMaterial(material, _customMask);
        }
    }

    private void ResetSection(Material material)
    {
        ResetProp(material, _customDisableFeature);
        ResetProp(material, _customStrength);
        ResetProp(material, _customMask);
    }

    private static void ResetProp(Material material, MaterialProperty prop)
    {
        int index = material.shader.FindPropertyIndex(prop.name);
        switch (prop.type)
        {
            case MaterialProperty.PropType.Float:
            case MaterialProperty.PropType.Range:
                prop.floatValue = material.shader.GetPropertyDefaultFloatValue(index); break;
            case MaterialProperty.PropType.Int:
                prop.intValue = (int)material.shader.GetPropertyDefaultFloatValue(index); break;
            case MaterialProperty.PropType.Color:
            case MaterialProperty.PropType.Vector:
                prop.vectorValue = material.shader.GetPropertyDefaultVectorValue(index); break;
            case MaterialProperty.PropType.Texture:
                prop.textureValue = null; break;
        }
        WritePropToMaterial(material, prop);
    }

    private static void WritePropToMaterial(Material material, MaterialProperty prop)
    {
        switch (prop.type)
        {
            case MaterialProperty.PropType.Float:
            case MaterialProperty.PropType.Range:
                material.SetFloat(prop.name, prop.floatValue); break;
            case MaterialProperty.PropType.Int:
                material.SetInt(prop.name, prop.intValue); break;
            case MaterialProperty.PropType.Color:
                material.SetColor(prop.name, prop.colorValue); break;
            case MaterialProperty.PropType.Vector:
                material.SetVector(prop.name, prop.vectorValue); break;
            case MaterialProperty.PropType.Texture:
                material.SetTexture(prop.name, prop.textureValue);
                material.SetTextureScale(prop.name, new Vector2(prop.textureScaleAndOffset.x, prop.textureScaleAndOffset.y));
                material.SetTextureOffset(prop.name, new Vector2(prop.textureScaleAndOffset.z, prop.textureScaleAndOffset.w));
                break;
        }
        EditorUtility.SetDirty(material);
    }

    private bool DrawDisableToggle(string label, MaterialProperty prop, Material material)
    {
        bool on = material.GetFloat(prop.name) == 0f;
        bool newOn = EditorGUILayout.ToggleLeft(label, on);
        if (newOn != on)
        {
            prop.floatValue = newOn ? 0f : 1f;
            material.SetFloat(prop.name, prop.floatValue);
            EditorUtility.SetDirty(material);
        }
        return !newOn;
    }
}
```

## Property names on Alt

While Alt is held, lilToon's inspector shows property names in
place of labels on the rows whose labels pass through lilToon's
label resolution. The skeleton's two rows show the two routes: the
strength row is drawn with `lilEditorGUI.LocalizedProperty` (the
overload that takes a label), and the mask row's label is resolved
through `lilLanguageManager.GetDisplayName(MaterialProperty)`
(`GetDisplayLabel` resolves the same way). The section heading and
the toggle take their labels from `GetLoc` strings drawn directly,
so they do not switch; the distinction is stated in full in the
Custom Inspector reference (The Alt label switch).
