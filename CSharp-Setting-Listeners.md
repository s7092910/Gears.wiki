# C# Setting Listeners

Instead of finding each setting and subscribing to its events by hand, tag static methods with an
attribute naming the setting, then hand the class to `RegisterSettingsListeners`. Namespace:
`GearsAPI.Attributes`.

## The attributes

```csharp
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public abstract class SettingListenerAttribute : Attribute
{
    public string SettingPath { get; }
}

public sealed class OnValueChangedAttribute : SettingListenerAttribute   // SettingValue changed (the player saved)
public sealed class OnSelectedAttribute : SettingListenerAttribute       // SelectedValue changed (the player clicked)
public sealed class OnSettingChangedAttribute : SettingListenerAttribute // the setting was applied
```

Each takes the setting path as its only argument. A null or empty path throws
`ArgumentException` from the attribute constructor, which surfaces the first time the class is
inspected.

## Paths

| Settings | Format | Segments |
|---|---|---|
| Global | `"TabName.CategoryName.SettingName"` | exactly 3 |
| World | `"CategoryName.SettingName"` | exactly 2 |

The names are the `name` attributes from `ModSettings.xml` (or the names you passed to
`Create…`), not the display keys.

## Registering

```csharp
public void OnGlobalSettingsLoaded(IModGlobalSettings modSettings)
{
    modSettings.RegisterSettingsListeners(typeof(MyGlobalListeners));
}

public void OnWorldSettingsLoaded(IModWorldSettings worldSettings)
{
    worldSettings.RegisterSettingsListeners(typeof(MyWorldListeners));
}
```

Registration is **opt-in**: nothing scans for these attributes until you call
`RegisterSettingsListeners`. Call it from the matching `…Loaded` callback, once. Each call adds
handlers; calling it twice for the same type registers everything twice.

`RegisterSettingsListeners(null)` throws `ArgumentNullException`. Every other problem is logged
and that one listener is skipped; the rest still register.

## Method requirements

- **Static.** Public or private both work. Instance methods are not seen.
- Declared on the type you pass, or inherited from its base types.
- The signature must match the event **exactly**, parameter types included:

| Attribute | Required signature | Works on |
|---|---|---|
| `[OnValueChanged("...")]` | `static void M(IValueModSetting<T> setting, T newValue)` | Global value settings |
| `[OnSelected("...")]` | `static void M(IValueModSetting<T> setting, T newValue)` | Global and World value settings |
| `[OnSettingChanged("...")]` | `static void M(IGlobalModSetting setting)` | Global settings, including Color and Binding |

`T` is the setting's value type: `int` for an `int` slider, `bool` for a `bool` switch,
`UnityEngine.Color` for a colour, your enum for an enum selector. The first parameter is
`IValueModSetting<T>`, not `IGlobalValueSetting<T>` or `ISliderGlobalSetting<T>`; a more derived
parameter type does not match.

A method may carry several attributes, so one method can listen to several settings.

## Example

```csharp
using GearsAPI.Attributes;
using GearsAPI.Settings;
using GearsAPI.Settings.Global;
using UnityEngine;

public static class MyGlobalListeners
{
    [OnValueChanged("General.Display.HudScale")]
    private static void HudScaleSaved(IValueModSetting<float> setting, float newValue)
    {
        MyHud.Scale = newValue;
    }

    [OnSelected("General.Display.HudScale")]
    private static void HudScalePreview(IValueModSetting<float> setting, float newValue)
    {
        MyHud.PreviewScale(newValue);
    }

    [OnValueChanged("General.Display.Units")]
    private static void UnitsSaved(IValueModSetting<string> setting, string newValue)
    {
        MyHud.Units = newValue;
    }

    [OnValueChanged("Colors.HUD.Accent")]
    private static void AccentSaved(IValueModSetting<Color> setting, Color newValue)
    {
        MyHud.Accent = newValue;
    }

    [OnSettingChanged("General.Display.HudScale")]
    [OnSettingChanged("General.Display.Units")]
    private static void AnythingApplied(IGlobalModSetting setting)
    {
        MyHud.Redraw();
    }
}

public static class MyWorldListeners
{
    // Only OnSelected exists on world settings; it fires while the host picks values.
    [OnSelected("Zombies.SpawnMultiplier")]
    private static void SpawnPreview(IValueModSetting<int> setting, int newValue)
    {
    }
}
```

## Log lines when something is off

All from `[Gears]`, all skip just that listener:

| Message | Cause |
|---|---|
| `[OnValueChangedAttribute("…")] on 'Ns.Type.Method' must use the format "tabName.CategoryName.SettingName". Skipping registration of listener.` | wrong number of path segments (world: `"CategoryName.SettingName"`) |
| `[OnValueChangedAttribute] on 'Ns.Type.Method' references unknown setting "…". Skipping registration of listener.` | no setting at that path |
| `[OnSettingChanged("…")] on '…' targets a setting that does not support OnSettingChanged (only global settings expose it). Skipping registration of listener.` | `[OnSettingChanged]` on a world path |
| `[OnValueChangedAttribute("…")] on '…' targets a setting that does not expose an 'OnValueChanged' event. Skipping registration of listener.` | `[OnValueChanged]` on a world setting, or either value attribute on a Binding |
| `[OnValueChangedAttribute] on '…' has an invalid signature, skipping registration of listener. Expected: static Void Method(IValueModSetting`1, Int32).` | wrong parameter types, wrong count, non-void return, or not static |
