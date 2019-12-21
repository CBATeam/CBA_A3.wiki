### Functions
[cba_statemachine_fnc_create](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/fnc_create.sqf)  
[cba_statemachine_fnc_createFromConfig](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/fnc_createFromConfig.sqf)  
[cba_statemachine_fnc_delete](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/fnc_delete.sqf)

[cba_statemachine_fnc_addState](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/fnc_addState.sqf)  
[cba_statemachine_fnc_getCurrentState](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/fnc_getCurrentState.sqf)

[cba_statemachine_fnc_addTransition](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/fnc_addTransition.sqf)  
[cba_statemachine_fnc_addEventTransition](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/fnc_addEventTransition.sqf)  
[cba_statemachine_fnc_manualTransition](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/fnc_manualTransition.sqf)



### Examples

[This is an example](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/example.sqf) for a script that uses the CBA state machine system.
In this case, we're "sharpening the senses" of AI units that got attacked before. Once they had contact, they stay alert.
This would simulate units that did not expect an attack, but are now aware that they might come under fire again.

You can test this example by executing the following code in the debug console:
```sqf
[] call compile preprocessFileLineNumbers "\x\cba\addons\statemachine\example.sqf"
```

[This is an example](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/example.hpp) for a CBA state machine config that can be read by the `CBA_statemachine_fnc_createFromConfig` function.
This example would result in the same state machine as the one from example.sqf.

### BI FSM Editor config

[This is a config](https://github.com/CBATeam/CBA_A3/blob/master/addons/statemachine/CBA_FSMEditor.cfg) that allows you to create and edit CBA Statemachines using the Arma Tools FSM editor for increased readability and expandability.





