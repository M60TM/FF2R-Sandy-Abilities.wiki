Abilities will be distinguished to passive or active. Passive one has `special_` prefix, active one has `rage_` prefix. But some case will have different prefix.

# `ff2r_playanimation`
This provides `intro_playanimation` and `rage_playanimation`. Those Abilities allow bosses to perform animation or gesture. But sometimes it can be ignored. `intro_playanimation` will be played on setup.

## `"intro_playsequence"`
```
	"intro_playsequence"
	{
		"animation"	"ACT_TRANSITION"
		"type"		"2"
		"plugin_name"	"ff2r_playanimation"
	}
```
- `type`: If value is 1, ability force specific sequence. If that's 2(default value), ability play gesture. Its value affect to `activity` parameter. Sequence keep try to finish animation if it was disrupted by another animation.
- `activity`: If `type` is 1, this parameter should be sequence name(ex. taunt01) or activity name(ex. ACT_TRANSITION). But its value is 2, parameter should be activity name. But you can add any animation to your boss model with unused activity name. This method allows to use custom animation for rage.

## `"rage_playanimation"`
```
	"rage_playanimation"
	{
		"slot"		"0"									// Ability Slot
		"animation"	"ACT_MP_GESTURE_VC_HANDMOUTH_ITEM1" // If type is 1, sequence name or activity name. type is 2, activity name.
		"type"		"2"									// 1 - Force Sequence 2 - Play Gesture
		"plugin_name"	"ff2r_playanimation"
	}
```
- `delay`: Delay to play animation. It allow `rage_playanimation` to play successive animation.

## `"rage_doanimationevent"`


# `ff2r_standard_trait`

# `ff2r_tfcondition`