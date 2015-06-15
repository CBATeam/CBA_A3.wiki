# Key Management

CBA provides functionality for Keyhandlers (keyUp and keyDown), [scripted](https://dev.withsix.com/docs/cba/files/events/fnc_addKeyHandler-sqf.html) or [read from config](https://dev.withsix.com//docs/cba/files/events/fnc_addKeyHandlerFromConfig-sqf.html).
next to a lower level API to [displayHandlers](http://dev-heaven.net/docs/cba/files/events/fnc_addDisplayHandler-sqf.html).
The displayhandler API will make sure the keyhandlers are re-attached after save/close game/start game/load,
while they keyhandlers on top of that provide a solid API and fast performance (array index).

If you would like to add configurable keybindings to your mod that users can change via an in-game menu, check the [Keybinding](Keybinding) system.