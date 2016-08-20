## Quick start

Import API and define a sensor:

> In the table below, semi-colons are used to separate key=value pairs. You could use commas instead, if you prefer (Lua allows either), but we think semi-colons makes things easier to read.

**control.lua**
```lua
-- Import the Evo API at top of file
local Evo = require '__EvoGUI__/api'
Evo('my_mod_name') -- activate Evo by telling it your mod name

local mySensor = Evo.Sensor {

  -- mandatory settings
  id      = 'mySensor';
  caption = {'sensor.mySensor'};

  -- mandatory events
  onUpdate = function( self, playerId )
    -- example code, we'll show player current game tick
    local data = {}
    data[playerId] = {
      value = { 'sensor.mySensor_value', game.tick },
      color = '#f00', -- red
      icon = { 'evo.icon_alert' }, -- prefix with alert icon
    }
    return data -- Evo will display the value to player
  end;

}
```

**locale/en/locale.cfg** (English locale used as example)
```
sensor.mySensor = Game Tick
sensor.mySensor_value = Tick: __1__
```

In the simple example above, any player that enables your 'Game Tick' sensor will see the current `Tick: <number>` update in their HUD once per second.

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
  * `true` - validate, causing slight drop in performance (recommended during development/testing)
  * `false` - no validation, fastest performance (recommended for production use)
  * see [Options](Options) guide for more details, also see `.onSetting()` event and `.settingsFor()` method 
* **`validate`** - validate sensor data? (`boolean`, optional, default: `true`

## Events

Sensors have several events, to handle them all you need to do is define the relevant event handler in your `Evo.Sensor{ }` definition.

* [`onDisable`](sensor.onDisable) - player disabled your sensor
* [`onEnable`](sensor.onEnable) - player enabled your sensor
* [`onOptionHUD`](sensor.onOptionHUD) - user clicked custom [Options](Options) button
* [`onSetting`](sensor.onSetting) - player changed sensor options
* [`onUpdate`](sensor.onUpdate) - sensor data update required

## Methods

Sensors provide several library methods:

* `destroy()` - uninstall your sensor, clearing all player settings in the process; returns `nil`
* `reset()` - reset option settings for all players, or specific player; returns `self`
* `settings()` - get option settings for all players, or specific player; returns `options`
* `update()` - force an update of sensor values; returns `self`
* `usage()` - get a list of all players who have enabled your sensor; returns `usage`

## EVO.Sensor

An additional library of events and methods can be found on the `Evo.Sensor` object.

* [`Evo.Sensor.destroy()`](Evo.Sensor.destroy) - destroy a sensor by id; returns `Evo.Sensor`
* [`Evo.Sensor.on()`](Evo.Sensor.on) - hook in to system-wide sensor events; returns `Evo.Sensor`
