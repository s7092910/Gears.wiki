**Added in Gears v3.1.0**

## Gears ModSetting XML Attributes

The basic structure of the modsetting function in the xml attribute is setup as followed

```
attributename="modsetting('ModName', 'SettingGroup', 'SettingPath')..."
```

**ModName** is the name of the mod that contains the setting that you want to access in the conditional. This is not the display name of the mod, but the name field in the modinfo.xml.

**SettingsGroup** is what settings group does the setting belong to, it can be either 'Global' or 'World'. Depending on what element that the setting is in, in the modsettings.xml.

**SettingPath** is the path to the setting. Its format for settings in the `Global` settings group is `TabName.CategoryName.SettingName`. The format for the setting in the `World` is `CategoryName.SettingName` since the `World` settings group does not allow tabs.

## Examples

Here are two examples using the attributes to access modsettings. In both examples, the ModName is MyDependencyModlet and the Setting is called `DayOfWeek` and `ColorSetting`. `DayOfWeek` will return a string that shows what day of the week it is, for example `Monday`. `ColorSetting` returns a color string that can be used to set the color of the text. In both examples, this will show a string of `Day of the Week: Monday` on the UI with a given color set by the user in the `ColorSetting`.

### Global Mod Setting
The SettingPath for `DayOfWeek` is `Calendar.Selectors.DayOfWeek`
```xml
<configs>
  <label depth="4" width="500" height="40" text="Day of the Week: modsetting('MyDependencyModlet', 'Global','Calendar.Selectors.DayOfWeek')" color="modsetting('MyDependencyModlet', 'Global','Color.DayOfWeek.ColorSetting')"/>
</configs>
```

### World Mod Setting
The SettingPath for `DayOfWeek` is `Selectors.DayOfWeek`
```xml
<configs>
  <label depth="4" width="500" height="40" text="Day of the Week: modsetting('MyDependencyModlet', 'World','Selectors.DayOfWeek')" color="modsetting('MyDependencyModlet', 'World','DayOfWeek.ColorSetting')"/>
</configs>
```

## Recommendations
It is recommended to include a XML conditional checking to see if Gears is v3.1.0 or higher is loaded around the attribute to make sure that Gears is installed by the user or else they will get a flood of errors since that attribute cannot be properly parsed by 7 Day to Die's XML parsers. With the conditionals, it is possible to include default values if Gears for the attributes if Gears isn't installed.

For example
```xml
<conditional>
  <if cond="mod_version("Gears") &gt;= version(3,1,0)">
    <append xpath="/windows">
     ...
       <label depth="4" width="500" height="40" text="Day of the Week: modsetting('MyDependencyModlet', 'World','Selectors.DayOfWeek')" color="modsetting('MyDependencyModlet', 'World','DayOfWeek.ColorSetting')"/>
     ...	
    </append>
  </if>
   <else>
     ...
       <label depth="4" width="500" height="40" text="Day of the Week: Monday" color="[White]"/>
     ...	
   </else>
</conditional>
```

## Troubleshooting
If there is an issue with the the writing of the modsettings in the attribute, errors will popup in the console at the time of the parsing of the modsetting attribute. It should give enough information on what went wrong.