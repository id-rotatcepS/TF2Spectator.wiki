To Install...

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/cd7cc3f0-2166-4c2e-8489-670b7d4ab0a5)

Download a release zip

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/7fc8e7a1-a473-447f-8375-49dfcbbb470e)

Unzip ...
![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/91e99cbe-acb1-402d-bfd0-895801215644)

and try launching it. 

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/d3468cfb-c913-4932-a823-1e6052bd4f20)

It's not signed yet, so Windows will require you to click "more info" to run it.

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/dcc1387c-3b4a-4861-8884-a6bad89eb8b6)
![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/d22c3a22-ca2f-40d2-bde3-ad00fedbd72a)

If it fails to launch, you probably don't have the required version of .NET installed.  Download and install it from microsoft: https://catalog.update.microsoft.com/Search.aspx?q=4073120

When it's launched you need to configure your **TF2 folder** (or better, tf2_bot_detector logs folder if you use it) 

Also configure your **channel user name**

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/bdda6239-0cbb-4d94-8246-5cef22d9aafc)

Click "Link Twitch"

Log in to Twitch on your browser and grant authorization to the app to Chat as you and get notified of your Channel Point Redemptions

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/2e5b8876-8927-41bf-9f24-f3169df78500)

if it worked you'll see
![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/d0c416d7-29c0-442d-baf7-9c61077abc0c)
you can close that page and you'll see the auth token is filled in on the app.

Click Launch TF2 (or better, launch from tf2_bot_detector if it's configured)

With Twitch linked it'll work now with a default set of commands:
* !vrmode (runs "cl_first_person_uses_world_model 1;wait 20000;cl_first_person_uses_world_model 0")
* !burninggibs (useless I think...runs "cl_burninggibs 1;wait 20000;cl_burninggibs 0")
* !showposition (runs  cl_showpos 1;wait 20000;cl_showpos 0)
* !crosshair (needs a filename like "!crosshair default"; runs "cl_crosshair_file {0};wait 20000;cl_crosshair_file \"\"")
* !hitSound (runs "tf_dingalingaling_effect" and chats "Current hit sound is {1|0:0 (Default)|1:1 (Electro)|2:2 (Notes)|3:3 (Percussion)|4:4 (Retro)|5:5 (Space)|6:6 (Beepo)|7:7 (Vortex)|8:8 (Squasher)}"
* !bigguns (runs "tf_use_min_viewmodels 0;wait 20000;tf_use_min_viewmodels 1")
* !hiderate (runs "cl_showfps 0;wait 20000;cl_showfps 1")
* !boring (runs "cl_hud_playerclass_use_playermodel 0;wait 20000;cl_hud_playerclass_use_playermodel 1"

to use other commands you have to create a tab-separated-values file in the same folder as the .exe named TF2SpectatorCommands.tsv - see the other wiki page.

