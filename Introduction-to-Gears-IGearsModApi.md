The IGearsModApi is the heart of the C# component of Gears and mod support. It is how Gears interact with mods and how mods can access some of the features in a modular way to maintain safety if a user does not have Gears installed. If you wants to access some features of Gears, it is recommended to use the IGearsModApi.

### Overview of the IGearsModApi

The IGearsModApi is an interface that consists of a few methods. These callback methods deal with informing the mod where in the lifecycle of the mod it currently is and allows a you to declare how the mod behaves to these lifecycle callback methods. To learn a bit more on the mod lifecycle, check out the Understanding Gears Architecture

```csharp
        void InitMod(IGearsMod modInstance);

        void OnSettingsLoaded(IModSettings modSettings);

        void OnEnabled();

        void OnStart();

        void OnStop();

        void OnDisabled();

        bool RequireReset();
```
**InitMod**

After the modInfo.xml is loaded for every mod, and if the user has enabled your mod, Gears will call this method with the GearsMod instance of your mod. It contains data from the modInfo.xml, and other additional information related to the mod. This is where most initialization should go to set up any classes or data that is required by your mod.

The order that InitMod is called for each mod is based on the load order of the mods. So mods at the start of the load order will have `InitMod` called before mods near the end of the load order.

**OnSettingsLoaded**

Once every mod has had its `InitMod` called, the Settings are loaded for each mod if their mod folder contains a ModSettings.xml. When the `OnSettingsLoaded` is called, it passes in the `IModSettings` instance tied to your mod. From there your mod can access all of its Settings, so you can get the current settings, add in new settings via C# code, add in the event listeners for each setting when a user changes them ingame.

**OnEnabled**

Not implemented Yet

**OnStart**

Not implemented Yet

**OnStop**

Not implemented Yet

**OnDisabled**

Not implemented Yet

**RequireReset**

Not implemented Yet

### Using the IGearsModApi

Once you have added GearsAPI.dll as a reference to your C# project, create a new class that inherits the `IGearsModApi`. 

> _Do not have this new class implement the IModApi interface_

In that new class, implement the interface's methods and you can then define the behave of your mod with the lifecycle callback methods. 