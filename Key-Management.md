CBA provides functionality for Keyhandlers (keyUp and keyDown), [scripted](https://cbateam.github.io/CBA_A3/docs/files/events/fnc_addKeyHandler-sqf.html) or [read from config](https://cbateam.github.io/CBA_A3/docs/files/events/fnc_addKeyHandlerFromConfig-sqf.html).
next to a lower level API to [displayHandlers](https://cbateam.github.io/CBA_A3/docs/files/events/fnc_addDisplayHandler-sqf.html).
The displayhandler API will make sure the keyhandlers are re-attached after save/close game/start game/load,
while they keyhandlers on top of that provide a solid API and fast performance (array index).

If you would like to add configurable keybindings to your mod that users can change via an in-game menu, check the [Keybinding](Keybinding) system.