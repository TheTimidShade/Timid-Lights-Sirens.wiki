### tts_lns_fnc_addSiren
Adds lights/siren to the given vehicle using the given parameters. Needs to be executed on the server. If the siren type or light pattern arrays are empty, the siren/lights will be disabled (actions are hidden). The two 'offset' parameters can be 'preset strings' which are just vehicle types where I have already set up the offsets so you don't have to manually enter them.

Currently available presets are:
- Offroad
- Van
- Hatchback
- Hunter
- Ifrit

Siren type can be "Wail", "Yelp", "Phaser" or "TwoTone".  
Light pattern can be "Alternating", "DoubleFlash" or "RapidAlt".  
Light colour can be "red", "blue", "amber", "yellow", "green", "white" or "magenta".  

```
Parameters:  
  0: OBJECT - Vehicle to add lights/siren to.
  1: ARRAY (OPTIONAL) - Array of strings containing available siren types. Default: ["Wail", "Yelp", "Phaser", "TwoTone"]
  2: ARRAY (OPTIONAL) - Array of strings containing available light patterns. Default: ["Alternating", "DoubleFlash", "RapidAlt"]
  3: ARRAY (OPTIONAL) - Array of light colours in format [_leftLightColour, _rightLightColour]. Default: ["red", "blue"]
  4: ARRAY/STRING (OPTIONAL) - Array of offset position of light bar placement on vehicle OR preset string
  5: NUMBER/STRING (OPTIONAL) - String number offset of light bar light points from model centre pos OR preset string
  6: BOOL (OPTIONAL) - Whether or not to add fake lightbar to vehicle (i.e. if you want to use a vehicle that doesn't normally have a light bar)
Returns:  
  Nothing
```
Example:
```sqf
// example using presets
[ambulance, ["Wail", "Yelp"], ["Alternating", "RapidAlt"], ["blue", "blue"], "Van", "Van", false] call tts_lns_fnc_addSiren;

// example using manual offset
[ambulance, ["Wail", "Yelp"], ["Alternating", "RapidAlt"], ["blue", "blue"], [-0.028,1.6,1.16], 0.4, false] call tts_lns_fnc_addSiren;
```

### tts_lns_fnc_turnLightsOn
Turns the light bar on if the vehicle has it. Needs to be executed on all clients in multiplayer. The light pattern can be modified via script by changing the variable `tts_lns_lightMode`. Lights can be turned of via script by setting `tts_lns_lightsOn` to false.

```
Parameters:  
  0: OBJECT - Vehicle that's lights are being turned on

Returns:  
  Nothing
```
Example:
```sqf
// turn lights on
if (isServer) then {
    ambulance setVariable ["tts_lns_lightsOn", true, true]; // turn lights on
    [ambulance] remoteExec ["tts_lns_fnc_turnLightsOn", 0, false]; // start effect
};

// turn lights off
ambulance setVariable ["tts_lns_lightsOn", false, true];

// change light mode
// changes lights to mode 1 (second mode in light pattern array for this vehicle)
ambulance setVariable ["tts_lns_lightMode", 1, true];
```

### tts_lns_fnc_turnSirenOn
Turns the siren on if the vehicle has it. Needs to be executed on all clients in multiplayer. The siren tone can be modified via script by changing the variable `tts_lns_sirenMode`. Siren can be turned of via script by setting `tts_lns_sirenOn` to false.

```
Parameters:  
  0: OBJECT - Vehicle that's siren is being turned on

Returns:  
  Nothing
```
Example:
```sqf
// turn siren on
if (isServer) then {
    ambulance setVariable ["tts_lns_sirenOn", true, true]; // turn siren on
    [ambulance] remoteExec ["tts_lns_fnc_turnSirenOn", 0, false]; // play siren effect
};

// turn siren off
ambulance setVariable ["tts_lns_sirenOn", false, true];

// change siren mode
// changes sirens to tone 1 (second tone in siren types array for this vehicle)
ambulance setVariable ["tts_lns_sirenMode", 1, true];
```

### tts_lns_fnc_removeSiren
Removes lights/siren from the given vehicle. Needs to be executed on the server. If the vehicle doesn't have lights/siren does nothing.

```
Parameters:  
  0: OBJECT - Vehicle to remove lights/siren from.

Returns:  
  Nothing
```
Example:
```sqf
// example using presets
[ambulance] call tts_lns_fnc_removeSiren;
```