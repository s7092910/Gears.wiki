# Gears documentation

Gears is a mod settings framework for 7 Days to Die. It gives a mod a settings page in the game's
Mods menu, remembers what the player chose, syncs per-world settings from the server to every
client, and lets both XML patches and C# code read those values.

This documentation replaces the older wiki, which described GearsAPI 2.x and the V1
`ModSettings.xml` schema. Neither loads any more. If you have a mod built on either, start with
[Upgrading to GearsAPI 3](Upgrading-to-GearsAPI-3).

| Component | Version |
|---|---|
| Gears (the mod players install) | 8.0.0 |
| GearsAPI.dll (the assembly mods reference) | 3.0.0 |

## Two ways to use Gears

**XML only.** Drop a `ModSettings.xml` next to your `ModInfo.xml` and Gears builds the settings
page for you. Read the values from your `Config/*.xml` patches with the `modsetting()` function.
No C#, no reference to any Gears assembly, and your mod keeps working if Gears is not installed
(the settings page and the patches that use it just do not appear).

**XML plus C#.** Reference `GearsAPI.dll`, implement one interface, and Gears hands your code the
typed settings at startup and whenever the player applies a change. You can also create settings
from code instead of XML.

## Reading order

Start here:

1. [Getting Started](Getting-Started) — a complete first `ModSettings.xml`, where it goes, and
   how to read it back from XML and from C#.
2. [Setting Types](Setting-Types) — what each of the five setting kinds looks like and when to
   use it, with screenshots.

XML side:

3. [ModSettings XML Reference](ModSettings-XML-Reference) — every element and attribute, what
   is required, and exactly what happens when something is wrong.
4. [Localization](Localization) — the keys your mod must supply.
5. [Using Mod Settings in XML Patches](Using-Mod-Settings-in-XML-Patches) — `modsetting()` in
   conditionals and inline in attribute values.

C# side:

6. [C# Getting Started](CSharp-Getting-Started) — referencing GearsAPI.dll, `IGearsModApi`, the
   startup lifecycle, and keeping Gears optional.
7. [C# Global Settings](CSharp-Global-Settings) — tabs, categories, the typed setting interfaces,
   the three-value model and events.
8. [C# World Settings](CSharp-World-Settings) — the per-save settings and how they differ.
9. [C# Setting Listeners](CSharp-Setting-Listeners) — attribute-based event wiring.
10. [C# Custom Value Types](CSharp-Custom-Value-Types) — enums and your own parsers/formatters.
11. [C# API Reference](CSharp-API-Reference) — every public type in GearsAPI 3.0.0.

When something goes wrong:

12. [Troubleshooting](Troubleshooting) — the log lines to look for and what they mean.
13. [Upgrading to GearsAPI 3](Upgrading-to-GearsAPI-3) — from V1 XML and from GearsAPI 2.x C#.

## What Gears reads from your mod folder

| File | Purpose |
|---|---|
| `ModInfo.xml` | The game's own manifest. Gears uses `<Name>` as your mod's identity everywhere, and reads the optional `<Icon>` and `<Banner>` for the Mods menu. |
| `ModSettings.xml` | Your settings, in the mod root next to `ModInfo.xml`. |
| `Config/Localization.csv` | The game's localization file; every display key you use in `ModSettings.xml` needs a row here. |

Gears writes two files of its own, which you never author by hand: the player's saved global
values under the game's user data folder (`Gears\ModSettings.xml`), and each save's
`WorldModSettings.xml` in the save folder.
