Console Command references: 
* [TF2 Wiki - useful console commands](https://wiki.teamfortress.com/wiki/List_of_useful_console_commands#cl_commands)
* [Valve Wiki - console commands](https://developer.valvesoftware.com/wiki/List_of_Team_Fortress_2_console_commands_and_variables)
* [Reddit - TF2 Script Help](https://www.reddit.com/r/tf2scripthelp/wiki/index/)

# Some interesting TF2 Spectator commands

Copy rows from here and paste into blank rows in the commands editor.  Use a `!name` (or add a `!alias` for the name) for chat commands or add a redeem that matches the name (or alias) for channel points.
<!-- new entries copied/pasted from editor, add bars in front of each column , and \-escape bars that were in the pasted data -->

These are some aliases to commands that are built in (hardcoded into TF2 Spectator because they require special processing):
| name/alias | command | info
|-|-|-
| !class	| tf2 class selection	| (alias for built-in that translates words and numbers to specific class selections. kills me if that setting is turned on.)	 
| !aimColor	| crosshair aim color...	| (alias for built-in that translates words to colors)	 
| !bot	| kick a bot...	| (alias for Bot Kicker built-in that suggests a player name as a bot)	 
| !bots	| list bots	| (alias for Bot Kicker built-in that lists players in game considered bots)	 

## Major annoyances (in addition to the built-in `tf2 class selection`)
| name/alias | command | help | chat response |
|-|-|-|-|
| Force Melee	| alias forcemelee "slot3;wait 10;forcemelee";forcemelee;wait 20000;alias forcemelee;slot1;	| Force slot 3 weapon for several minutes	| Melee Only!? Noooo!
| tf2 die	| kill;wait 1000;kill;wait 1000;kill	| instant death in game	| Why, {0}? WHYYYYY?
| tf2 explode	| explode;wait 1000;explode;wait 1000;explode	| explosive instant death in game	| Why, {0}? WHYYYYY?
| RTD	| {random\|echo Explode!;explode\|echo Long_Arms;viewmodel_fov 160;wait 20000;viewmodel_fov 54\|echo VR_Mode;wait 1;cl_first_person_uses_world_model 1;tf_taunt_first_person 1;wait 20000;cl_first_person_uses_world_model 0;tf_taunt_first_person 0\|echo Big _Guns;wait 1;tf_use_min_viewmodels 0;wait 20000;tf_use_min_viewmodels 1}	| Roll The Dice! will you get VR mode? Explode? Big Guns? ...	| {0} rolled {1}
| taunt By Name | taunt_by_name {1} | If it's equipped (and you got the name right), then it happens! (e.g. "Taunt: The Schadenfreude")
| Force Uber	| slot2;wait 200;+attack2;wait 32;-attack2	| Force Right Click with slot 2 weapon (activate Uber if medic is charged - Cleaner's Carbine crikey, detonate stickies, cloak/uncloak, etc. depending on class)	| 

## Stacking display annoyances
| name/alias | command | help | chat response |
|-|-|-|-|
| Black & White	| mat_color_projection 4;play ui/projector_movie.wav;wait 20000;mat_color_projection 0;play ui/projector_screen_up_long.wav	| Changes the game to Black & White for a few minutes	| a few minutes of TF2 in the 1950s - how do you tell what team they're on?
| Jarate | play vo/sniper_JarateToss01.mp3;mat_color_projection 1;wait 350;play weapons/jar_explode.wav;playgamesound Halloween.MerasmusCastJarateSpellRare;wait 20000;mat_color_projection 0 | Hits the streamer with a Jarate curse | 
| Pixelated	| mat_viewportscale 0.1;wait 20000;mat_viewportscale 1	| Changes the game to giant pixels for a few minutes	| a few minutes of TF2 in the 1980s
| Dream Mode	| mat_bloom_scalefactor_scalar 50;wait 20000;mat_bloom_scalefactor_scalar 1	| Gives a lighting bloom effect like we're playing in a glowy dream	| a few minutes with everything looking kind of dreamy
| show position | cl_showpos 1;wait 20000;cl_showpos 0 | turns on game position info for a few minutes | a few minutes with too much information

NOTE: Pixelated depends on your resolution - if you play with very high resolution try using "0.05" instead of "0.1"
NOTE: Jarate and Black & White don't stack with each other.

## mutually exclusive HUD annoyances
| name/alias | command | help | chat response |
|-|-|-|-|
| VR mode	| cl_first_person_uses_world_model 1;tf_taunt_first_person 1;wait 20000;cl_first_person_uses_world_model 0;tf_taunt_first_person 0	| turns on VR mode for a few minutes	
| Big Guns	| toggle tf_use_min_viewmodels;wait 20000;toggle tf_use_min_viewmodels	| toggles "min viewmodels" for a few minutes	| Guns are {tf_use_min_viewmodels\|1:small\|0:big} for a few minutes
| Long Arms	| viewmodel_fov 160;wait 20000;viewmodel_fov 54	| giant "viewmodel FOV" for a few minutes	
| No Guns	| toggle r_drawviewmodel;wait 20000;toggle r_drawviewmodel	| toggles "draw viewmodel" for a few minutes	| Guns are {r_drawviewmodel\|1:showing\|0:hidden} for a few minutes

## mostly harmless
| name/alias | command | help | chat response |
|-|-|-|-|
| vote next map...	| next_map_vote {1\|a:0\|b:1\|c:2\|first:0\|second:1\|third:2\|current:0\|stay:0\|zero:0\|one:1\|two:2}	| End-of-Round vote for map choice 0, 1, or 2 (A, B, or C; first, second, or third)	
| !vote | vote next map... | (alias)
| !voteA	| next_map_vote 0	| End-of-Round vote for the 1st map option (next_map_vote 0)	
| !voteB	| next_map_vote 1	| End-of-Round vote for the 2nd map option (next_map_vote 1)	
| !voteC	| next_map_vote 2	| End-of-Round vote for the 3rd map option (next_map_vote 2)	
| HUD player model	| toggle cl_hud_playerclass_use_playermodel;wait 20000;toggle cl_hud_playerclass_use_playermodel	| toggles the 3d playermodel for a few minutes... kinda boring when off...like jpuck always has	| 3d player class model is {cl_hud_playerclass_use_playermodel\|1:on\|0:off} for a few minutes
| !mapfps	| toggle cl_showfps;wait 20000;toggle cl_showfps	| toggles the display of game fps and map name for a few minutes	
| Inspect Item	| +inspect;wait 60;-inspect	| inspect my held weapon or other player items	
| !inspect	| Inspect Item	| (alias)	
| tf2 party chat...	| say_party {0} in twitch says: '{1}'	| e.g. "!sayParty Hi" says Hi to my party in tf2 if !sayParty is an alias for this command	
| !quack	| play ambient/bumper_car_quack{random\|1\|2\|3\|4\|5\|9\|11}.wav	| plays a duck journal sound effect	
| !hitSound	| tf_dingalingaling_effect	| What hit sound is in use?	| Current hit sound is {1\|0:0 (Default)\|1:1 (Electro)\|2:2 (Notes)\|3:3 (Percussion)\|4:4 (Retro)\|5:5 (Space)\|6:6 (Beepo)\|7:7 (Vortex)\|8:8 (Squasher)}
| Medic Radar	| hud_medicautocallers 1;Hud_MedicAutocallersThreshold 150; wait 200; Hud_MedicAutocallersThreshold 75	| Give medic a panic attack (show callouts on all teammates)

## crosshair jokes (in addition to the built-in `crosshair aim color...`)
| name/alias | command | help | chat response |
|-|-|-|-|
| Rainbow	| alias rainbowAim "incrementvar cl_crosshair_red 50 255 2;incrementvar cl_crosshair_green 50 255 3;incrementvar cl_crosshair_blue 50 255 4;wait 10;rainbowAim";rainbowAim;wait 20000;alias rainbowAim;	| rainbow of crosshair colors for several minutes.	| Every crosshair of the rainbow!
| crosshair aim...	| cl_crosshair_file {1\|1:crosshair1\|2:crosshair2\|3:crosshair3\|4:crosshair4\|5:crosshair5\|6:crosshair6\|7:crosshair7\|reset:""\|normal:""\|(.):default\|():default\|Stock:default\|PlusDot:crosshair1\|T:crosshair2\|TeeDot:crosshair2\|o:crosshair3\|Circle:crosshair3\|x:crosshair4\|Ex:crosshair4\|.:crosshair5\|Dot:crosshair5\|PlusOpen:crosshair6\|+:crosshair7\|Plus:crosshair7}	| needs one argument (like crosshair1, crosshair2 ...) - changes the crosshair to that file	
| crosshair aim size...	| cl_crosshair_scale {1\|default:32\|normal:32\|giant:3000\|big:100}	| needs number argument - changes crosshair size from default scale size of 32	
| crosshair aim reset	| voicemenu 0 1;cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200	| gives me normal crosshair settings.	
| aim blue | cl_crosshair_blue 255;cl_crosshair_green 0;cl_crosshair_red 0 | make the crosshair blue
| aim yellow | cl_crosshair_blue 0;cl_crosshair_green 255;cl_crosshair_red 255 | make the crosshair yellow
| !aimBrrr	| cl_crosshair_file notafile;wait 20000;cl_crosshair_file ""	| aim go brrrrrrr (missing texture) for a few minutes	
| scope in	| voicemenu 2 6;cl_crosshair_file crosshair3;cl_crosshair_blue 0;cl_crosshair_green 0;cl_crosshair_red 0;cl_crosshair_scale 3000;wait 20000;cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200	| make every class stare down the sniper scope for a few minutes.	
| cataracts	| voicemenu 2 5;cl_crosshair_file crosshair5;cl_crosshair_blue 255;cl_crosshair_green 255;cl_crosshair_red 255;cl_crosshair_scale 3000;wait 10000; cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200;	| simulation of getting cataracts for a few minutes	
| macular degeneration	| voicemenu 2 5;cl_crosshair_file crosshair5;cl_crosshair_blue 0;cl_crosshair_green 0;cl_crosshair_red 0;cl_crosshair_scale 100;cl_crosshairalpha 200;wait 1000;cl_crosshair_scale 200;wait 1000;cl_crosshair_scale 400;wait 1000;cl_crosshair_scale 800;wait 1000;cl_crosshair_scale 1600;wait 1000;cl_crosshair_scale 3200; wait 5000; cl_crosshair_file "";cl_crosshair_blue 200;cl_crosshair_green 200;cl_crosshair_red 200;cl_crosshair_scale 32;cl_crosshairalpha 200;	| simulation of macular degeneration over time	| My vision is slowly deteriorating in game. While there is no cure for macular degeneration, quitting smoking, or never starting, is an important way to prevent AMD.

## chat-only commands
| name/alias | command | help | chat response |
|-|-|-|-|
| !8ball | echo n/a | Find out what the Magic 8 Ball thinks | The Magic 8 Ball responds: {random\|It is certain\|It is decidedly so\|Without a doubt\|Yes definitely\|You may rely on it\|As I see it, yes\|Most likely\|Outlook good\|Yes\|Signs point to yes\|Reply hazy, try again\|Ask again later\|Better not tell you now\|Cannot predict now\|Concentrate and ask again\|Don’t count on it\|My reply is no\|My sources say no\|Outlook not so good\|Very doubtful} |
| !hug | echo {1} |   | {0} {random\|hugs\|shows some love to\|brings it in with} {1} |

## doesn't work?

### users 
* users
* list users on server 
* {1}

### stop Weather
*	tf_particles_disable_weather 0;wait 20000;tf_particles_disable_weather 1
*	turns off weather effects for a few minutes? didn't work on Carrier's snow.

### aim Opacity
*	cl_crosshairalpha {1}
*	needs a number from 0-255 - changes how opaque the crosshair is from default 200
