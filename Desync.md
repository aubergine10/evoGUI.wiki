The following can cause MP game desync issues:

## math.random

Avoid creating local references to `math.random`:

```lua
local random = math.random -- this can cause desync
```

Just use direct call to `math.random` instead.

## string.format

Using fractional string formatting can cause desync as it's not platform-agnostic.

```lua
var str = string.format( '%.4f', someNumber ) -- this can cause desync
```

Instead, use integer math like so:

```lua
local whole  = floor( someNumber )
local part   = floor( (someNumber - whole) * 10000 )

var str = string.format( '%d.%04d%%', whole, part )
```