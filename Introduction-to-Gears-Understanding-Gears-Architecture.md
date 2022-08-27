Before you start adding in support for Gears in your mod, it is important to develop an understanding of the basic concepts of Gears' Architecture and how it handles managing mods and the mod lifecycle. This section gives a brief introduction to these concepts.

_This is not a tutorial! This introduction is not intended as a tutorial_

### The Design Philosophy

There are a couple goals that are driving the design of the architecture for Gears. These goals are as followed

**Optional**

A major part of Gears is that it is to be completely optional for users of mods and mod authors. So users don't have to install Gears if they don't want to, but they will not benefit from the features that Gears provides to modders. To achieve this, mods that do not support Gears must function the same way as they do without Gears installed. This also means that mods that support Gear should be given the tools to allow modularization of their mod, so that the mod is able to function without Gears installed.

It is up to you, the mod author to decide if you want to add Gears support to their mod. It is also up to the mod author if you want Gears to be a requirement.

**User Friendly**

User friendly is another major goal for Gears. Part of Gears has evolved from the idea that users should be given information to help them solve user errors themselves when adding mods to the game and if they do require outside help, give them the tools to provide the best amount of information to people helping them. 

Gears itself should integrate seamlessly with 7 Days to Die while causing as little error as possible. As well as have the UI be as easy to navigate as possible.

**Modder Friendly**

As with the Optional part, Gears should provide the powerful tools to access to features of Gears while at the same time being easy to use for new and experienced 7 Days to Die modders. So Gears is to provide a similar modding experience as modding 7 Days to Die.

### Replacing the Mod Manager