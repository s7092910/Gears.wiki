## IModWorldSettings interface

This is the C# representation of the ModWorldSettings. Each `IGearsMod` has an instance of `IModWorldSettings`, which is unique for each mod. The `IModWorldlSettings` allows the creation of new Categories and well as getting existing Categories. Like the ModSettings.xml, there are C# classes that represent the Categories and Settings. They are as followed.

* Category - `IWorldlModSettingsCategory` inherits from `IModSetting` and `IWorldModSetting`
* Setting - `IWorldModSetting`

For each type of setting, they all directly or indirectly inherit from the `IWorldModSetting` interface. Here are the following C# classes representing each type of Setting.

* Selector - `ISelectorWorldSetting` inherits from `IWorldModSetting`
* Slider - `ISliderWorldSetting` inherits from `IWorldModSetting`
* Switch - `ISwitchWorldSetting` inherits from `IWorldModSetting`

### Getting a Category

The `IModWorldSettings` includes two methods to get `IWorldModSettingCategory`s that belong to that `IModWorldSettings`

```csharp 
IWorldModSettingsCategory GetCategory(string categoryName)
List<IWorldModSettingsCategory> GetAllCategories()
```
The first method uses the name of the category to get it, while the second method gets all the category that the `WorldModSettingsTab` has.

### Creating a New Category

The IModWorldSettings includes the following method to create a new category. As with the ModSettings.xml, the name must be unique for the new Category in the Mod's WorldSettings.

```csharp 
IWorldModSettingsCategory CreateCategory(string categoryName, string displayName)
```

### Getting a Setting

Once you have a `IWorldModSettingsCategory`, there three methods in `IWorldModSettingsCategory` to get an existing `IWorldModSetting`.

```csharp 
IWorldModSetting GetSetting(string name)
T GetSetting<T>(string name) where T : IWorldModSetting
List<IWorldModSetting> GetAllSettings()
```
The first method uses the name of the setting to get it. The second method doing the same thing, but allows setting the type of the setting that should be returned. If the IWorldModSetting is not of the type to be returned, null will be returned.

Both `IWorldModSettingsCategory` and `IModWorldSettings`, there is an option to be able to get all the `IWorldModSetting` instances in each Category.

### Creating a New Setting

The IWorldModSettingsCategory includes the following method to create a new `IWorldModSetting`. As with the ModSettings.xml, the name must be unique for the new Setting in the Category. T is the type of the `IWorldModSetting`

```csharp 
T CreateSetting<T>(string name, string displayKey) where T : IWorldModSetting
```

### Getting the Current Value from a IWorldModSetting

All `IWorldValueSetting` objects have access to a field called `CurrentValue`. That field holds the current value as a string associated with the Setting.

## Saving your Mod's World ModSettings 

Gears automatically saves your mod's world settings current value to WorldModSettings.xml in a world's save folder when the save is loaded. 
