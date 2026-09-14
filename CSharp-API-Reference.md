# C# API Reference

Every public type in `GearsAPI.dll` 3.0.0, one section per type, laid out the way the .NET API
browser does it: a **Definition** (namespace, assembly, declaration, inheritance), then tables for
**Fields**, **Properties**, **Methods** and **Events** with a description of each member. Methods
are listed by name and parameter types; overloads get one row each.

Members inherited from a base interface are not repeated. Every GearsAPI type named on an
*Implements*, *Derived* or *Inheritance* line links to its own section, so follow those to find
them. Game and .NET types (`Mod`, `IModApi`, `PlayerAction`, `Color`, `Attribute`) are not linked.

## Contents

**GearsAPI**
[`GearsApi`](#gearsapi-class)

**GearsAPI.Settings**
[`GearsSettingsManager`](#gearssettingsmanager-class) ·
[`IGearsMod`](#igearsmod-interface) ·
[`IGearsModApi`](#igearsmodapi-interface) ·
[`IModSetting`](#imodsetting-interface) ·
[`OnSettingEnabledEvent`](#onsettingenabledevent-delegate) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`ValueSelectedEvent<T>`](#valueselectedeventt-delegate) ·
[`SettingRestartScope`](#settingrestartscope-enum)

**GearsAPI.Settings.Base**
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`ISelectorSettingBase`](#iselectorsettingbase-interface) ·
[`ISliderSettingBase`](#islidersettingbase-interface) ·
[`ISwitchSettingBase`](#iswitchsettingbase-interface) ·
[`ISwitchSettingBase.SelectedButton`](#iswitchsettingbaseselectedbutton-enum)

**GearsAPI.Settings.Global**
[`IModGlobalSettings`](#imodglobalsettings-interface) ·
[`IGlobalModSettingsTab`](#iglobalmodsettingstab-interface) ·
[`IGlobalModSettingsCategory`](#iglobalmodsettingscategory-interface) ·
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`OnSettingChangedEvent`](#onsettingchangedevent-delegate) ·
[`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface) ·
[`ValueChangedEvent<T>`](#valuechangedeventt-delegate) ·
[`ISelectorGlobalSetting<T>`](#iselectorglobalsettingt-interface) ·
[`ISliderGlobalSetting<T>`](#isliderglobalsettingt-interface) ·
[`ISwitchGlobalSetting<T>`](#iswitchglobalsettingt-interface) ·
[`IColorSelectorGlobalSetting`](#icolorselectorglobalsetting-interface) ·
[`IControlBindingSetting`](#icontrolbindingsetting-interface)

**GearsAPI.Settings.World**
[`IModWorldSettings`](#imodworldsettings-interface) ·
[`IWorldModSettingsCategory`](#iworldmodsettingscategory-interface) ·
[`IWorldModSetting`](#iworldmodsetting-interface) ·
[`ISelectorWorldSetting<T>`](#iselectorworldsettingt-interface) ·
[`ISliderWorldSetting<T>`](#isliderworldsettingt-interface) ·
[`ISwitchWorldSetting<T>`](#iswitchworldsettingt-interface)

**GearsAPI.Attributes**
[`SettingPathAttribute`](#settingpathattribute-class) ·
[`SettingAttribute`](#settingattribute-class) ·
[`SettingListenerAttribute`](#settinglistenerattribute-class) ·
[`SettingOnValueChangedAttribute`](#settingonvaluechangedattribute-class) ·
[`SettingOnSelectedAttribute`](#settingonselectedattribute-class) ·
[`SettingOnChangedAttribute`](#settingonchangedattribute-class) ·
[`SettingOnEnabledAttribute`](#settingonenabledattribute-class) ·
[`SettingsSerializationProvider`](#settingsserializationprovider-class) ·
[`SettingParserAttribute`](#settingparserattribute-class) ·
[`SettingFormatterAttribute`](#settingformatterattribute-class) ·
[`SettingFactoryAttribute`](#settingfactoryattribute-class) ·
[`SettingFactoryEnumAttribute`](#settingfactoryenumattribute-class) ·
[`SettingFactoryFixedAttribute`](#settingfactoryfixedattribute-class)

---

# GearsAPI Namespace

## `GearsApi` Class

### Definition

Namespace: `GearsAPI`
Assembly: GearsAPI.dll

The game's `IModApi` entry point for `GearsAPI.dll` itself. It logs the GearsAPI version when
the game loads the assembly. Not intended for use by mods.

```csharp
public class GearsApi : IModApi
```

Inheritance: `Object` → `GearsApi`
Implements: `IModApi` (game)

### Constructors

| Name | Description |
|---|---|
| `GearsApi()` | Initializes a new instance. Called by the game's mod loader. |

### Methods

| Name | Description |
|---|---|
| `InitMod(Mod)` | Logs `[Gears API] Gears API version <version> loaded`. Implements `IModApi.InitMod`. |

---

# GearsAPI.Settings Namespace

## `GearsSettingsManager` Class

### Definition

Namespace: `GearsAPI.Settings`
Assembly: GearsAPI.dll

Static access to every mod Gears knows about, for code that wants a setting without waiting for
an [`IGearsModApi`](#igearsmodapi-interface) callback. Populated by Gears at `GameAwake`; before
that, both methods return empty results.

```csharp
public abstract class GearsSettingsManager
```

Inheritance: `Object` → `GearsSettingsManager`

### Methods

| Name | Description |
|---|---|
| `GetMods()` | Returns every loaded mod as a `List<`[`IGearsMod`](#igearsmod-interface)`>`, in the game's load order. Returns an empty list before Gears has initialised. |
| `GetGearsMod(String)` | Returns the [`IGearsMod`](#igearsmod-interface) whose `ModInfo.xml` `<Name>` equals `modName`, or `null` if there is none or Gears has not initialised. |

## `IGearsMod` Interface

### Definition

Namespace: `GearsAPI.Settings`
Assembly: GearsAPI.dll

What Gears knows about one loaded mod: the game's `Mod`, its global and world settings, and the
optional icon and banner declared in `ModInfo.xml`. Handed to
[`IGearsModApi`](#igearsmodapi-interface)`.InitMod` and returned by
[`GearsSettingsManager`](#gearssettingsmanager-class).

```csharp
public interface IGearsMod
```

### Properties

| Name | Description |
|---|---|
| `Mod` | Gets the game's `Mod` object for this mod. |
| `GlobalSettings` | Gets the mod's global settings tree as an [`IModGlobalSettings`](#imodglobalsettings-interface). Never `null`; empty for a mod that declares none. |
| `WorldSettings` | Gets the mod's world settings tree as an [`IModWorldSettings`](#imodworldsettings-interface). Never `null`; empty for a mod that declares none. |
| `BannerPath` | Gets or sets the banner image path, relative to the mod folder. Seeded from `<Banner value>` in `ModInfo.xml`. |
| `IconPath` | Gets or sets the icon image path, relative to the mod folder. Seeded from `<Icon value>` in `ModInfo.xml`. |

### Methods

| Name | Description |
|---|---|
| `HasGearsApi()` | Returns `true` if at least one [`IGearsModApi`](#igearsmodapi-interface) implementation was found in the mod's assemblies. |
| `HasGlobalSettings()` | Returns `true` if the mod has at least one global tab. |
| `HasWorldSettings()` | Returns `true` if the mod has at least one world setting. |
| `HasBanner()` | Returns `true` if `BannerPath` is set and the file exists. |
| `HasIcon()` | Returns `true` if `IconPath` is set and the file exists. |
| `SaveSettings()` | Writes the player-level saved settings file now, including this mod's current global values. Returns `true` if the file exists afterwards. |

## `IGearsModApi` Interface

### Definition

Namespace: `GearsAPI.Settings`
Assembly: GearsAPI.dll

The callback contract a C# mod implements to be told about its settings. Gears scans every
assembly of a mod for concrete classes implementing this interface, instantiates each through its
public parameterless constructor, and invokes every callback on every instance. See
[C# Getting Started](CSharp-Getting-Started) for the order and timing.

```csharp
public interface IGearsModApi
```

### Methods

| Name | Description |
|---|---|
| `InitMod(`[`IGearsMod`](#igearsmod-interface)`)` | Called at `GameAwake` after all `IGearsModApi` instances exist and before any `ModSettings.xml` is read. The settings tree is empty; create settings from code here. |
| `OnGlobalSettingsLoaded(`[`IModGlobalSettings`](#imodglobalsettings-interface)`)` | Called once every mod's `ModSettings.xml` has been parsed and the player's saved global values restored. Global values are final from here. |
| `OnWorldSettingsLoaded(`[`IModWorldSettings`](#imodworldsettings-interface)`)` | Called when a world's settings become known: on world start when hosting, when the server's settings arrive when joining, or after a reset to defaults when the server sent none. May fire more than once per session. Not called for a mod with no world settings. |

## `IModSetting` Interface

### Definition

Namespace: `GearsAPI.Settings`
Assembly: GearsAPI.dll

The members every setting shares, including categories: identity, display text, enabled state,
the change flags, preview images, and the three operations the settings window performs.

```csharp
public interface IModSetting
```

Derived:
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`IWorldModSetting`](#iworldmodsetting-interface)

### Properties

| Name | Description |
|---|---|
| `Name` | Gets the setting's identity within its category. The `name` attribute in XML. |
| `DisplayKey` | Gets the localization key for the label. Falls back to `Name` when empty. |
| `CaptionKey` | Gets or sets the localization key for the short heading in the description pane. |
| `DescriptionKey` | Gets or sets the localization key for the description text. |
| `Enabled` | Gets or sets whether the setting can be changed in the menu. Starts `true`. |
| `IsChanged` | Gets whether the selected value differs from the applied value. |
| `IsDefault` | Gets whether the applied value equals the default value. |

### Events

| Name | Description |
|---|---|
| `OnEnabled` | Occurs when `Enabled` changes to a different value. Type [`OnSettingEnabledEvent`](#onsettingenabledevent-delegate). |

### Methods

| Name | Description |
|---|---|
| `GetDisplayName()` | Returns the localized label: `Localization.Get(DisplayKey)`, or of `Name` when the key is empty. |
| `HasCaption()` | Returns `true` if `CaptionKey` is set and not whitespace. |
| `GetCaptionText()` | Returns the localized caption, or the display name when there is no caption. |
| `HasDescription()` | Returns `true` if `DescriptionKey` is set and not whitespace. |
| `GetDescriptionText()` | Returns the localized description. |
| `HasPreviews()` | Returns `true` if the setting has any preview image. |
| `GetCurrentPreview()` | Returns the image path for the selected value, or the setting's own image when none is keyed to that value. |
| `AddPreview(String)` | Sets the setting's own preview image path. The last call wins. |
| `ResetToDefault()` | Sets the selected value to the default value. The applied value is untouched. |
| `DiscardCurrentChange()` | Sets the selected value back to the applied value. |
| `ApplyCurrentChange()` | Commits the selected value as the applied value, raising `OnValueChanged` and, on a global setting, `OnSettingChanged`. |

## `OnSettingEnabledEvent` Delegate

### Definition

Namespace: `GearsAPI.Settings`
Assembly: GearsAPI.dll

Handler for [`IModSetting`](#imodsetting-interface)`.OnEnabled`. Raised only when `Enabled`
is assigned a value different from the current one.

```csharp
public delegate void OnSettingEnabledEvent(IModSetting setting, bool isEnabled);
```

### Parameters

| Name | Type | Description |
|---|---|---|
| `setting` | [`IModSetting`](#imodsetting-interface) | The setting whose enabled state changed. |
| `isEnabled` | `Boolean` | The setting's new enabled state. |

## `IValueModSetting<T>` Interface

### Definition

Namespace: `GearsAPI.Settings`
Assembly: GearsAPI.dll

A setting that holds a value of type `T`: the default, the applied value and the value currently
selected in the UI. Implemented by every Selector, Slider, Switch and Color setting.

```csharp
public interface IValueModSetting<T> : IValueModSettingBase
```

Type parameters: `T` — the value type; `int`, `float`, `string`, `bool`, `UnityEngine.Color` or an enum.

Implements:
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

Derived:
[`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface) ·
[`ISelectorWorldSetting<T>`](#iselectorworldsettingt-interface) ·
[`ISliderWorldSetting<T>`](#isliderworldsettingt-interface) ·
[`ISwitchWorldSetting<T>`](#iswitchworldsettingt-interface)

### Properties

| Name | Description |
|---|---|
| `SettingValue` | Gets or sets the applied value: what is saved to disk, returned by `modsetting()`, and what a mod should act on. Setting it to an equal value is a no-op. |
| `DefaultValue` | Gets or sets the value `ResetToDefault()` returns to. |
| `SelectedValue` | Gets or sets the value currently picked in the UI, possibly not yet applied. Setting it to an equal value is a no-op. |

### Methods

| Name | Description |
|---|---|
| `GetPreview(T)` | Returns the preview image path registered for `value`, or `null`. |
| `AddPreview(T, String)` | Registers an image to show while `value` is selected. The first image registered for a value wins. |

### Events

| Name | Description |
|---|---|
| `OnSelected` | Occurs when `SelectedValue` changes to a different value. Type [`ValueSelectedEvent<T>`](#valueselectedeventt-delegate). |

## `ValueSelectedEvent<T>` Delegate

### Definition

Namespace: `GearsAPI.Settings`
Assembly: GearsAPI.dll

Handler for [`IValueModSetting<T>`](#ivaluemodsettingt-interface)`.OnSelected`.

```csharp
public delegate void ValueSelectedEvent<T>(IValueModSetting<T> setting, T newSelectedValue);
```

### Parameters

| Name | Type | Description |
|---|---|---|
| `setting` | [`IValueModSetting<T>`](#ivaluemodsettingt-interface) | The setting whose selection changed. |
| `newSelectedValue` | `T` | The new selected value. |

## `SettingRestartScope` Enum

### Definition

Namespace: `GearsAPI.Settings`
Assembly: GearsAPI.dll

What a change to a global setting costs the player. Shown as a warning in the settings window;
Gears does not itself reload or restart anything. Used by
[`IGlobalModSetting`](#iglobalmodsetting-interface)`.RestartScope`.

```csharp
public enum SettingRestartScope
```

Inheritance: `Object` → `ValueType` → `Enum` → `SettingRestartScope`

### Fields

| Name | Value | Description |
|---|---|---|
| `None` | 0 | The change takes effect without a reload. |
| `Reload` | 1 | The change needs the world to be reloaded. |
| `Restart` | 2 | The change needs the game to be restarted. |

---

# GearsAPI.Settings.Base Namespace

## `IValueModSettingBase` Interface

### Definition

Namespace: `GearsAPI.Settings.Base`
Assembly: GearsAPI.dll

The non-generic face of a value setting, for code that handles settings without knowing their
value type: string in, string out, through the type's registered parser and formatter.

```csharp
public interface IValueModSettingBase : IModSetting
```

Implements:
[`IModSetting`](#imodsetting-interface)

Derived:
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`ISelectorSettingBase`](#iselectorsettingbase-interface) ·
[`ISliderSettingBase`](#islidersettingbase-interface) ·
[`ISwitchSettingBase`](#iswitchsettingbase-interface)

### Methods

| Name | Description |
|---|---|
| `SetSettingValueFromString(String)` | Parses `raw` with the value type's parser and assigns the applied value. An unparseable string is logged and the value is left unchanged. |
| `SetDefaultValueFromString(String)` | Parses `raw` and assigns the default value. Same failure handling. |
| `SetSelectedValueFromString(String)` | Parses `raw` and assigns the selected value. Same failure handling. |
| `GetUiFormattedSettingValue()` | Returns the applied value as the player sees it: formatted with the UI formatter, prefixed with the localization prefix and passed through `Localization.Get`. |
| `GetFormattedSelectedValue()` | Returns the selected value as the player sees it. |
| `GetSerializedFormattedSettingValue()` | Returns the applied value as written to the saved settings file and returned by `modsetting()`: formatted with the serialization formatter, no localization. |

## `ISelectorSettingBase` Interface

### Definition

Namespace: `GearsAPI.Settings.Base`
Assembly: GearsAPI.dll

The non-generic members of a Selector: how its values are displayed and stored, and selection by
position.

```csharp
public interface ISelectorSettingBase : IValueModSettingBase
```

Implements:
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

Derived:
[`ISelectorGlobalSetting<T>`](#iselectorglobalsettingt-interface) ·
[`ISelectorWorldSetting<T>`](#iselectorworldsettingt-interface)

### Properties

| Name | Description |
|---|---|
| `UiFormatter` | Gets or sets the .NET format string used when a value is shown to the player. Honoured by numeric types only. Changing it rebuilds the display strings. |
| `SerializationFormatter` | Gets or sets the .NET format string used when the value is saved or read by `modsetting()`. Numeric types only. |
| `LocalizationPrefix` | Gets or sets the text prepended to each formatted value, with no separator, before it is looked up as a localization key. Changing it rebuilds the display strings. |
| `Wrap` | Gets or sets whether stepping past the last value returns to the first. |

### Methods

| Name | Description |
|---|---|
| `GetAllowedValuesDisplay()` | Returns the allowed values as the player sees them, in the same order as the typed `GetAllowedValues()`. Built on first use and cached until the values, formatter or prefix change. |
| `SelectByIndex(Int32)` | Sets the selected value to the allowed value at `index`. Throws `ArgumentOutOfRangeException` if `index` is outside the allowed values. |

## `ISliderSettingBase` Interface

### Definition

Namespace: `GearsAPI.Settings.Base`
Assembly: GearsAPI.dll

The non-generic members of a Slider.

```csharp
public interface ISliderSettingBase : IValueModSettingBase
```

Implements:
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

Derived:
[`ISliderGlobalSetting<T>`](#isliderglobalsettingt-interface) ·
[`ISliderWorldSetting<T>`](#isliderworldsettingt-interface)

### Properties

| Name | Description |
|---|---|
| `UiFormatter` | Gets or sets the .NET format string used when the value is shown to the player. |
| `SerializationFormatter` | Gets or sets the .NET format string used when the value is saved or read by `modsetting()`. |

## `ISwitchSettingBase` Interface

### Definition

Namespace: `GearsAPI.Settings.Base`
Assembly: GearsAPI.dll

The non-generic members of a Switch: the two buttons, their text, and which one is lit.

```csharp
public interface ISwitchSettingBase : IValueModSettingBase
```

Implements:
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

Derived:
[`ISwitchGlobalSetting<T>`](#iswitchglobalsettingt-interface) ·
[`ISwitchWorldSetting<T>`](#iswitchworldsettingt-interface)

Nested types:
[`ISwitchSettingBase.SelectedButton`](#iswitchsettingbaseselectedbutton-enum)

### Properties

| Name | Description |
|---|---|
| `LocalizationPrefix` | Gets or sets the text prepended to each side's formatted value, with no separator, before it is looked up as a localization key. |

### Methods

| Name | Description |
|---|---|
| `GetLeftText()` | Returns the localized text for the left value. |
| `GetRightText()` | Returns the localized text for the right value. |
| `SelectButton(`[`SelectedButton`](#iswitchsettingbaseselectedbutton-enum)`)` | Sets the selected value to the value on that side. |
| `GetSelectedButton()` | Returns [`SelectedButton`](#iswitchsettingbaseselectedbutton-enum)`.Right` when the selected value equals the right value and not the left value; otherwise `Left`. Derived from the value on every call. |

## `ISwitchSettingBase.SelectedButton` Enum

### Definition

Namespace: `GearsAPI.Settings.Base`
Assembly: GearsAPI.dll

Which side of a Switch is lit. Nested in [`ISwitchSettingBase`](#iswitchsettingbase-interface);
write `ISwitchSettingBase.SelectedButton.Left` or add
`using static GearsAPI.Settings.Base.ISwitchSettingBase;`.

```csharp
public enum SelectedButton
```

Inheritance: `Object` → `ValueType` → `Enum` → `SelectedButton`

### Fields

| Name | Value | Description |
|---|---|---|
| `Right` | 0 | The right button, holding `RightValue`. For a `bool` switch, `true`. |
| `Left` | 1 | The left button, holding `LeftValue`. For a `bool` switch, `false`. Also the resting position when the selected value matches neither side. |

---

# GearsAPI.Settings.Global Namespace

## `IModGlobalSettings` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

The root of a mod's global settings: the tabs, and operations across the whole tree. Handed to
[`IGearsModApi`](#igearsmodapi-interface)`.OnGlobalSettingsLoaded`; also
[`IGearsMod`](#igearsmod-interface)`.GlobalSettings`.

```csharp
public interface IModGlobalSettings
```

### Methods

| Name | Description |
|---|---|
| `GetTab(String)` | Returns the [`IGlobalModSettingsTab`](#iglobalmodsettingstab-interface) named `name`, or `null`. |
| `CreateTab(String)` | Creates a tab whose display key is its name. Throws `ArgumentException` if a tab with that name exists. |
| `CreateTab(String, String)` | Creates a tab with the given name and display key. Throws `ArgumentException` on a duplicate name. |
| `GetOrCreateTab(String)` | Returns the existing tab named `name`, or creates it with its name as display key. |
| `GetOrCreateTab(String, String)` | Returns the existing tab named `name`, or creates it with the given display key. |
| `GetTabs()` | Returns every tab as a `List<`[`IGlobalModSettingsTab`](#iglobalmodsettingstab-interface)`>`. |
| `GetAllGlobalSettings()` | Returns every setting in every category of every tab, categories included, as a `List<`[`IGlobalModSetting`](#iglobalmodsetting-interface)`>`. |
| `BindSettingsClass(Type)` | Scans `settingsType` for tagged static members carrying a `"Tab.Category.Setting"` path. Fields and properties tagged [`[Setting]`](#settingattribute-class) are assigned the named setting first, then methods tagged [`[SettingOnValueChanged]`](#settingonvaluechangedattribute-class), [`[SettingOnSelected]`](#settingonselectedattribute-class), [`[SettingOnChanged]`](#settingonchangedattribute-class) or [`[SettingOnEnabled]`](#settingonenabledattribute-class) are subscribed. Throws `ArgumentNullException` for `null`; every other problem is logged and that one member skipped. See [C# Setting Listeners](CSharp-Setting-Listeners). |
| `SaveSettings()` | Writes the player-level saved settings file now. |

## `IGlobalModSettingsTab` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A tab in the mod's settings page. A tab is not a setting: it has a tooltip rather than a caption
and description, and no preview or restart scope.

```csharp
public interface IGlobalModSettingsTab
```

### Properties

| Name | Description |
|---|---|
| `Name` | Gets the tab's identity within the mod. |
| `DisplayKey` | Gets the localization key for the tab label. Falls back to `Name`. |
| `TooltipKey` | Gets or sets the localization key for the hover text. |

### Methods

| Name | Description |
|---|---|
| `GetCategory(String)` | Returns the [`IGlobalModSettingsCategory`](#iglobalmodsettingscategory-interface) named `categoryName`, or `null`. |
| `CreateCategory(String, String)` | Creates a category with the given name and display key. Throws `ArgumentException` on a duplicate name. |
| `GetOrCreateCategory(String, String)` | Returns the existing category, or creates it. |
| `AddCategory(`[`IGlobalModSettingsCategory`](#iglobalmodsettingscategory-interface)`)` | Adds an existing category object. Returns `false` if the name is taken. |
| `RemoveCategory(String)` | Removes the category with that name. Returns whether one was removed. |
| `RemoveCategory(`[`IGlobalModSettingsCategory`](#iglobalmodsettingscategory-interface)`)` | Removes that category. Returns whether it was removed. |
| `GetAllCategories()` | Returns every category as a `List<`[`IGlobalModSettingsCategory`](#iglobalmodsettingscategory-interface)`>`. |
| `GetAllModSettings()` | Returns every setting in every category of this tab, categories included, as a `List<`[`IGlobalModSetting`](#iglobalmodsetting-interface)`>`. |
| `HasToolTip()` | Returns `true` if `TooltipKey` is set. |
| `GetToolTipText()` | Returns the localized tooltip. |
| `GetDisplayName()` | Returns the localized tab label. |

## `IGlobalModSettingsCategory` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A category inside a tab. A category is itself a global setting, which gives it a caption,
description and preview image; its `RestartScope` always reads `None`.

```csharp
public interface IGlobalModSettingsCategory : IGlobalModSetting
```

Implements:
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`IModSetting`](#imodsetting-interface)

### Methods

| Name | Description |
|---|---|
| `GetSetting(String)` | Returns the [`IGlobalModSetting`](#iglobalmodsetting-interface) named `name`, or `null`. |
| `GetSetting<T>(String)` | Returns the setting named `name` as `T`, or `null` if there is none or it is not a `T`. `T` must be a class implementing [`IGlobalModSetting`](#iglobalmodsetting-interface). |
| `CreateSetting<T>(String, String)` | Creates a setting of interface `T` with the given name and display key. Throws `ArgumentException` if `T` is not a known setting interface, `InvalidOperationException` if its value type has no implementation or no registered parser, and `ArgumentException` on a duplicate name. |
| `GetOrCreateSetting<T>(String, String)` | Returns the existing setting as `T`, or creates it. |
| `AddSetting(`[`IGlobalModSetting`](#iglobalmodsetting-interface)`)` | Adds an existing setting object. Returns `false` if the name is taken. |
| `RemoveSetting(String)` | Removes the setting with that name. Returns whether one was removed. |
| `RemoveSetting(`[`IGlobalModSetting`](#iglobalmodsetting-interface)`)` | Removes that setting. Returns whether it was removed. |
| `GetAllSettings()` | Returns the category itself followed by its settings, as a `List<`[`IGlobalModSetting`](#iglobalmodsetting-interface)`>`. |

## `IGlobalModSetting` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A setting that belongs to the player rather than to a world: it knows its tab and category, can
warn about a reload or restart, and raises `OnSettingChanged` when applied.

```csharp
public interface IGlobalModSetting : IModSetting
```

Implements:
[`IModSetting`](#imodsetting-interface)

Derived:
[`IGlobalModSettingsCategory`](#iglobalmodsettingscategory-interface) ·
[`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface) ·
[`IControlBindingSetting`](#icontrolbindingsetting-interface)

### Properties

| Name | Description |
|---|---|
| `RestartScope` | Gets or sets what a change costs the player, as a [`SettingRestartScope`](#settingrestartscope-enum): `None`, `Reload` or `Restart`. Always `None` on a category. |
| `Category` | Gets the [`IGlobalModSettingsCategory`](#iglobalmodsettingscategory-interface) this setting belongs to. |
| `Tab` | Gets the [`IGlobalModSettingsTab`](#iglobalmodsettingstab-interface) this setting belongs to. |

### Events

| Name | Description |
|---|---|
| `OnSettingChanged` | Occurs when `ApplyCurrentChange()` runs, whether or not the value differs. Type [`OnSettingChangedEvent`](#onsettingchangedevent-delegate). |

## `OnSettingChangedEvent` Delegate

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

Handler for [`IGlobalModSetting`](#iglobalmodsetting-interface)`.OnSettingChanged`. Carries no
value; read `SettingValue` from the setting if it is a value setting.

```csharp
public delegate void OnSettingChangedEvent(IGlobalModSetting setting);
```

### Parameters

| Name | Type | Description |
|---|---|---|
| `setting` | [`IGlobalModSetting`](#iglobalmodsetting-interface) | The setting that was applied. |

## `IGlobalValueSetting<T>` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A global setting that holds a value of type `T`. Adds the applied-value event to
[`IValueModSetting<T>`](#ivaluemodsettingt-interface).

```csharp
public interface IGlobalValueSetting<T> : IGlobalModSetting, IValueModSetting<T>
```

Type parameters: `T` — the value type.

Implements:
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

Derived:
[`ISelectorGlobalSetting<T>`](#iselectorglobalsettingt-interface) ·
[`ISliderGlobalSetting<T>`](#isliderglobalsettingt-interface) ·
[`ISwitchGlobalSetting<T>`](#iswitchglobalsettingt-interface) ·
[`IColorSelectorGlobalSetting`](#icolorselectorglobalsetting-interface)

### Events

| Name | Description |
|---|---|
| `OnValueChanged` | Occurs when `SettingValue` changes to a different value: when the player saves, when a saved value is restored, or when code assigns it. Type [`ValueChangedEvent<T>`](#valuechangedeventt-delegate). |

## `ValueChangedEvent<T>` Delegate

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

Handler for [`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface)`.OnValueChanged`.

```csharp
public delegate void ValueChangedEvent<T>(IValueModSetting<T> setting, T newSelectedValue);
```

### Parameters

| Name | Type | Description |
|---|---|---|
| `setting` | [`IValueModSetting<T>`](#ivaluemodsettingt-interface) | The setting whose applied value changed. Note the parameter type is `IValueModSetting<T>`, not `IGlobalValueSetting<T>`; listener methods must match it exactly. |
| `newSelectedValue` | `T` | The new applied value. |

## `ISelectorGlobalSetting<T>` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A global setting chosen from a list of allowed values. Implemented for `int`, `float`, `string`
and any enum. An enum selector starts with every declared member as its allowed values.

```csharp
public interface ISelectorGlobalSetting<T> : IGlobalValueSetting<T>, ISelectorSettingBase
```

Type parameters: `T` — `int`, `float`, `string` or an enum.

Implements:
[`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface) ·
[`ISelectorSettingBase`](#iselectorsettingbase-interface) ·
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

### Methods

| Name | Description |
|---|---|
| `SetAllowedValues(T[])` | Replaces the allowed values with `values`, in that order. |
| `SetAllowedValues(T, T, T)` | Replaces the allowed values with `min`, `min + increment`, … up to and including `max`. `increment` must be greater than 0 and `min` no greater than `max`, or the call is logged and ignored. Logged and ignored on a non-numeric `T`. |
| `GetAllowedValues()` | Returns the allowed values as `T[]`, in selection order. The matching entry in `GetAllowedValuesDisplay()` is how each one is shown. |

## `ISliderGlobalSetting<T>` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A global numeric setting dragged within a range. Implemented for `int` and `float` only.

```csharp
public interface ISliderGlobalSetting<T> : IGlobalValueSetting<T>, ISliderSettingBase where T : struct
```

Type parameters: `T` — `int` or `float`.

Implements:
[`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface) ·
[`ISliderSettingBase`](#islidersettingbase-interface) ·
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

### Properties

| Name | Description |
|---|---|
| `Increment` | Gets the step between values. `default(T)` until `SetAllowedValues` is called. |
| `Min` | Gets the lowest value. |
| `Max` | Gets the highest value. |

### Methods

| Name | Description |
|---|---|
| `SetAllowedValues(T, T, T)` | Sets `Increment`, `Min` and `Max`. |

## `ISwitchGlobalSetting<T>` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A global two-position setting. Implemented for `bool` (left `false`, right `true`), `string` (no
sides until `SetSwitchValues`) and any enum (left and right are the first two declared members).

```csharp
public interface ISwitchGlobalSetting<T> : IGlobalValueSetting<T>, ISwitchSettingBase
```

Type parameters: `T` — `bool`, `string` or an enum.

Implements:
[`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface) ·
[`ISwitchSettingBase`](#iswitchsettingbase-interface) ·
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

### Properties

| Name | Description |
|---|---|
| `LeftValue` | Gets or sets the value the left button selects. |
| `RightValue` | Gets or sets the value the right button selects. |

### Methods

| Name | Description |
|---|---|
| `SetSwitchValues(T, T)` | Sets `LeftValue` and `RightValue` together. |

## `IColorSelectorGlobalSetting` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A global colour picker. Adds no members of its own; everything comes from
[`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface) with `T` = `UnityEngine.Color`.
Serialized as `R,G,B` in 0–255. Only the setting's own preview image is shown.

```csharp
public interface IColorSelectorGlobalSetting : IGlobalValueSetting<UnityEngine.Color>
```

Implements:
[`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface) ·
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

## `IControlBindingSetting` Interface

### Definition

Namespace: `GearsAPI.Settings.Global`
Assembly: GearsAPI.dll

A global key-binding row. Not a value setting: it has no `SettingValue`, is not saved by Gears,
and returns an empty string from `modsetting()`. The mod attaches the game `PlayerAction` the row
rebinds.

```csharp
public interface IControlBindingSetting : IGlobalModSetting
```

Implements:
[`IGlobalModSetting`](#iglobalmodsetting-interface) ·
[`IModSetting`](#imodsetting-interface)

### Properties

| Name | Description |
|---|---|
| `PlayerAction` | Gets or sets the `InControl.PlayerAction` this row rebinds. `null` until the mod assigns it. |

### Methods

| Name | Description |
|---|---|
| `ClearBinding()` | Removes every binding from `PlayerAction`. |

---

# GearsAPI.Settings.World Namespace

## `IModWorldSettings` Interface

### Definition

Namespace: `GearsAPI.Settings.World`
Assembly: GearsAPI.dll

The root of a mod's world settings. There is no tab level; categories sit directly here. Handed
to [`IGearsModApi`](#igearsmodapi-interface)`.OnWorldSettingsLoaded`; also
[`IGearsMod`](#igearsmod-interface)`.WorldSettings`.

```csharp
public interface IModWorldSettings
```

### Methods

| Name | Description |
|---|---|
| `GetCategory(String)` | Returns the [`IWorldModSettingsCategory`](#iworldmodsettingscategory-interface) named `categoryName`, or `null`. |
| `CreateCategory(String, String)` | Creates a category with the given name and display key. Throws `ArgumentException` on a duplicate name. |
| `GetOrCreateCategory(String, String)` | Returns the existing category, or creates it. |
| `AddCategory(`[`IWorldModSettingsCategory`](#iworldmodsettingscategory-interface)`)` | Adds an existing category object. Returns `false` if the name is taken. |
| `RemoveCategory(String)` | Removes the category with that name. Returns whether one was removed. |
| `RemoveCategory(`[`IWorldModSettingsCategory`](#iworldmodsettingscategory-interface)`)` | Removes that category. Returns whether it was removed. |
| `GetAllCategories()` | Returns every category as a `List<`[`IWorldModSettingsCategory`](#iworldmodsettingscategory-interface)`>`. |
| `GetAllWorldSettings()` | Returns every setting in every category, categories included, as a `List<`[`IWorldModSetting`](#iworldmodsetting-interface)`>`. |
| `BindSettingsClass(Type)` | Scans `settingsType` for tagged static members carrying a `"Category.Setting"` path. Fields and properties tagged [`[Setting]`](#settingattribute-class) are assigned the named setting first, then methods tagged [`[SettingOnSelected]`](#settingonselectedattribute-class) or [`[SettingOnEnabled]`](#settingonenabledattribute-class) are subscribed. [`[SettingOnValueChanged]`](#settingonvaluechangedattribute-class) and [`[SettingOnChanged]`](#settingonchangedattribute-class) are logged and skipped: world settings have neither event. Throws `ArgumentNullException` for `null`. Re-binding a field on a later world load is harmless; re-subscribing a listener adds a second handler. |
| `SaveSettings()` | Writes the player-level saved settings file. World values themselves are written to the save folder by the world settings screen and on world start, not by this call. |

## `IWorldModSettingsCategory` Interface

### Definition

Namespace: `GearsAPI.Settings.World`
Assembly: GearsAPI.dll

A category of world settings. Like its global counterpart, a category is itself a setting.

```csharp
public interface IWorldModSettingsCategory : IWorldModSetting
```

Implements:
[`IWorldModSetting`](#iworldmodsetting-interface) ·
[`IModSetting`](#imodsetting-interface)

### Methods

| Name | Description |
|---|---|
| `GetSetting(String)` | Returns the [`IWorldModSetting`](#iworldmodsetting-interface) named `name`, or `null`. |
| `GetSetting<T>(String)` | Returns the setting named `name` as `T`, or `null` if there is none or it is not a `T`. `T` must be a class implementing [`IWorldModSetting`](#iworldmodsetting-interface). |
| `CreateSetting<T>(String, String)` | Creates a setting of interface `T`. Same exceptions as the global version. Setting names must be unique across **all** of the mod's world categories, because saved world values are looked up by name alone. |
| `GetOrCreateSetting<T>(String, String)` | Returns the existing setting as `T`, or creates it. |
| `AddSetting(`[`IWorldModSetting`](#iworldmodsetting-interface)`)` | Adds an existing setting object. Returns `false` if the name is taken. |
| `RemoveSetting(String)` | Removes the setting with that name. |
| `RemoveSetting(`[`IWorldModSetting`](#iworldmodsetting-interface)`)` | Removes that setting. |
| `GetAllSettings()` | Returns the category itself followed by its settings, as a `List<`[`IWorldModSetting`](#iworldmodsetting-interface)`>`. |

## `IWorldModSetting` Interface

### Definition

Namespace: `GearsAPI.Settings.World`
Assembly: GearsAPI.dll

A setting that belongs to a save. Has no `RestartScope` and no `OnSettingChanged`.

```csharp
public interface IWorldModSetting : IModSetting
```

Implements:
[`IModSetting`](#imodsetting-interface)

Derived:
[`IWorldModSettingsCategory`](#iworldmodsettingscategory-interface) ·
[`ISelectorWorldSetting<T>`](#iselectorworldsettingt-interface) ·
[`ISliderWorldSetting<T>`](#isliderworldsettingt-interface) ·
[`ISwitchWorldSetting<T>`](#iswitchworldsettingt-interface)

### Properties

| Name | Description |
|---|---|
| `Category` | Gets the [`IWorldModSettingsCategory`](#iworldmodsettingscategory-interface) this setting belongs to. |

## `ISelectorWorldSetting<T>` Interface

### Definition

Namespace: `GearsAPI.Settings.World`
Assembly: GearsAPI.dll

A world setting chosen from a list of allowed values. Implemented for `int`, `float`, `string`
and any enum. Raises `OnSelected` only; there is no `OnValueChanged` on world settings.

```csharp
public interface ISelectorWorldSetting<T> : IWorldModSetting, IValueModSetting<T>, ISelectorSettingBase
```

Type parameters: `T` — `int`, `float`, `string` or an enum.

Implements:
[`IWorldModSetting`](#iworldmodsetting-interface) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`ISelectorSettingBase`](#iselectorsettingbase-interface) ·
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

### Methods

| Name | Description |
|---|---|
| `SetAllowedValues(T[])` | Replaces the allowed values with `values`, in that order. |
| `SetAllowedValues(T, T, T)` | Replaces the allowed values with the range `min` to `max` in steps of `increment`. Same validation as the global version. |
| `GetAllowedValues()` | Returns the allowed values as `T[]`. |

## `ISliderWorldSetting<T>` Interface

### Definition

Namespace: `GearsAPI.Settings.World`
Assembly: GearsAPI.dll

A world numeric setting within a range. Implemented for `int` and `float` only.

```csharp
public interface ISliderWorldSetting<T> : IWorldModSetting, IValueModSetting<T>, ISliderSettingBase where T : struct
```

Type parameters: `T` — `int` or `float`.

Implements:
[`IWorldModSetting`](#iworldmodsetting-interface) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`ISliderSettingBase`](#islidersettingbase-interface) ·
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

### Properties

| Name | Description |
|---|---|
| `Increment` | Gets the step between values. |
| `Min` | Gets the lowest value. |
| `Max` | Gets the highest value. |

### Methods

| Name | Description |
|---|---|
| `SetAllowedValues(T, T, T)` | Sets `Increment`, `Min` and `Max`. |

## `ISwitchWorldSetting<T>` Interface

### Definition

Namespace: `GearsAPI.Settings.World`
Assembly: GearsAPI.dll

A world two-position setting. Implemented for `bool`, `string` and any enum, with the same side
defaults as the global version.

```csharp
public interface ISwitchWorldSetting<T> : IWorldModSetting, IValueModSetting<T>, ISwitchSettingBase
```

Type parameters: `T` — `bool`, `string` or an enum.

Implements:
[`IWorldModSetting`](#iworldmodsetting-interface) ·
[`IValueModSetting<T>`](#ivaluemodsettingt-interface) ·
[`ISwitchSettingBase`](#iswitchsettingbase-interface) ·
[`IValueModSettingBase`](#ivaluemodsettingbase-interface) ·
[`IModSetting`](#imodsetting-interface)

### Properties

| Name | Description |
|---|---|
| `LeftValue` | Gets or sets the value the left button selects. |
| `RightValue` | Gets or sets the value the right button selects. |

### Methods

| Name | Description |
|---|---|
| `SetSwitchValues(T, T)` | Sets `LeftValue` and `RightValue` together. |

---

# GearsAPI.Attributes Namespace

## `SettingPathAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Base class of every attribute that names a setting by its path for `BindSettingsClass`.
Cannot be applied directly. It declares no `AttributeUsage` of its own, because `AttributeUsage` is
inherited — each concrete attribute below it declares its own targets.

```csharp
public abstract class SettingPathAttribute : Attribute
```

Inheritance: `Object` → `Attribute` → `SettingPathAttribute`

Derived:
[`SettingAttribute`](#settingattribute-class) ·
[`SettingListenerAttribute`](#settinglistenerattribute-class)

### Constructors

| Name | Description |
|---|---|
| `SettingPathAttribute(String)` | Protected. Stores `settingPath`. Throws `ArgumentException` if it is `null` or whitespace. |

### Properties

| Name | Description |
|---|---|
| `SettingPath` | Gets the dot-separated path to the setting: `"Tab.Category.Setting"` for global settings, `"Category.Setting"` for world settings. |

## `SettingAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Binds a static field or property to the setting its path names. `BindSettingsClass` assigns
the resolved setting into the member before it subscribes any listener on the same type. The member
must be static, and its declared type must be one the setting actually implements — anything from
[`IModSetting`](#imodsetting-interface) down to the concrete class. A field must additionally be
neither `readonly` nor `const`; a property must additionally have a setter, which may be private.
Anything else is logged and skipped. See [C# Setting Listeners](CSharp-Setting-Listeners).

```csharp
[AttributeUsage(AttributeTargets.Field | AttributeTargets.Property, AllowMultiple = false, Inherited = false)]
public sealed class SettingAttribute : SettingPathAttribute
```

Inheritance: `Object` → `Attribute` → [`SettingPathAttribute`](#settingpathattribute-class) → `SettingAttribute`

Attributes: `AttributeUsageAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingAttribute(String)` | Initializes the attribute with the setting path. |

## `SettingListenerAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Base class of the four attributes that bind a static method to a setting's event through
`BindSettingsClass`. Cannot be applied directly.

```csharp
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public abstract class SettingListenerAttribute : SettingPathAttribute
```

Inheritance: `Object` → `Attribute` → [`SettingPathAttribute`](#settingpathattribute-class) → `SettingListenerAttribute`

Derived:
[`SettingOnValueChangedAttribute`](#settingonvaluechangedattribute-class) ·
[`SettingOnSelectedAttribute`](#settingonselectedattribute-class) ·
[`SettingOnChangedAttribute`](#settingonchangedattribute-class) ·
[`SettingOnEnabledAttribute`](#settingonenabledattribute-class)

Attributes: `AttributeUsageAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingListenerAttribute(String)` | Protected. Passes `settingPath` to the base constructor. |

## `SettingOnValueChangedAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Binds a static method to the named setting's `OnValueChanged` event
([`IGlobalValueSetting<T>`](#iglobalvaluesettingt-interface)), which fires when the applied value
changes. Global value settings only. Required method signature:
`static void M(IValueModSetting<T> setting, T newValue)`.

```csharp
public sealed class SettingOnValueChangedAttribute : SettingListenerAttribute
```

Inheritance: `Object` → `Attribute` → [`SettingPathAttribute`](#settingpathattribute-class) → [`SettingListenerAttribute`](#settinglistenerattribute-class) → `SettingOnValueChangedAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingOnValueChangedAttribute(String)` | Initializes the attribute with the setting path. |

## `SettingOnSelectedAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Binds a static method to the named setting's `OnSelected` event
([`IValueModSetting<T>`](#ivaluemodsettingt-interface)), which fires when the value selected in
the UI changes. Global and world value settings. Required method signature:
`static void M(IValueModSetting<T> setting, T newValue)`.

```csharp
public sealed class SettingOnSelectedAttribute : SettingListenerAttribute
```

Inheritance: `Object` → `Attribute` → [`SettingPathAttribute`](#settingpathattribute-class) → [`SettingListenerAttribute`](#settinglistenerattribute-class) → `SettingOnSelectedAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingOnSelectedAttribute(String)` | Initializes the attribute with the setting path. |

## `SettingOnChangedAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Binds a static method to the named setting's `OnSettingChanged` event
([`IGlobalModSetting`](#iglobalmodsetting-interface)), which fires when the setting is applied.
Global settings only, including Color and Binding. Required method signature:
`static void M(IGlobalModSetting setting)`.

```csharp
public sealed class SettingOnChangedAttribute : SettingListenerAttribute
```

Inheritance: `Object` → `Attribute` → [`SettingPathAttribute`](#settingpathattribute-class) → [`SettingListenerAttribute`](#settinglistenerattribute-class) → `SettingOnChangedAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingOnChangedAttribute(String)` | Initializes the attribute with the setting path. |

## `SettingOnEnabledAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Binds a static method to the named setting's `OnEnabled` event
([`IModSetting`](#imodsetting-interface)), which fires when `Enabled` changes to a different value.
Declared on `IModSetting`, so it is the one listener that works on every setting, global and world.
Required method signature: `static void M(IModSetting setting, bool isEnabled)`.

```csharp
public sealed class SettingOnEnabledAttribute : SettingListenerAttribute
```

Inheritance: `Object` → `Attribute` → [`SettingPathAttribute`](#settingpathattribute-class) → [`SettingListenerAttribute`](#settinglistenerattribute-class) → `SettingOnEnabledAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingOnEnabledAttribute(String)` | Initializes the attribute with the setting path. |

## `SettingsSerializationProvider` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Marks a class as holding [`[SettingParser]`](#settingparserattribute-class) and
[`[SettingFormatter]`](#settingformatterattribute-class) methods. Gears scans every loaded
assembly for classes with this attribute at `GameAwake`. The class name has no `Attribute`
suffix; write `[SettingsSerializationProvider]`. See
[C# Custom Value Types](CSharp-Custom-Value-Types).

```csharp
[AttributeUsage(AttributeTargets.Class, Inherited = false)]
public sealed class SettingsSerializationProvider : Attribute
```

Inheritance: `Object` → `Attribute` → `SettingsSerializationProvider`
Attributes: `AttributeUsageAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingsSerializationProvider()` | Initializes the attribute. |

## `SettingParserAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Marks a static method inside a
[`[SettingsSerializationProvider]`](#settingsserializationprovider-class) class as the parser for
a value type. The method must have the signature `static T Method(string)`; a mismatch throws
`InvalidOperationException` when Gears scans it.

```csharp
[AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
public sealed class SettingParserAttribute : Attribute
```

Inheritance: `Object` → `Attribute` → `SettingParserAttribute`
Attributes: `AttributeUsageAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingParserAttribute(Type)` | Initializes the attribute for `valueType`. |

### Properties

| Name | Description |
|---|---|
| `ValueType` | Gets the type the method parses. |

## `SettingFormatterAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Marks a static method inside a
[`[SettingsSerializationProvider]`](#settingsserializationprovider-class) class as the formatter
for a value type. The method must have the signature `static string Method(T value, string format)`,
where `format` is the setting's UI or serialization formatter string and may be `null`; a
mismatch throws `InvalidOperationException` when Gears scans it.

```csharp
[AttributeUsage(AttributeTargets.Method, AllowMultiple = false)]
public sealed class SettingFormatterAttribute : Attribute
```

Inheritance: `Object` → `Attribute` → `SettingFormatterAttribute`
Attributes: `AttributeUsageAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingFormatterAttribute(Type)` | Initializes the attribute for `valueType`. |

### Properties

| Name | Description |
|---|---|
| `ValueType` | Gets the type the method formats. |

## `SettingFactoryAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Registers a class as the implementation of a setting family for one value type, for example
`[SettingFactory(typeof(ISelectorGlobalSetting<>), typeof(int))]`. **Reserved:** Gears scans only
its own assembly for this attribute, so it has no effect in a mod assembly.

```csharp
[AttributeUsage(AttributeTargets.Method | AttributeTargets.Class, AllowMultiple = false)]
public sealed class SettingFactoryAttribute : Attribute
```

Inheritance: `Object` → `Attribute` → `SettingFactoryAttribute`
Attributes: `AttributeUsageAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingFactoryAttribute(Type, Type)` | Initializes the attribute with the open generic family interface and the value type. |

### Properties

| Name | Description |
|---|---|
| `FamilyInterface` | Gets the open generic setting interface, such as `typeof(`[`ISelectorGlobalSetting<>`](#iselectorglobalsettingt-interface)`)`. |
| `ValueType` | Gets the value type the class implements the family for. |

## `SettingFactoryEnumAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Registers an open generic class with one type parameter as the implementation of a setting
family for every enum. **Reserved:** Gears scans only its own assembly for this attribute.

```csharp
[AttributeUsage(AttributeTargets.Class)]
public sealed class SettingFactoryEnumAttribute : Attribute
```

Inheritance: `Object` → `Attribute` → `SettingFactoryEnumAttribute`
Attributes: `AttributeUsageAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingFactoryEnumAttribute(Type)` | Initializes the attribute with the open generic family interface. |

### Properties

| Name | Description |
|---|---|
| `FamilyInterface` | Gets the open generic setting interface. |

## `SettingFactoryFixedAttribute` Class

### Definition

Namespace: `GearsAPI.Attributes`
Assembly: GearsAPI.dll

Registers a class as the implementation of a non-generic setting interface such as
[`IColorSelectorGlobalSetting`](#icolorselectorglobalsetting-interface) or
[`IControlBindingSetting`](#icontrolbindingsetting-interface). **Reserved:** Gears scans only its
own assembly for this attribute.

```csharp
[AttributeUsage(AttributeTargets.Class, AllowMultiple = false)]
public sealed class SettingFactoryFixedAttribute : Attribute
```

Inheritance: `Object` → `Attribute` → `SettingFactoryFixedAttribute`
Attributes: `AttributeUsageAttribute`

### Constructors

| Name | Description |
|---|---|
| `SettingFactoryFixedAttribute(Type)` | Initializes the attribute with the setting interface it implements. |

### Properties

| Name | Description |
|---|---|
| `KeyInterface` | Gets the non-generic setting interface the class implements. |
