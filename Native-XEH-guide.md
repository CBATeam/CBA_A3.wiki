## Introduction

When you create your addon to use extended event handlers, you move the event handlers away from the `CfgVehicles` vehicle configuration into a separate set of `class Extended_XXX_EventHandlers` configuration statements which are then used by the XEH system to call your event handlers.

As an example, we'll create a very simple addon that is based on the normal blufor NATO rifleman.
This addon, which we name using our example OFPEC tag "TAG", has the following config:
```
/*
 * TAG_MyAddon - the original addon with a simple init event handler.
 *
 */
class CfgPatches
{
	class TAG_MyAddon
	{
		units[] = {"TAG_B_Soldier_F"};
		weapons[]={};
		requiredAddons[] = {"A3_Characters_F"};
		requiredVersion = 1.0;
	};
};

class CfgVehicles
{
	class B_Soldier_base_F;
	class B_Soldier_F: B_Soldier_base_F
	{
		class Eventhandlers;
	};
	
	class TAG_B_Soldier_F: B_Soldier_F
	{
		displayName = "TAG soldier (happy)";
		
		class Eventhandlers: Eventhandlers
		{
			init = "_this setVariable ['TAG_isHappy', true]";
		};
	};
};
```
As you can see from the configuration, this is a happy soldier. If you were to use this addon together with some other community addons that add new functionality by way of the CBA extended event handlers, you will notice that these new features might not work. Why is that?

What happens here is that `TAG_B_Soldier_F` will *replace* the init event handler that it inherits from the parent `B_Soldier_F` class with the author's own init event handler. Consequently, that will remove the XEH init event handler for the new unit, which will break compatibility with the third-party addon.

How do we solve this?

TODO...


