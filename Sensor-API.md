## Quick start

Import API and define a sensor:

> In the table below, semi-colons are used to separate key=value pairs. You could use commas instead, if you prefer (Lua allows either), but we think semi-colons makes things easier to read.

```lua
-- Import the Evo API
-- Do this once, at the top of your control.lua
local Evo = require '__EvoGUI__/api'
Evo('my_mod_name') -- activate Evo by telling it your mod name

local mySensor = Evo.Sensor {

  -- mandatory settings
  id      = 'mySensor';
  caption = {'sensor.mySensor'};

  -- mandatory event handlers
  onUpdate = function( self, playerId )
    local data = {}

    -- some code here to generate data (specific format, see docs)

    data[playerId] = your_data -- associate data with player

    return data -- send data to Evo
  end;

}
```

In the basic sensor specification above, Evo will trigger `onUpdate()` every second, for each player that has enabled your sensor. That's literally all you need to do to get a basic sensor up and running!

## Settings

Your sensor can be further configured with additional settings. These must go in the `Evo.Sensor{ }` definition; changing them later will have no effect.

* **`autoHide`** - automatically hide sensor if it has no value? (`boolean`, optional, default: `true`)
  * `true` - sensor will only be shown if it has a value
  * `false` - when sensor has no value, the `default` value will be shown (if default not specified, an empty line will appear in the HUD)
* **`caption`** - on-screen name of your sensor (`locale`, **mandatory**)
* **`color`** - initial color used to display the sensor value (`color`, optional, default: `'#fff'`)
* **`default`** - default value of your sensor (`locale`, optional, default: `nil`)
* **`id`** - unique id for your sensor (`string`, **mandatory**)
* **`minTicks`** - minimum number of game ticks between updates (`number`, optional, default: `60` = 1 second)
* **`mode`** - default display mode for your sensor (`string`, optional, default: `'off'`)
  * `'off'` - off by default, players must enable it in Evo options (recommended)
  * `'normal'` - shown by default, in the normal HUD view (not recommended)
  * `'expand'` - shown by default, in the expanded HUD view
  * `'both'` - shown by default, in both normal and expanded HUD view
* **`options`** - list of options that players can use to customise your sensor (`options`, optional`, default: `nil`)
  * see [Options](Options) guide for more details, also see `.onSetting()` event and `.settingsFor()` method 
* **`validate`** - validate sensor data? (`boolean`, optional, default: `true`
  * `true` - validate, causing slight drop in performance (recommended during development/testing)
  * `false` - no validation, fastest performance (recommended for production use)