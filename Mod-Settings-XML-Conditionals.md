7 Days to Die 1.0 has added XML conditionals. With these new conditionals in xml, Gears has made it possible to access any mod setting inside the conditional.

**Added in Gears v2.0.0**

## How to use XML Conditionals

Sphereii on the 7 Days to Die forum has a [post on XML conditionals](https://community.7daystodie.com/topic/7653-xpath-modding-explanation-thread/page/31/#comment-557020). It explains how to use the new xml conditional system.

## Gears ModSetting XML Conditionals

The basic structure of the modsetting function in the xml conditional is setup as followed

```
cond="modsetting('ModName', 'SettingGroup', 'SettingPath')..."
```

**ModName** is the name of the mod that contains the setting that you want to access in the conditional. This is not the display name of the mod, but the name field in the modinfo.xml.

**SettingsGroup** is what settings group does the setting belong to, it can be either 'Global' or 'World'. Depending on what element that the setting is in, in the modsettings.xml.

**SettingPath** is the path to the setting. Its format for settings in the `Global` settings group is `TabName.CategoryName.SettingName`. The format for the setting in the `World` is `CategoryName.SettingName` since the `World` settings group does not allow tabs.

## Examples

Here are two examples using the conditionals to access modsettings. In both examples, the ModName is MyDependencyModlet and the Setting is called `ShowNews` and will return either true or false.

### Global Mod Setting
The SettingPath for ShowNews is `News.General.ShowNews`
```xml
<configs>
  <conditional>
    <if cond="modsetting('MyDependencyModlet', 'Global', 'News.General.ShowNews') == 'true'">
	//Shows the News if the setting ShowNews is set to true
    </if>
  </conditional>
</configs>
```

### World Mod Setting
The SettingPath for ShowNews is `News.ShowNews`
```xml
<configs>
  <conditional>
    <if cond="modsetting('MyDependencyModlet', 'Global', 'News.ShowNews') == 'true'">
	//Shows the News if the setting ShowNews is set to true
    </if>
  </conditional>
</configs>
```