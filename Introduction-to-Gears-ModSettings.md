With Gears, it is possible to add Settings to your mod that users can change in the game. There are two components to the ModSettings feature in Gears. First is the `ModSettings.xml` and the `IModSettings` instance attached to your `IGearsMod` instance.  

### Type of Settings

There are a total of 4 different type of settings available to be used to display to users. They are as followed

* Selector
* Slider
* Switch
* Binding

#### Selector Setting

<img width="615" alt="Selector Setting" src="https://user-images.githubusercontent.com/9308628/187050787-088be84c-cf9f-4941-b29b-4914cd601da1.png">
 
**Figure 1 - Selector Setting in the Mod Settings Window**

The Selector setting allows a list of values to be be selected from. This setting supports an list of strings or setting up the values to be created from a min and max `Int` or `Float` with an increment value.  

#### Slider Setting

<img width="615" alt="Slider Setting" src="https://user-images.githubusercontent.com/9308628/187051115-e2300c4c-341f-4bb7-b2a4-bb2989a1afd5.png">

**Figure 2 - Slider Setting in the Mod Settings Window**

The slider setting allows a range of `Int` or `Float` values between a min and max value. The two arrows on the side of the slider increases or decreases the value in the setting based on an increment value. The slider can be interacted with the mouse wheel or even dragging the slider with your mouse.  

#### Switch Setting

<img width="615" alt="Switch Setting" src="https://user-images.githubusercontent.com/9308628/187051124-c48e838c-959d-4b5e-9e35-1b284d7e05dc.png">

**Figure 3 - Switch Setting in the Mod Settings Window**

The Switch setting is a toggle between two values. You can set what the left and right values are. Extremely useful if a setting only allows two options. 

#### Binding Setting

<img width="614" alt="Control Binding Setting" src="https://user-images.githubusercontent.com/9308628/187051133-4407a133-8ab8-45a9-8540-02ad8df1909f.png">

**Figure 4 - Binding Setting with no set PlayerAction in the Mod Settings Window**

The Binding setting allows you to add PlayerAction bindings that can be changed by the player.  

### The Settings Structure

The Settings are set up in a organized structure that is reflected in both the ModSettings.xml and the `ModSettings` class. The structure consists of 5 items. This items are **Global**, **World**, **Tab**, **Category** and **Setting**. The structure is setup as show.

* Global
   * Tab
      + Category 
          - Setting
* World
    + Category 
        - Setting

Both Global and World are unique elements that specify the settings within if they are Global Settings or World Settings. You can have multiple Tabs within the Global element, which each Tab being able to have multiple Categories. As with Tabs, each Category can have multiple Settings.

The World element can only contain multiple Categories. It can not contain any tabs.

### Creating the ModSettings.xml

The structure of the ModSettings.xml is fairly straight forward. As with all xml, it requires a root element. For the ModSettings.xml, the root element is `<ModSettings>`. As laid out in the Settings Structure section, the structure of the ModSettings.xml is the same. This file what is used to load existing saved settings and is saved to when settings are changed by users in game.

> The ModSettings.xml must be placed in the same location as the ModInfo.xml.

#### `<Global>`

The `<Global>` element is the parent for all Global ModSettings. All child tabs, categories and settings in this element will be considered to be global mod settings. These settings are to be used primarily for client side only settings. It is used like this

```xml
<Global>
  <Tab name="">
    ...
  </Tab>
  ...
</Global>
```

#### `<World>`

The `<World>` element is the parent for all World ModSettings. All child categories and settings in this element will be considered to be world mod settings that will be synced between the server and all connecting clients. It is used like this

```xml
<World>
  <Category name="" displayKey="" tooltipKey=""">
    ...
  </Category>
  ...
</World>
```

* The `<World>` element can not contain any `<Tabs>` elements. It can only contain `<Category>` and all the settings but the `<Binding>` setting.

#### `<Tab>`

The `<Tab>` element reflects the Tab item in the ModSettings structure. It is used to define a tab and is used like this

```xml
<Tab name=" displayKey=""">
  ...
</Tab>
```

* The `name` attribute, must be unique for that tab. Other tabs can not share the same name.

* The `displayKey` attribute defines the Localization key in the `Localization.txt` for the related text when the name of the Tab is to be displayed to the user, for example in the Mod Settings Window. If this is left blank, the text to be displayed falls back to the Tab's name. If the key is not found in the `Localization.txt`, it will display the text inside the name attribute.

#### `<Category>`

The `<Category>` element reflects the Category item. It is used to group a bunch of Settings together in a Tab. The usage is shown below. Its parent must be a `<Tab>` and can only contain Settings.

```xml
<Category name="" displayKey="" tooltipKey="">
  ...
</Category>
```

Like Tab, the `name` attribute must be unique for that Category within the tab. So no two Categories inside a single Tab can share the same name. While two Categories in two different Tabs can share the same name. 

