# Template: Installing a generated menu by decomposition

## When it applies

A generated menu is installed through Modular Avatar components,
and the product cannot assume an author-placed installer —
including the case where a build pass stores the bundle itself.
Requiring the author to add an installer instead breaks setups
where the component already sits inside an existing menu
structure; decomposing the menu into Menu Items places it where
the component is, and the decomposition supplies the installer
that makes Modular Avatar visit them.

## Requirements

- Menu installation is entered through a
  ModularAvatarMenuInstaller: with no installer anywhere on the
  avatar, menu components are not visited at all. Every route
  therefore ends with an installer on the target GameObject.
- An installer by itself installs nothing: an installer with no
  menu to append and no menu source on its GameObject is skipped
  at registration. Collection under a node reaches the node's
  direct children only, so what an installer is to visit sits on
  its own GameObject or among its direct children.
- If the GameObject has a ModularAvatarMenuInstaller with no
  menu to append yet, the generated VRCExpressionsMenu asset —
  or its parent menu, for a menu that has one — is assigned as
  the installer's menu to append. An installer that already
  carries a menu is the author's installation, not a slot:
  overwriting its menuToAppend loses the author's menu, so
  that case decomposes instead, and the generated items are
  visited through the existing installer. The same holds for
  a Menu Item or Menu Group already on the GameObject: the
  decomposition does not reuse and overwrite an existing
  component's control; it places its own items as children,
  where collection reaches them, or reports the contention.
- Otherwise, the menu is decomposed into
  ModularAvatarMenuItem components whose Control fields are deep
  copies of the generated menu's controls, and an installer with
  no menu to append is placed on the same GameObject: the
  installer makes Modular Avatar visit the menu source — the
  items, or the group — on its GameObject.
  - A single-control menu becomes one Menu Item on the GameObject
    itself.
  - A menu with a parent makes the GameObject's own Menu Item a
    submenu over children: its control is the parent's single
    submenu control, its menu source is Children, and each
    control becomes a child GameObject with its own Menu Item.
  - A multi-control menu without a parent puts a
    ModularAvatarMenuGroup on the GameObject and one child Menu
    Item per control.
- The inspector mirrors this logic when advising the author: a
  component placed under a Menu Item submenu, a Menu Group, or
  another menu generator is visited through that structure and
  needs no installer of its own; anywhere else, the generated
  installation supplies the installer, so the author adds
  nothing.

## Skeleton

```csharp
// [Editor]
// Installation: the asset route when an installer is present,
// decomposition otherwise. The decomposition covers the three
// cases: single control, submenu over children, and group.
void InstallMenu(GameObject target, Bundle bundle)
{
    if (target.TryGetComponent<ModularAvatarMenuInstaller>(out var installer)
        && installer.menuToAppend == null)
    {
        installer.menuToAppend = bundle.ParentMenu ?? bundle.Menu;
        return;
    }
    // The decomposition route still ends with an installer:
    // with nothing to append, it makes Modular Avatar visit
    // the items and the group on this GameObject.
    if (target.GetComponent<ModularAvatarMenuInstaller>() == null)
        target.AddComponent<ModularAvatarMenuInstaller>();
    if (bundle.ParentMenu == null && bundle.Menu.controls.Count > 1)
    {
        if (target.GetComponent<ModularAvatarMenuGroup>() == null)
            target.AddComponent<ModularAvatarMenuGroup>();
        foreach (var control in bundle.Menu.controls) AddChildItem(target, control);
        return;
    }
    var item = target.AddComponent<ModularAvatarMenuItem>();
    var firstControl = (bundle.ParentMenu ?? bundle.Menu).controls[0];
    item.label = firstControl.name;
    item.automaticValue = false;
    item.Control = CopyControl(firstControl);
    if (bundle.ParentMenu != null)
    {
        item.MenuSource = SubmenuSource.Children;
        item.menuSource_otherObjectChildren = null;
        foreach (var control in bundle.Menu.controls) AddChildItem(target, control);
    }
    else
    {
        // A single submenu control keeps its menu asset: the
        // source is stated explicitly, not left to the field's
        // default value.
        item.MenuSource = SubmenuSource.MenuAsset;
        item.menuSource_otherObjectChildren = null;
    }
}

void AddChildItem(GameObject parent, VRCExpressionsMenu.Control control)
{
    var child = new GameObject(control.name);
    child.transform.SetParent(parent.transform);
    var item = child.AddComponent<ModularAvatarMenuItem>();
    item.label = control.name;
    item.automaticValue = false;
    item.Control = CopyControl(control);
    // A child that is itself a submenu keeps its menu asset
    // through the explicit source; decomposed children are
    // the parent item's route, not this one's.
    item.MenuSource = SubmenuSource.MenuAsset;
    item.menuSource_otherObjectChildren = null;
}

// The copy is the product's own helper: Control has no copy
// method in the SDK or the frameworks.
VRCExpressionsMenu.Control CopyControl(VRCExpressionsMenu.Control source)
{
    return new VRCExpressionsMenu.Control
    {
        name = source.name,
        icon = source.icon,
        type = source.type,
        parameter = source.parameter == null ? null
            : new VRCExpressionsMenu.Control.Parameter { name = source.parameter.name },
        value = source.value,
        style = source.style,
        subMenu = source.subMenu,
        // Deep copies: the arrays' elements are mutable, and a
        // shallow copy would let later edits to the generated
        // menu rewrite the installed control, or the reverse.
        subParameters = source.subParameters?
            .Select(p => new VRCExpressionsMenu.Control.Parameter { name = p.name }).ToArray(),
        labels = source.labels?
            .Select(l => new VRCExpressionsMenu.Control.Label { name = l.name, icon = l.icon }).ToArray(),
    };
}
```
