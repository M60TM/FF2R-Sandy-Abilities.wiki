This plugin provides various passive and active abilities.

# `special_boss_particle`
Attaches particle on bosses. Attaching multiple particles is allowed.
- `particle`: particle name to attached on boss model.
- `attachment_type`: Attachment type. Default value is 6(`PATTACH_ROOTBONE_FOLLOW`). See below for more info.
```
enum ParticleAttachment_t {
	PATTACH_ABSORIGIN = 0,
	PATTACH_ABSORIGIN_FOLLOW,
	PATTACH_CUSTOMORIGIN,
	PATTACH_POINT,
	PATTACH_POINT_FOLLOW,
	PATTACH_WORLDORIGIN,
	PATTACH_ROOTBONE_FOLLOW
};
```
- `attachment_point`: Attachment name. You can check attachment on hlmv. Only works on `PATTACH_POINT` and `PATTACH_POINT_FOLLOW`
- Note: late-join players cannot see particle for now.
---
## Example 1
![20BECB~1](https://github.com/user-attachments/assets/908fd946-cd15-4488-9cae-1a461c3537fa)
```
	"special_boss_particle"
	{
		"particles"
		{
			"1"
			{
				"particle"			"ghost_pumpkin"
				"attachment_type"	"6"
			}
		}
		
		"plugin_name"	"ff2r_standard_trait"
	}
```
## Example 2
![20EC55~1](https://github.com/user-attachments/assets/b6d4e509-e064-4dbe-93e1-e8d828ede16a)
```
	"special_boss_particle"
	{
		"particles"
		{
			"1"
			{
				"particle"			"eye_powerup_red_lvl_4"
				"attachment_type"	"4"
				"attachment_point"	"lefteye"
			}
			"2"
			{
				"particle"			"eye_powerup_red_lvl_4"
				"attachment_type"	"4"
				"attachment_point"	"righteye"
			}
		}
		
		"plugin_name"	"ff2r_standard_trait"
	}
```
# `special_blockdropitem`
Block bosses to drop items such runes. Also support `passive_blockdropitem` for backward compatibility.
```
	"special_blockdropitem"
	{
		"plugin_name"	"ff2r_standard_trait"
	}

	"passive_blockdropitem"
	{
		"plugin_name"	"ff2r_standard_trait"
	}
```
# `special_boss_attribute`
Apply native attributes on bosses with duration. You can apply permanent attributes by setting duration to -1.0.
```
	"special_boss_attribute"
	{
		"attributes"
		{
			"dmg from ranged reduced"		"0.8 ; -1.0"	// 205
			"damage force reduction"		"0.4 ; -1.0"	// 252
			"cannot pick up intelligence"	"1.0 ; -1.0"	// 400
		}
		
		"plugin_name"	"ff2r_standard_trait"
	}
	
	"special_boss_attribute"
	{
		"attributes"
		{
			"damage force reduction"
			{
				"value"		"0.25"
				"duration"	"-1.0"
			}
		}
		
		"plugin_name"	"ff2r_standard_trait"
	}
```
# `rage_boss_attribute`
The active version of `special_boss_attribute`. This one provides `reset` parameter to remove existing attributes and applying new attributes. It will be useful for life loss change.
```
	"rage_boss_attribute"
	{
		"slot"		"0"
		"attributes"
		{
			"melee attack rate bonus"
			{
				"value"		"0.7"
				"duration"	"7.0 + (n / 10)"
			}
		}
		
		"plugin_name"	"ff2r_standard_trait"
	}
	
	"rage_boss_attribute"
	{
		"slot"		"0"
		"attributes"
		{
			"melee attack rate bonus"			"0.6 ; 7.0"
		}
		
		"plugin_name"	"ff2r_standard_trait"
	}
```
# `rage_bad_effect`
- Remove bad effect on bosses.
- Note: If you don't wanna remove stun, then you should set `sapper` and `stun` to false.
```
	"rage_bad_effect"
	{
		"slot"				"0"
		"jarate"			"true"
		"milk"				"true"
		"stun"				"true"
		"bleed"				"true"
		"marked_for_death"	"true"
		"sapper"			"true"
		"taunt"				"true"
		"stop_motion"		"false"
		
		"plugin_name"	"ff2r_standard_trait"
	}
```
# `rage_special_theme`
Playing special bgm.
- `required`: Correspond to "key". Just let it to blank.
- Note: Should update your FF2R to [this version or higher](https://github.com/Batfoxkid/Freak-Fortress-2-Rewrite/commit/a9caa98e2032473c5dc4cad260765c4e9d88d289).
```
	"rage_special_theme"
	{
		"slot"		"0"
		"required"	""
		
		"plugin_name"	"ff2r_standard_trait"
	}
	
	"sound_special_theme"
	{
		"neon_inferno/ff2/painiscupcake/rage.mp3"
		{
			"key"	""
			"time"	"16"
		}
	}
```
# special_rage_on_kill
