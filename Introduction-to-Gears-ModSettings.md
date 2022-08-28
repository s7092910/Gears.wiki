With Gears, it is possible to add Settings to your mod that users can change in the game. There are two components to the ModSettings feature in Gears. First is the `ModSettings.xml` and the `ModSettings` instance attached to your `GearsMod` instance.  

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

The Settings are set up in a organized structure that is reflected in both the ModSettings.xml and the `ModSettings` class. The structure consists of 3 items. This items are the **Tab**, **Category** and **Setting**. The structure is setup as show.

* Tab
   + Category 
       - Setting

You can have multiple Tabs, which each Tab being able to have multiple Categories. As with Tabs, each Category can have multiple Settings.

### Creating the ModSettings.xml

The structure of the ModSettings.xml is fairly straight forward. As with all xml, it requires a root element. For the ModSettings.xml, the root element is `<ModSettings>`. As laid out in the Settings Structure section, the structure of the ModSettings.xml is the same. 

#### `<Tab>`

The `<Tab>` element reflects the Tab item in the ModSettings structure. It is used to define a tab and is used like this

```xml
<Tab name="">
  ...
</Tab>
```

The `name` attribute, must be unique for that tab. Other tabs can not share the same name.

#### `<Category>`

The `<Category>` element reflects the Category item. It is used to group a bunch of Settings together in a Tab. The usage is shown below. Its parent must be a `<Tab>` and can only contain Settings.

```xml
<Category name="" displayKey="" tooltipKey="">
  ...
</Category>
```

Like Tab, the `name` attribute must be unique for that Category within the tab. So no two Categories inside a single Tab can share the same name. While two Categories in two different Tabs can share the same name. 

The `displayKey` attribute defines the Localization key in the `Localization.txt` for the related text when the name of the Category is to be displayed to the user, for example in the Mod Settings Window. If this is left blank, the text to be displayed falls back to the Category's name. If the key is not found in the `Localization.txt`, it will display the text inside the attribute.

The `tooltipKey` attribute like the `displayKey` attribute is the Localization key in the `Localization.txt`. This text is displayed when a user hovers their mouse over the Category inside the Mod Settings Window.