* The `displayKey` attribute defines the Localization key in the `Localization.txt` for the related text when the name of the Category is to be displayed to the user, for example in the Mod Settings Window. If this is left blank, the text to be displayed falls back to the Category's name. If the key is not found in the `Localization.txt`, it will display the text inside the attribute.

* The `tooltipKey` attribute like the `displayKey` attribute is the Localization key in the `Localization.txt`. This text is displayed when a user hovers their mouse over the Category inside the Mod Settings Window.

#### The Settings

As explained earlier on this page, there are 4 different Settings that can be used. Each setting has its own xml element inside the ModSettings.xml. 

There are 3 attributes that are share between all the xml elements for each type of setting. These attributes are shown below and how they are used are below.

```xml
<... name="" displayKey="" tooltipKey="" ...>
```

Each Setting inside a Category must have a unique name, while two Settings in two different Categories can share the same name.

* The `displayKey` attribute defines the Localization key in the `Localization.txt` for the related text when the name of the Setting is to be displayed to the user, for example in the Mod Settings Window. If this is left blank, the text to be displayed falls back to the Setting's name. If the key is not found in the `Localization.txt`, it will display the text inside the attribute.

* The `tooltipKey` attribute like the `displayKey` attribute is the Localization key in the `Localization.txt`. This text is displayed when a user hovers their mouse over the Setting's display name inside the Mod Settings Window.

Now 3 of the 4 Settings, Selector, Slider and Switch also share two more attribute inside their xml element. They are as followed.

```xml
<... name="" value="" defaultValue="" ...>
```

* The `value` attribute is the currently saved value for the setting. This will change if the user selects a different value for the setting in game.

* The `defaultValue` attribute is the value that the setting defaults to when the user selects the default button in the Mod Setting Window.

##### `<Selector>`

```xml
<Selector name="" displayKey="" tooltipKey="" value="" defaultValue="" wrap="">
  ...
</Selector>
```

* The `Selector` element has an additional attribute, `wrap`, this attribute sets if the Selector should wrap the List of values in its UI element. If this attribute is not there, it defaults to false.

The Selector also allows a few `<Property>` elements inside it. You can learn more about the available `<Property>` elements later in this page.

#### `<Slider>`

```xml
<Slider name="" displayKey="" tooltipKey="" value="" defaultValue="">
  ...
</Slider>
```

The `<Slider>` element is similar to the `<Selector>` element, but there is no `wrap` attribute. It also has a few `<Property>` elements that can be placed inside the `<Slider>` element.

#### `<Switch>`

```xml
<Switch name="" displayKey="" tooltipKey="" value="" defaultValue="" leftValue="" rightValue="" />
```

* The `leftValue` attribute is the leftValue in the Switch. This will also be the text for the left part of the switch that is displayed to the user in the Switch. 

*The `rightValue`attribute is the rightValue in the Switch. This will also be the text for the right part of the switch that is displayed to the user in the Switch.

#### `<Binding>`

```xml
<Binding name="" displayKey="" tooltipKey="" />
```

There are no additional attributes for the `<Binding>` element.

#### `<Property>`

Both the Selector and Slider allow `<Property>` elements that add additional information for the Setting.

**Selector and Slider shared `<Property>`s**

```xml
<Property type="incrementalValuesInt" increment="" minValue="" maxValue=""/>
<Property type="incrementalValuesFloat" increment="" minValue="" maxValue=""/>
<Property type="formatter" formatString="" />
```

* The `incrementalValuesInt` property allows setting the min, max and incremental values as Ints for the allowed values for the setting. For example, if min = 0, max = 10, and increment is set to 10. If used in the `<Selector>` element, the allowed values will be 0,2,4,6,8,10. While if used in the `<Slider>` element, the allowed values will be from 0 to 10, with the arrows on the side will increment the value by 2.

* The `incrementalValuesFloat` property is similar to the `incrementalValuesInt`, but is for Float values.

Only one of these two properties can be in a Setting at a time.

* The `formatter` property sets the string that is used to format the number values set in the `incrementalValuesInt` or `incrementalValuesFloat` properties.

**Selector Only `<Property>`**
```xml
<Property type="arrayValues" allowedValues=","/>
```

* The `arrayValues` property allows you to enter an array of strings for the Selector. Each element in the array is separated by the `,` character. This property can be used in place of the `incrementalValuesInt` or `incrementalValuesFloat` properties.


### IModGlobalSettings interface

This is the C# representation of the ModSettings. Each `IGearsMod` has an instance of `IModGlobalSettings`, which is unique for each mod. The `IModGlobalSettings` allows the creation of new Tabs and well as Getting existing Tabs. Like the ModSettings.xml, there are C# classes that represent the Tabs, Categories and Settings. They are as followed.

* Tab - `IGlobalModSettingsTab`
* Category - `IGlobalModSettingsCategory` inherits from `IModSetting` and `IGlobalModSetting`
* Setting - `IGlobalModSetting`

