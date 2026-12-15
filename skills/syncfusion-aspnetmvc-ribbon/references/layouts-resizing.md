# Layouts & Resizing — Syncfusion ASP.NET MVC Ribbon

## Table of Contents
- [Classic Layout](#classic-layout)
- [Simplified Layout](#simplified-layout)
- [Overflow Priority for Items](#overflow-priority-for-items)
- [Minimized State](#minimized-state)
- [Show/Hide Layout Switcher](#showhide-layout-switcher)
- [Resizing Behavior](#resizing-behavior)

---

## Classic Layout

The default layout. Items are organized in multi-row groups with Large/Medium/Small sizes.

```cshtml
@using Syncfusion.EJ2.Ribbon

@Html.EJS().Ribbon("ribbon").ActiveLayout(RibbonLayout.Classic).Tabs(tab =>
{
    tab.Header("Home").Groups(group =>
    {
        group.Header("Clipboard").Collections(collection =>
        {
            collection.Items(items =>
            {
                items.Type(RibbonItemType.Button).ButtonSettings(button =>
                {
                    button.IconCss("e-icons e-paste").Content("Paste");
                }).Add();
            }).Add();
            collection.Items(items =>
            {
                items.Type(RibbonItemType.Button).ButtonSettings(button =>
                {
                    button.IconCss("e-icons e-cut").Content("Cut");
                }).Add();
                items.Type(RibbonItemType.Button).ButtonSettings(button =>
                {
                    button.IconCss("e-icons e-copy").Content("Copy");
                }).Add();
            }).Add();
        }).Add();
    }).Add();
}).Render()
```

`ActiveLayout` defaults to `Classic` — you can omit it for the default behavior.

### Item Sizes in Classic Layout

Items in Classic layout appear in three sizes controlled by `AllowedSizes`:

| Size | Appearance |
|---|---|
| `Large` | Large icon + text below |
| `Medium` | Small icon + text beside |
| `Small` | Small icon only |

On resize, items transition: `Large → Medium → Small` (shrink), `Small → Medium → Large` (expand).

```cshtml
collection.Items(item =>
{
    item.Type(RibbonItemType.SplitButton).AllowedSizes(RibbonItemSize.Large).SplitButtonSettings(sb =>
    {
        sb.IconCss("e-icons e-paste").Content("Paste").Items(pasteOptions);
    }).Add();
}).Add();
collection.Items(item =>
{
    item.Type(RibbonItemType.Button).AllowedSizes(RibbonItemSize.Medium).ButtonSettings(b =>
    {
        b.IconCss("e-icons e-cut").Content("Cut");
    }).Add();
    item.Type(RibbonItemType.Button).AllowedSizes(RibbonItemSize.Small).ButtonSettings(b =>
    {
        b.IconCss("e-icons e-copy").Content("Copy");
    }).Add();
}).Add();
```

### Group Orientation in Classic Layout

**Column (default)** — items stacked vertically. Rules:
- 1 large item per collection, OR
- Up to 3 medium/small items per collection
- Two large items in the same collection auto-convert to medium

**Row** — items arranged horizontally. Rules:
- Max 3 collections per group
- Any number of items per collection

```cshtml
// Column group
group.Header("Clipboard").Orientation(ItemOrientation.Column).Collections(...).Add();

// Row group — good for font controls
group.Header("Font").Orientation(ItemOrientation.Row).GroupIconCss("e-icons e-bold").Collections(collection =>
{
    collection.Items(items =>
    {
        items.Type(RibbonItemType.ComboBox).ComboBoxSettings(cb =>
        {
            cb.DataSource(fontStyle).Index(3).AllowFiltering(true).Width("150px");
        }).Add();
        items.Type(RibbonItemType.ComboBox).ComboBoxSettings(cb =>
        {
            cb.DataSource(fontSize).Index(3).Width("65px");
        }).Add();
    }).Add();
    collection.Items(items =>
    {
        items.Type(RibbonItemType.Button).AllowedSizes(RibbonItemSize.Small).ButtonSettings(b =>
        {
            b.IconCss("e-icons e-bold").IsToggle(true);
        }).Add();
        items.Type(RibbonItemType.Button).AllowedSizes(RibbonItemSize.Small).ButtonSettings(b =>
        {
            b.IconCss("e-icons e-italic").IsToggle(true);
        }).Add();
    }).Add();
}).Add();
```

---

## Simplified Layout

All items and groups are arranged in a single row. Groups can overflow into individual popups or a shared popup.

```cshtml
@Html.EJS().Ribbon("ribbon").ActiveLayout(RibbonLayout.Simplified).Tabs(tab =>
{
    tab.Header("Home").Groups(group =>
    {
        group.Header("Clipboard").Collections(collection =>
        {
            collection.Items(items =>
            {
                items.Type(RibbonItemType.Button).ButtonSettings(button =>
                {
                    button.IconCss("e-icons e-paste").Content("Paste");
                }).Add();
            }).Add();
            collection.Items(items =>
            {
                items.Type(RibbonItemType.Button).ButtonSettings(button =>
                {
                    button.IconCss("e-icons e-cut").Content("Cut");
                }).Add();
                items.Type(RibbonItemType.Button).ButtonSettings(button =>
                {
                    button.IconCss("e-icons e-copy").Content("Copy");
                }).Add();
            }).Add();
        }).Add();
    }).Add();
}).Render()
```

Resize order in Simplified layout: `Medium → Small` (shrink), `Small → Medium` (expand).

### Group Overflow in Simplified Layout

Use `EnableGroupOverflow(true)` to give a group its own overflow popup when space is insufficient. Without it, overflowing items go to a shared popup at the right end of the tab.

```cshtml
group.Header("Font").Orientation(ItemOrientation.Row).GroupIconCss("e-icons e-bold")
    .EnableGroupOverflow(true)
    .Collections(collection =>
    {
        // items that may overflow go here
    }).Add();
```

### Overflow Priority for Items

The `OverflowPriority` property (on a Ribbon item, applies to every item type) sets the order in which eligible Ribbon items move from the line into overflow as the width decreases.

**When it applies:** only in the **Simplified** layout when **at least one group in the tab has `EnableGroupOverflow`** enabled. Then group-level `Priority` does not decide item overflow order. If no group enables group overflow, `OverflowPriority` is ignored and group `Priority` decides the order in which groups move into overflow in the Simplified layout.

**Eligibility:** only items whose `DisplayOptions` is `Auto` or `Simplified | Overflow` can move into overflow. Items from groups with `EnableGroupOverflow` go to that group's popup; items from other groups go to the tab's common overflow popup.

**`RibbonOverflowPriority` values** (higher numeric value leaves the line first):

| Priority | Value | Behavior |
| --- | --- | --- |
| `OverflowFirst` | `5` (default) | Moves into overflow first. |
| `Low` | `4` | After all `OverflowFirst` items. |
| `Medium` | `3` | After all `Low` items. |
| `High` | `2` | After all `Medium` items. |
| `Critical` | `1` | Stays on the line while any non-critical item remains. |

- Same priority: the **rightmost** item moves into overflow first.
- **Invalid value** (non-integer or outside `1`-`5`): treated as `RibbonOverflowPriority.OverflowFirst`.

```cshtml
items.Type(RibbonItemType.Button)
    .OverflowPriority(RibbonOverflowPriority.High)
    .ButtonSettings(button => button.Content("Undo").IconCss("e-icons e-undo"))
    .Add();
```

Use the Simplified active layout and `EnableGroupOverflow(true)` on the groups.

**Narrowing and widening:**
- Narrowing: eligible items overflow in the order above; `Critical` items stay on the line until all non-critical items have overflowed.
- When the Ribbon keeps shrinking, it switches to the **common overflow popup**: items in group overflow popups move into it and `Critical` items begin moving into it.
- Widening: `Critical` items return first. At the width where it switched, the group overflow popups are rebuilt before the rest return; the remaining items return in reverse priority order (`High`, `Medium`, `Low`, `OverflowFirst`) only when there is enough space; same priority: the **leftmost** returns first.

**Default-priority groups:** when no item in a group has a non-default `OverflowPriority` (all `OverflowFirst`), the group is a default priority group. If `EnableGroupOverflow` is on and no item of the group remains on the line, the group overflow button is removed; the last item and the items in the group overflow popup move into the tab's common overflow popup.

**`OverflowPriority` vs group `Priority`:** `RibbonItem.OverflowPriority` is item-level and controls item overflow order in Simplified layout when at least one group has group overflow enabled. `RibbonGroup.Priority` is group-level and controls group collapse/expand order in Classic layout and group overflow order in Simplified layout when no group enables group overflow.

---

## Minimized State

When minimized, only tab headers are visible. Clicking a tab header temporarily expands the ribbon. Double-clicking a tab header also toggles minimized state at runtime.

```cshtml
@Html.EJS().Ribbon("ribbon").IsMinimized(true).Tabs(...).Render()
```

Default: `IsMinimized` is `false`.

---

## Show/Hide Layout Switcher

The layout switcher button lets users toggle between Classic and Simplified at runtime. Hide it with `HideLayoutSwitcher(true)`.

```cshtml
@Html.EJS().Ribbon("ribbon").HideLayoutSwitcher(false).Tabs(...).Render()
```

Toggle dynamically via JavaScript:
```javascript
function OnChange(args) {
    var ribbonObj = document.getElementById('ribbon').ej2_instances[0];
    ribbonObj.hideLayoutSwitcher = !args.checked;
}
```

Default: `HideLayoutSwitcher` is `false` (switcher is visible).

---

## Resizing Behavior

### AllowedSizes — Lock Item Size

Prevents an item from changing size during resize. If set, item stays at that size regardless of available space.

```cshtml
items.Type(RibbonItemType.Button).AllowedSizes(RibbonItemSize.Large)   // always Large
items.Type(RibbonItemType.Button).AllowedSizes(RibbonItemSize.Medium)  // always Medium
items.Type(RibbonItemType.Button).AllowedSizes(RibbonItemSize.Small)   // always Small
```

### ActiveSize — Initial Display Size

Sets the starting size of an item before any resize event. Automatically updated by the ribbon's resize logic based on `AllowedSizes` constraints.

Default: `Medium`

```cshtml
// Item starts large but can shrink during resize
items.Type(RibbonItemType.Button).ActiveSize(RibbonItemSize.Large)
    .ButtonSettings(b => { b.IconCss("e-icons e-paste").Content("Paste"); }).Add();
```
