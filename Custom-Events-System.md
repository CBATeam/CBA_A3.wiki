# Custom Events System

## What are custom events?

Custom events offer a way to manage your own events in a _similar_ way to public variable events. However, the key thing is that they are easier to use and also manage events on a local level as well as remotely.

Custom events are never handled on JIP. That is, all events broadcast before a player joins are not handled, since they would be out-of-date.
For state-changes, which you would want synced on JIP, use the standard``publicVariable` and `addPublicVariableEventHandler` commands instead. 

### Registering a handler for custom events

* [CBA_fnc_addEventHandler](https://dev.withsix.com/docs/cba_a3/files/events/fnc_addEventHandler-sqf.html): Add a handler for a specific event type.
* [CBA_fnc_removeEventHandler](https://dev.withsix.com/docs/cba_a3/files/events/fnc_removeEventHandler-sqf.html): Remove a handler for a specific event type.

### Generating custom events

* [CBA_fnc_localEvent](https://dev.withsix.com/docs/cba_a3/files/events/fnc_localEvent-sqf.html): Generate an event which will be handled on only the local machine.
* [CBA_fnc_remoteEvent](https://dev.withsix.com/docs/cba_a3/files/events/fnc_remoteEvent-sqf.html): Generate an event which will be handled on every other machine except the local one (i.e. like `addPublicVariableEventHandler`).
* [CBA_fnc_globalEvent](https://dev.withsix.com/docs/cba_a3/files/events/fnc_globalEvent-sqf.html): Generate an event which will be handled on all machines, including the local one.

## Naming custom events

Ensure that you use OFPEC tags in the naming of events, such as "MYTAG_barrelsExploded" if your tag was "MYTAG". This will prevent receipt of unexpected events from other users of the custom events system.

## Using CBA's default events

CBA has a number of events that it routinely raises and any script can add a handler and deal with them.

* (no default events documented yet)

## Examples

### MP sideChat

`sideChat`> is a command that only has an effect on clients, so rather than check whether we are on a client in the handler, it is best to only add handlers on client machines:
```
if (not isDedicated) then
{
    ["mySideChat", { (_this select 0) sideChat (_this select 1) }] call CBA_fnc_addEventHandler;
};
```

Later, we want everyone to see a <code class="sqf">sideChat</code> message:
```
["mySideChat", [player, "Hello, noobs!"]] call CBA_fnc_globalEvent;
```

### Running code without passing parameters

There is no requirement to pass parameters with the event. If no parameters are passed, then the receiving handler will not be passed _this.

Since we only want to create the vehicle on the server, it makes sense to only add a handler on the server:
```
if (isServer) then
{
    ["mySummonUAZ", { "uaz" createVehicle (getMarkerPos "base") }] call CBA_fnc_addEventHandler;
};
```

Later, the player wants to create a UAZ (perhaps via an action) and runs:
```
["mySummonUAZ"] call CBA_fnc_globalEvent;
```
By broadcasting a global, rather than remote event, CBA guarantees that the server handles it, even if we are running as the MP host.

## Service Bus

Using CBA's addEventhandler, globalEvent, localEvent, remoteEvent, whereIsLocalEvent could be used to send localised messages to particular clients in the form of a service bus. This would assist in controlling communications between core and modules, and module to module comms.
