# Class Event Handlers

## About

Class Event Handlers can be used to add the usual object event handlers to whole classes of objects including their child classes. This can be used to add the same event to multiple objects at once and to ensure that these events apply to objects that are created during a mission (i.e. via `createUnit` or `createVehicle`).  
The concept is very similar to the Extended Event Handlers (XEH), but there are two key differences: Class Event Handlers can be used in mission scripts like the `init.sqf` and support units and vehicles which do not follow the necessary steps to be compatible with XEH.

## Supported Events

All object event handlers are supported (including `init`) with the exception of `handledamage` (due to it's nature of not being stackable) and the MP event Handlers `MPhit`, `MPkilled` and `MPrespawn`.  

###Supported:
```
animchanged
animdone
animstatechanged
containerclosed
containeropened
controlsshifted
dammaged
engine
epecontact
epecontactend
epecontactstart
explosion
fired
firednear
fuel
gear
getin
getout
handleheal
handlerating
handlescore
hit
hitpart
incomingmissile
inventoryclosed
inventoryopened
killed
landedtouchdown
landedstopped
local
put
respawn
seatswitched
soundplayed
take
tasksetascurrent
weaponassembled
weapondisassembled
weapondeployed
weaponrested
```

###Not supported:
```
handledamage
MPkilled
MPrespawn
MPhit
```

## CBA_fnc_addClassEventHandler
```
Description:
    Add an event Handler to a class and all children.

Parameters:
    _type - The classname of objects you wish to add the event handler too. Can be a base class.
    _event - The type of the event handler. E.g. "init", "fired", "killed" etc.
    _func - Function to execute when event happens.

Returns:
    _success - Boolean value. Whether adding the event handler was successful or not.

Author:
    commy2.
```

The function only adds the event handler on the machine where the function is executed. If the event function should be executed on a remote machine, `CBA_fnc_addClassEventHandler` has to be executed on that client as well.  
The same limitations regarding object locality that apply to object event handlers like `respawn`, `killed` etc. apply to Class Event Handlers as well. A "respawn"-Class Event Handler will only fire on the machine where the respawned unit is local.

### Examples

`["CAManBase", "fired", {systemChat str _this}] call CBA_fnc_addClassEventHandler;`  
This will show a chat message every time a soldier fires a weapon. It is advised to use `CAManBase` instead of `Man` when dealing with soldiers, because `Man` is the parent class of all animals, including the randomly spawning rabbits, snakes and fish. Using `CAManBase` slightly reduces the overhead that would happen when any of these spawn (which actually happens pretty frequently).  

`["AllVehicles", "getIn", {hint str _this}] call CBA_fnc_addClassEventHandler;`  
This event happens every time a soldier enters a vehicle.

## Limitations

Class Event Handlers will only work on mission objects. These are objects placed by the mission maker or objects created during the mission via `createUnit` and `createVehicle`. Class Event Handlers do __not__ work on map objects (houses, trees, stones etc. not placed by the mission maker).

### Removing an event handler?

Class Event Handlers can not be removed. If an event should be "disabled" during a mission, it is advised to use a global boolean variable combined with `exitWith` instead.

```
My_disableFiredEvent = true;

["CAManBase", "killed", {
    if (My_disableFiredEvent) exitWith {};

    ...

}] call CBA_fnc_addClassEventHandler;
```
