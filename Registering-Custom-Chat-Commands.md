# Custom Chat Commands

## How to register a chat command with CBA

Commands are registered with `CBA_fnc_registerChatCommand`.

```
Parameters:
    _command      - Chat command <STRING>
    _code         - Code to execute after command was entered. <CODE>
    _availableFor - "all", "admin" or "adminLogged" (optional, default: "admin") <STRING>
```

The function has local effects and has to be executed on every machine (e.g. postInit or init.sqf). The function should be executed everywhere, even if the chat command is meant to be available to admins only. Restrictions are checked when the command was entered.

## Passed arguments

The code block is executed locally on the machine where the registered chat command was entered. The chat command is registered without the leading #, but when used ingame the command has to be prefixed with #.

Example:

registered command:
`customCommand`

usage:
`#customCommand argument`

`"argument"` is passed as STRING inside the `_this` variable ARRAY.

Chat commands cannot be unregistered, but the same command can be overwritten with an empty function (`{}`) by using `CBA_fnc_registerChatCommand` again if necessary.

## Restrictions
Depending on the third parameter of `CBA_fnc_registerChatCommand`, the chat command can only be executed by:

- "admin": Voted or logged in admins (default)
- "adminLogged": Logged in admins only
- "all": Everyone

The restriction is checked every time after the chat command was entered. A local hosted MP client is treated as logged in admin.

## Examples
```sqf
["hint", {
    hint str (_this select 0);
}] call CBA_fnc_registerChatCommand;
```

Usage:

`#hint hello world`

___

```sqf
["skipTime", {
    parseNumber (_this select 0) remoteExec ["skipTime"];
}, "admin"] call CBA_fnc_registerChatCommand;
```

Usage:

`#skipTime 6`

___

```sqf
["killAll", {
    params [["_side", "all"]];

    private _killList = allUnits;

    switch (toLower _side) do {
        case "all": {};
        case "west": {
            _killList = _killList select {side group _x == west};
        };
        case "east": {
            _killList = _killList select {side group _x == east};
        };
        case "independent": {
            _killList = _killList select {side group _x == independent};
        };
        case "civilian": {
            _killList = _killList select {side group _x == civilian};
        };
        case "player";
        case "players": {
            _killList = allPlayers;
        };
        default {
            _killList = [];
        };
    };

    { _x setDamage 1 } forEach _killList;
}, "adminLogged"] call CBA_fnc_registerChatCommand;
```

Usage:

`#killall west`  
`#killall players`  
`#killall` (everyone)  
