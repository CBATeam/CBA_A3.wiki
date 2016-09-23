## CBA Settings system

![http://i.imgur.com/49lCIfV.png](http://i.imgur.com/49lCIfV.png)

### How to use already existing settings?
#### Basics
- Settings can be changed in the ingame `settings menu` as seen above.
- The `settings menu` can be accessed from the pause menu during a mission (OPTIONS -> GAME -> CONFIGURE ADDONS) or directly during the briefing screen. It can also be accessed in the Eden-Editor (shortcut: Ctrl + Alt + S).
- If a settings `value` is changed, it will be stored in the profile. The changed `value` will also be applied the next time the setting is initialized (e.g. next mission start), even when the game was closed.

#### Server and Mission settings
- The settings of the server are broadcasted to all clients. The server can be a local host or a dedicated server.
- To change the settings of a dedicated server, just log in as admin and select the "Server" tab
- All settings can also be stored in a mission. Mission makers can change the missions settings in the 3den editor by selecting the "Mission" tab
- The settings of a "Server" and a "Mission" can be `forced`, which means that they temporarily overwrite the clients settings. The servers `forced` settings take precedence over a missions `forced` settings.
- In singleplayer mode, your client is the server and can therefore overwrite all mission settings by `forcing` them.
- If a setting uses the `_isGlobal` flag, it will always be `forced` by the mission or server. This ensures that the settings `value` is synchronized on all clients. Again, if the setting is `forced` on the server, it will overwrite the missions `value`.

#### Import / Export functions and userconfig
- Settings can be exported and imported via the ingame settings menu in a format that can be stored in any type of text file.
- These exported settings can be placed in `\userconfig\cba\settings.sqf`. This file will be loaded on mission start, but only if you move the file called `cba_auto_load_settings_file.pbo` from the `optionals` into the `addons` folder.
- This method can be used by server admins if they prefer to edit text files to define their settings, but is not necessary.

#### Presets system
![http://i.imgur.com/qHEtUem.png](http://i.imgur.com/qHEtUem.png)

- The ingame settings menu can save whole `presets` of settings.
- These `presets` can be used to quickly transfer settings from the client to the server or the mission and vice versa.
- The `presets` of the last three missions you played and of the last three servers you played on will be "autosaved" as `preset`.
- `Presets` can be selected during the briefing. The admin can also change the servers `preset` (or change any individual setting).

### How to create a custom setting for my mod?
#### Basics
- All settings are created with `CBA_Settings_fnc_init`. The function can be used anywhere and has local effects (function has to be executed on every machine, e.g. init.sqf or init box of a game logic etc.)
- It is recommended to execute the function via a [CBA XEH preInit event](https://github.com/CBATeam/CBA_A3/wiki/Extended-Event-Handlers-(new)#extended_preinit_eventhandlers). This way you can make sure that the setting is available in the Eden-Editor.
- Settings have a `name` and a `value`. The `name` is unique and will be the resulting global variable that can be used in scripts. Since it's a global variable, it must contain a tag.
- The possible values a setting can take depend on the type of the setting.

#### Arguments of `CBA_Settings_fnc_init`
```
Parameters:
    _settingName - Unique setting name. Matches resulting variable name <STRING>
    _settingType - Type of setting. Can be "CHECKBOX", "LIST", "SLIDER" or "COLOR" <STRING>
    _title       - Display name or display name + tooltip (optional, default: same as setting name) <STRING, ARRAY>
    _category    - Category for the settings menu <STRING>
    _valueInfo   - Extra properties of the setting depending of _settingType. See examples below <ANY>
    _isGlobal    - true: all clients share the same state of the setting (optional, default: false) <ARRAY>
    _script      - Script to execute when setting is changed or forced. (optional) <CODE>
```

#### Supported setting types (`_settingType`)
Currently four different setting "types" are supported:
- CHECKBOX: A checkbox. The resulting settings `value` is a boolean.
- SLIDER: Resulting settings `value` is a number between a `min` and a `max` value. (e.g. view distance slider)
- LIST: A dropdown list. Resulting `value` can be anything, but only one item can be selected at any time.
- COLOR: Will create a "color picker" setting. The `value` will be an array representing a color. 
The array size can be 3 or 4, depending on the passed default value. The fourth element will represent the opacity ("alpha value").

#### Setting type specific arguments (`_valueInfo`)
`CHECKBOX`:
+ Default value \<BOOLEAN\>

`SLIDER`:
+ 0: Minimum (lowest possible value) \<NUMBER\>
+ 1: Maximum (highest possible value) \<NUMBER\>
+ 2: Default value \<NUMBER\>
+ 3: Number of displayed trailing decimals (should be 0, 1 or 2) \<NUMBER\>

`LIST`:
+ 0: Values this setting can take. \<ARRAY\>
+ 1: Corresponding pretty names for the ingame settings menu. Can be stringtable entries. \<ARRAY\>
+ 2: __Index__ of the default value. __Not__ the default value itself. \<NUMBER\>

`COLOR`:
+ Default color. Array size can be 3 or 4, depending on whether the setting uses the alpha value. \<ARRAY\> Example: red = `[1,0,0]`, Transparent yellow = `[1,1,0,0.5]`

#### Example - View distance slider:
```sqf
[
    "Commy_ViewDistance", // Internal setting name, should always contain a tag! This will be the global variable which takes the value of the setting.
    "SLIDER", // setting type
    "View Distance", // Pretty name shown inside the ingame settings menu. Can be stringtable entry.
    "My Mission Settings", // Pretty name of the category where the setting can be found. Can be stringtable entry.
    [200, 15000, 5000, 0], // data for this setting: [min, max, default, number of shown trailing decimals]
    nil, // "global" flag. Set this to true to always have this setting synchronized between all clients in multiplayer
    {  
        params ["_value"];
        setViewDistance _value;
    } // function that will be executed once on mission start and every time the setting is changed.
] call CBA_Settings_fnc_init;
```