For each type of setting, they all directly or indirectly inherit from the `IGlobalModSetting` interface. There is a interface called `IGlobalValueSetting` that has behaviours set for Settings that have a value attached to them. Here are the following C# classes representing each type of Setting. The `IGlobalValueSetting` inherits from the `IGlobalModSetting` class.

* Selector - `ISelectorGlobalSetting` inherits from `IGlobalValueSetting`
* Slider - `ISliderGlobalSetting` inherits from `IGlobalValueSetting`
* Switch - `ISwitchGlobalSetting` inherits from `IGlobalValueSetting`
* Binding - `IControlBindingSetting` inherits from `IGlobalModSetting`

#### Getting a Tab

The `IModGlobalSettings` includes two methods to get `IGlobalModSettingTab`s that belong to that `IModGlobalSettings`

```csharp 
IGlobalModSettingsTab GetTab(string name)
List<IGlobalModSettingsTab> GetTabs()
```

The first method uses the name of the tab to get it, while the second method gets all the tabs that the IModGlobalSettings has.

#### Creating a New Tab

The IModGlobalSettings includes the following method to create a new tab in the IModGlobalSettings. As with the ModSettings.xml, the name must be unique for the new tab.

```csharp 
IGlobalModSettingsTab AddTab(string name)
```

#### Getting a Category

Once you have a `IGlobalModSettingsTab`, there two methods in `IGlobalModSettingsTab` to get an existing `IGlobalModSettingsCategory`.

```csharp 
IGlobalModSettingsCategory GetCategory(string categoryName)
List<IGlobalModSettingsCategory> GetAllCategories()
```
The first method uses the name of the category to get it, while the second method gets all the category that the `GlobalModSettingsTab` has.

#### Creating a New Category

The IGlobalModSettingsTab includes the following method to create a new category in the IGlobalModSettingsTab. As with the ModSettings.xml, the name must be unique for the new Category in the Tab.

```csharp 
IGlobalModSettingsCategory CreateCategory(string categoryName, string displayName)
```

#### Getting a Setting

Once you have a `IGlobalModSettingsCategory`, there three methods in `IGlobalModSettingsCategory` to get an existing `IGlobalModSetting`.

```csharp 
IGlobalModSetting GetSetting(string name)
T GetSetting<T>(string name) where T : IGlobalModSetting
List<IGlobalModSetting> GetAllSettings()
```
The first method uses the name of the setting to get it. The second method doing the same thing, but allows setting the type of the setting that should be returned. If the IGlobalModSetting is not of the type to be returned, null will be returned.

Both `IGlobalModSettingsCategory` and `IGlobalModSettingsTab`, there is an option to be able to get all the `IGlobalModSetting` instances in each Category and in each Tab.

#### Creating a New Setting

The IGlobalModSettingsCategory includes the following method to create a new `IGlobalModSetting`. As with the ModSettings.xml, the name must be unique for the new Setting in the Category. T is the type of the `IGlobalModSetting`

```csharp 
T CreateSetting<T>(string name, string displayKey) where T : IGlobalModSetting
```

#### Adding Setting Change Listeners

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

#### Getting the Current Value from a IGlobalModSetting

Only a Setting that inherits from `IGlobalValueSetting` has a current value tied to it. So `ISelectorGlobalSetting`, `ISliderGlobalSetting`, and `ISwitchGlobalSetting` all have access to a field called `CurrentValue`. That field holds the current value as a string associated with the Setting.

#### Special Case: `IControlBindingSetting`

The `IControlBindingSetting` is a special use case compared to the other settings. The Binding Setting incorporates the Input system that 7 Days to Die uses, which is [InControl](https://www.gallantgames.com/pages/incontrol-introduction). The `ControlBindingSetting` requires a `PlayerAction` to be tied to it for users to be able to change what binding is tied to the `PlayerAction` with Gears.

The `IControlBindingSetting`'s `PlayerAction`, is a property field in the `IControlBindingSetting`. An example below shows how to set the `PlayerAction` for a `IControlBindingSetting`.

```csharp
  controlBindingSetting.PlayerAction = playerAction
```

The `IControlBindingSetting` still informs the `OnSettingChanged` event delegate for the `IControlBindingSetting`.

### Saving your Mod's ModSettings 

Gears automatically saves your mod's settings whenever a user changes a setting, when it happens, the `OnSettingChanged` event delegate for any setting that has changed will be invoked.

Otherwise it is possible to manually have `IGlobalModSettings` to save all the settings to the ModSettings.xml.

```csharp
modSettings.SaveSettings()
```

Invoking `SaveSettings()` on your instance of `GlobalModSettings` will cause the `GlobalModSettings` to manually save all of its Settings.

> **Note**
>
> Because of the `IControlBindingSetting` using `InControl`, Gears does not currently support saving and loading any `PlayerAction`s or `PlayerActionSet`s that are tied to a `IControlBindingSetting`. It is up to the mod adding support to load and save the binding changes at the moment. This is why `IControlBindingSetting` still invokes the `OnSettingChanged` event delegate, so you can save the `PlayerActionSet` that the `PlayerAction` belongs to. 