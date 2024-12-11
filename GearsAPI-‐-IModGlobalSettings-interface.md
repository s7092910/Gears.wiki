## IModGlobalSettings interface

This is the C# representation of the ModGlobalSettings. Each `IGearsMod` has an instance of `IModGlobalSettings`, which is unique for each mod. The `IModGlobalSettings` allows the creation of new Tabs and well as Getting existing Tabs. Like the ModSettings.xml, there are C# classes that represent the Tabs, Categories and Settings. They are as followed.

* Tab - `IGlobalModSettingsTab`
* Category - `IGlobalModSettingsCategory` inherits from `IModSetting` and `IGlobalModSetting`
* Setting - `IGlobalModSetting`

For each type of setting, they all directly or indirectly inherit from the `IGlobalModSetting` interface. There is a interface called `IGlobalValueSetting` that has behaviours set for Settings that have a value attached to them. Here are the following C# classes representing each type of Setting. The `IGlobalValueSetting` inherits from the `IGlobalModSetting` class.

* Selector - `ISelectorGlobalSetting` inherits from `IGlobalValueSetting`
* Slider - `ISliderGlobalSetting` inherits from `IGlobalValueSetting`
* Switch - `ISwitchGlobalSetting` inherits from `IGlobalValueSetting`
* Binding - `IControlBindingSetting` inherits from `IGlobalModSetting`
* Color - `IColorSelectorGlobalSetting` inherits from `IGlobalModSetting`

### Getting a Tab

The `IModGlobalSettings` includes two methods to get `IGlobalModSettingTab`s that belong to that `IModGlobalSettings`

```csharp 
IGlobalModSettingsTab GetTab(string name)
List<IGlobalModSettingsTab> GetTabs()
```

The first method uses the name of the tab to get it, while the second method gets all the tabs that the IModGlobalSettings has.

### Creating a New Tab

The IModGlobalSettings includes the following method to create a new tab in the IModGlobalSettings. As with the ModSettings.xml, the name must be unique for the new tab.

```csharp 
IGlobalModSettingsTab AddTab(string name)
```

### Getting a Category

Once you have a `IGlobalModSettingsTab`, there two methods in `IGlobalModSettingsTab` to get an existing `IGlobalModSettingsCategory`.

```csharp 
IGlobalModSettingsCategory GetCategory(string categoryName)
List<IGlobalModSettingsCategory> GetAllCategories()
```
The first method uses the name of the category to get it, while the second method gets all the category that the `GlobalModSettingsTab` has.

### Creating a New Category

The IGlobalModSettingsTab includes the following method to create a new category in the IGlobalModSettingsTab. As with the ModSettings.xml, the name must be unique for the new Category in the Tab.

```csharp 
IGlobalModSettingsCategory CreateCategory(string categoryName, string displayName)
```

### Getting a Setting

Once you have a `IGlobalModSettingsCategory`, there three methods in `IGlobalModSettingsCategory` to get an existing `IGlobalModSetting`.

```csharp 
IGlobalModSetting GetSetting(string name)
T GetSetting<T>(string name) where T : IGlobalModSetting
List<IGlobalModSetting> GetAllSettings()
```
The first method uses the name of the setting to get it. The second method doing the same thing, but allows setting the type of the setting that should be returned. If the IGlobalModSetting is not of the type to be returned, null will be returned.

Both `IGlobalModSettingsCategory` and `IGlobalModSettingsTab`, there is an option to be able to get all the `IGlobalModSetting` instances in each Category and in each Tab.

### Creating a New Setting

The IGlobalModSettingsCategory includes the following method to create a new `IGlobalModSetting`. As with the ModSettings.xml, the name must be unique for the new Setting in the Category. T is the type of the `IGlobalModSetting`

```csharp 
T CreateSetting<T>(string name, string displayKey) where T : IGlobalModSetting
```

### Adding Setting Change Listeners

The `IGlobalModSetting` interface has an event field `OnSettingChanged` that is used to notify all event delegate when a setting has been changed. It is fairly easy to add an event delegate, you can see an example below.

```csharp
setting.OnSettingChanged += ValueSetting_OnSettingChanged;
```
```csharp
private void ValueSetting_OnSettingChanged(IGlobalModSetting setting, string newValue)
{
  ...
}
```

The IGlobalModSetting that has the changed value is passed in to the event delegate along with the newValue as a string.

### Getting the Current Value from a IGlobalModSetting

Only a Setting that inherits from `IGlobalValueSetting` has a current value tied to it. So `ISelectorGlobalSetting`, `ISliderGlobalSetting`, and `ISwitchGlobalSetting` all have access to a field called `CurrentValue`. That field holds the current value as a string associated with the Setting.

### Special Case: `IControlBindingSetting`

The `IControlBindingSetting` is a special use case compared to the other settings. The Binding Setting incorporates the Input system that 7 Days to Die uses, which is [InControl](https://www.gallantgames.com/pages/incontrol-introduction). The `ControlBindingSetting` requires a `PlayerAction` to be tied to it for users to be able to change what binding is tied to the `PlayerAction` with Gears.

The `IControlBindingSetting`'s `PlayerAction`, is a property field in the `IControlBindingSetting`. An example below shows how to set the `PlayerAction` for a `IControlBindingSetting`.

```csharp
  controlBindingSetting.PlayerAction = playerAction
```

The `IControlBindingSetting` still informs the `OnSettingChanged` event delegate for the `IControlBindingSetting`.

## Saving your Mod's Global ModSettings 

Gears automatically saves your mod's settings whenever a user changes a setting, when it happens, the `OnSettingChanged` event delegate for any setting that has changed will be invoked.

Otherwise it is possible to manually have `IGlobalModSettings` to save all the settings to the ModSettings.xml.

```csharp
modSettings.SaveSettings()
```

Invoking `SaveSettings()` on your instance of `GlobalModSettings` will cause the `GlobalModSettings` to manually save all of its Settings.

> **Note**
>
> Because of the `IControlBindingSetting` using `InControl`, Gears does not currently support saving and loading any `PlayerAction`s or `PlayerActionSet`s that are tied to a `IControlBindingSetting`. It is up to the mod adding support to load and save the binding changes at the moment. This is why `IControlBindingSetting` still invokes the `OnSettingChanged` event delegate, so you can save the `PlayerActionSet` that the `PlayerAction` belongs to.