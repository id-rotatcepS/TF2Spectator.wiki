Console Command references: 
* [TF2 Wiki - useful console commands](https://wiki.teamfortress.com/wiki/List_of_useful_console_commands#cl_commands)
* [Valve Wiki - console commands](https://developer.valvesoftware.com/wiki/List_of_Team_Fortress_2_console_commands_and_variables)
* [Reddit - TF2 Script Help](https://www.reddit.com/r/tf2scripthelp/wiki/index/)

# Some interesting TF2 Spectator commands

## VR mode
* cl_first_person_uses_world_model 1;tf_taunt_first_person 1;wait 20000;cl_first_person_uses_world_model 0;tf_taunt_first_person 0
* turns on VR mode for a few minutes

## map vote
* next_map_vote {1|a:0|b:1|c:2|first:0|second:1|third:2|current:0|stay:0|zero:0|one:1|two:2}
* End-of-Round vote for map choice 0, 1, or 2 (A, B, or C; first, second, or third)

## showPosition
*	cl_showpos 1;wait 20000;cl_showpos 0
*	turns on game position info for a few minutes

# crosshairs
## crosshair aim reset
*	voicemenu 0 1;cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200
*	gives me normal crosshair settings.

## yes!
*	voicemenu 0 6;cl_crosshair_file crosshair3;cl_crosshair_blue 0;cl_crosshair_green 255;cl_crosshair_red 0;cl_crosshair_scale 3000;wait 500;cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200
*	visually notify me of a positive indication
## no!
*	voicemenu 0 7;cl_crosshair_file crosshair4;cl_crosshair_blue 0;cl_crosshair_green 0;cl_crosshair_red 255;cl_crosshair_scale 2000;wait 500;cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200
*	visually notify me of a negative indication

## scope in
*	voicemenu 2 6;cl_crosshair_file crosshair3;cl_crosshair_blue 0;cl_crosshair_green 0;cl_crosshair_red 0;cl_crosshair_scale 3000;wait 20000;cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200
*	make every class stare down the sniper scope for a few minutes.

## cataracts
*	voicemenu 2 5;cl_crosshair_file crosshair5;cl_crosshair_blue 255;cl_crosshair_green 255;cl_crosshair_red 255;cl_crosshair_scale 3000;wait 10000; cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200;
*	simulation of when I turned 44

## macular degeneration
*	voicemenu 2 5;cl_crosshair_file crosshair5;cl_crosshair_blue 0;cl_crosshair_green 0;cl_crosshair_red 0;cl_crosshair_scale 100;cl_crosshairalpha 200;wait 1000;cl_crosshair_scale 200;wait 1000;cl_crosshair_scale 400;wait 1000;cl_crosshair_scale 800;wait 1000;cl_crosshair_scale 1600;wait 1000;cl_crosshair_scale 3200; wait 5000; cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200;
*	simulation of macular degeneration over time
*	While there is no cure for macular degeneration, quitting smoking, or never starting, is an important way to prevent AMD.

## crosshair aim
*	cl_crosshair_file {1}
*	needs one argument (like crosshair1, crosshair2 ...) - changes the crosshair to that file

### aimPlusDot
*	cl_crosshair_file crosshair1
*	-!-
### aimTeeDot
*	cl_crosshair_file crosshair2
*	-,-
### aimCircle
*	cl_crosshair_file crosshair3
*	o - a little like the projectile open circle crosshair
### aimEx
*	cl_crosshair_file crosshair4
*	x
### aimDot
*	cl_crosshair_file crosshair5
*	.
### aimPlusOpen
*	cl_crosshair_file crosshair6
*	-:-
### aimPlus
*	cl_crosshair_file crosshair7
*	+ - a little like the melee wide cross crosshair 
### aimStock
*	cl_crosshair_file default
*	(.) - like the weapon-spread crosshair
### aimBrrr
*	cl_crosshair_file notafile
*	!%%!

## crosshair aim size
*	cl_crosshair_scale {1}
*	needs number argument - changes crosshair size from default scale size of 32

## crosshair color
### crosshair aim red
*	cl_crosshair_red {1}
*	set the crosshair red
*	aim color is now using {cl_crosshair_red} Red, {cl_crosshair_green} Green, and {cl_crosshair_blue} Blue
### crosshair aim green
*	cl_crosshair_green {1}
*	set the crosshair green
*	aim color is now using {cl_crosshair_red} Red, {cl_crosshair_green} Green, and {cl_crosshair_blue} Blue
### crosshair aim blue
*	cl_crosshair_blue {1}
*	set the crosshair blue
*	aim color is now using {cl_crosshair_red} Red, {cl_crosshair_green} Green, and {cl_crosshair_blue} Blue
### aim Blue
*	cl_crosshair_blue 255;cl_crosshair_green 0;cl_crosshair_red 0
*	make the crosshair blue
*	aim color is now using {cl_crosshair_red} Red, {cl_crosshair_green} Green, and {cl_crosshair_blue} Blue
### aim Yellow
*	cl_crosshair_blue 0;cl_crosshair_green 255;cl_crosshair_red 255
*	make the crosshair yellow
*	aim color is now using {cl_crosshair_red} Red, {cl_crosshair_green} Green, and {cl_crosshair_blue} Blue

## FOV?
what's the actual default?
* viewmodel_fov {1};wait 20000;viewmodel_fov 85
* fov_desired {1};wait 20000;fov_desired 90

## hit sounds
* hitDefault: tf_dingalingaling_effect "0"
* hitElectro
* hitNotes
* hitPercussion
* hitRetro
* hitSpace
* hitBeepo
* hitVortex
* hitSquasher
* killDefault:	tf_dingalingaling_last_effect "0"

...

* tf_dingalingaling_effect
*	What hit sound is in use?
*	Current hit sound is {1|0:0 (Default)|1:1 (Electro)|2:2 (Notes)|3:3 (Percussion)|4:4 (Retro)|5:5 (Space)|6:6 (Beepo)|7:7 (Vortex)|8:8 (Squasher)}

## users
*	users
*	list users on server
*	{1}

## taunt By Name
*	taunt_by_name {1}
*	If it's equipped (and you got the name right), then it happens! ("!tauntByName Taunt: The Schadenfreude")

## death
* kill
*	instant death in game

...

* explode;wait 1500;explode
*	explosive instant death in game

## Big Guns
*	tf_use_min_viewmodels 0;wait 20000;tf_use_min_viewmodels 1
*	turns off "min viewmodels" for a few minutes

## HIDERATE!
*	cl_showfps 0;wait 20000;cl_showfps 1
*	turns off the game fps display for a few minutes

## boring HUD
*	cl_hud_playerclass_use_playermodel 0;wait 20000;cl_hud_playerclass_use_playermodel 1
*	turns off the 3d playermodel for a few minutes... kinda boring...like jpuck always has on

## Inspect Item
*	+inspect;wait 60;-inspect
*	inspect other player items or my held weapon

## tf2 party chat...
*	say_party {0} in twitch says: '{1}'
*	e.g. "!sayParty Hi" says Hi to my party in tf2

## doesn't work?

### stop Weather
*	tf_particles_disable_weather 0;wait 20000;tf_particles_disable_weather 1
*	turns off weather effects for a few minutes? didn't work on Carrier's snow.

### aim Opacity
*	cl_crosshairalpha {1}
*	needs a number from 0-255 - changes how opaque the crosshair is from default 200
