The IGearsModApi is the heart of the C# component of Gears and mod support. It is how Gears interact with mods and how mods can access some of the features in a modular way to maintain safety if a user does not have Gears installed. If you wants to access some features of Gears, it is recommended to use the IGearsModApi.

### Overview of the IGearsModApi

The IGearsModApi is an interface that consists of a few methods. These callback methods deal with informing the mod when settings have been loaded. 

```csharp
    public interface IGearsModApi
    {
        void OnGlobalSettingsLoaded(IModGlobalSettings modSettings);

        void OnWorldSettingsLoaded(IModWorldSettings worldSettings);

    }
```
**OnGlobalSettingsLoaded**

Once every mod has had its `IModApi.InitMod()` called, the Settings are loaded for each mod if their mod folder contains a ModSettings.xml. When the `OnGlobalSettingsLoaded` is called, it passes in the `IModGlobalSettings` instance tied to your mod. From there your mod can access all of its Global Settings, so you can get the current settings, add in new settings via C# code, add in the event listeners for each setting when a user changes them ingame.

**OnWorldSettingsLoaded**

This is called when the World ModSettings current values have been loaded and set. There are 3 places where `OnWorldSettingsLoaded` can be called from. This depends on game instance is being ran as a dedicated server, local server started ingame or a client connecting to a server. When `OnWorldSettingsLoaded` is called, it passes in the `IModWorldSettings` instance tied to your mod with the world save's current world settings.

For servers, both local and dedicated, this is called when the server starts and after the vanilla game settings have been loaded. The current setting values will be saved to WorldModSettings.xml in the world's save folder at this point.

For clients, if the server has Gears installed, `OnWorldSettingsLoaded` will be called after the WorldModSettings.xml has been received from the server. The WorldModSettings.xml will be the first config sent by the server. If the server doesn't have Gears installed, `OnWorldSettingsLoaded` will be called after all the config files have been received and loaded by the client and will have all the settings set to default.

### Using the IGearsModApi

Once you have added GearsAPI.dll as a reference to your C# project, create a new or existing class that inherits the `IGearsModApi` interface. 