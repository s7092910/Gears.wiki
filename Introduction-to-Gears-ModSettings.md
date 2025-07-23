With Gears, it is possible to add Settings to your mod that users can change in the game. There are two components to the ModSettings feature in Gears. First is the `ModSettings.xml` and the `IModSettings` instance attached to your `IGearsMod` instance.  

### Type of Settings

There are a total of 5 different type of settings available to be used to display to users. They are as followed

* Selector
* Slider
* Switch
* Binding
* Color - Added in Gears v3.0.0 and GearsAPI v2.0.0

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

#### Color Setting
<img width="614" alt="Color Setting" src="https://github.com/user-attachments/assets/5b1f9ee7-e6cc-418a-b9ce-ba12f146c5c7">

**Figure 5 - Color Setting in the Mod Settings Window**

Added Gears v3.0.0 and GearsAPI v2.0.0. This binding allows adding a color picker to allow players to change the color of a setting.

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
  <Category name="" displayKey="" tooltipKey="">
    ...
  </Category>
  ...
</World>
```

* The `<World>` element can not contain any `<Tabs>` elements. It can only contain `<Category>` and all the settings but the `<Binding>` setting.

#### `<Tab>`

The `<Tab>` element reflects the Tab item in the ModSettings structure. It is used to define a tab and is used like this

```xml
<Tab name=" displayKey="">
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

* The `value` attribute is the currently saved value for the setting. This will change if the user selects a different value for the setting in game. **Note**: As of Gears v4.1.0, this attribute is no longer required. It will still be read by Gears the first time the mod is installed, but will be ignored afterwards, this is for backwards compatibility with older versions of Gears.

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

#### `<Color>`

Color was added in Gears v3.0.0 and GearsAPI v2.0.0

```xml
<Color name="" displayKey="" tooltipKey="" color="" defaultColor=""/>
```

The `color` and `defaultColor` attributes take in 3 values, each, with each value separated by a `,`. The values taken in represent the RBG value of the color. Each value is a number between 0 and 255. For example, red would be represented by a value of `255,0,0`. Blue would be `0,255,0`. Green would be `0,0,255`.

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