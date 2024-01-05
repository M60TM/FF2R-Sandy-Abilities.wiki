Abilities will be distinguished to passive or active. Passive one has `special_` prefix, active one has `rage_` prefix. But some case will have different prefix.

# brave_double_jump
This provides `special_double_jump` and `sound_brave_jump`. This ability can perform by basic double jump(press spacebar twice).
Differences with official VSH are cooltime, controllable jump speed and height by angle. Also HUD supports translation.

## `"special_double_jump"`
### `velocity`
forward velocity on jump.

### `upward`
jump height on jump.

### `delay`
Delay to first use. This will be set when boss was created(round start).

### `cooldown`
Cooldown to next use.

### `forward_power`
The lower the angle of view from 60 degrees to 0 degrees, the higher the speed of moving forward. This is cap of multiplier.

### `upward_power`
The higher the angle of view from 30 degrees to 90 degrees (the higher you look up), the higher the height of the jump.

## `"sound_brave_jump"`
The sound that playing when perform `special_double_jump`.