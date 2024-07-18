# To Install...
### Setup
download and run setup.exe
![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/9c330ec0-f0f4-46b6-862e-e2e2f4269f44)

It's not signed yet, so Windows will require you to click "more info" to run it.

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/dcc1387c-3b4a-4861-8884-a6bad89eb8b6)
![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/d22c3a22-ca2f-40d2-bde3-ad00fedbd72a)

First you need to configure your **TF2 folder**  (check the Team Fortress 2 ⚙ > "properties" > "Installed Files" > "Browse..." to see the right place - copy that folder path to this configuration) 

### Configure Twitch
Also configure your **channel user name**

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/bdda6239-0cbb-4d94-8246-5cef22d9aafc)

Then click "Link Twitch"

Log in to Twitch on your browser and grant authorization to the app to Chat as you and get notified of your Channel Point Redemptions

![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/2e5b8876-8927-41bf-9f24-f3169df78500)

if it worked you'll see
![image](https://github.com/id-rotatcepS/TF2Spectator/assets/66532903/d0c416d7-29c0-442d-baf7-9c61077abc0c)
you can close that page and you'll see the auth token is filled in on the app.

### Launch TF2
Since the 64 bit update, you have to manually configure your TF2 
![image](https://github.com/user-attachments/assets/02c4303d-fc86-4f4d-8717-dc2ec9b07625)
and add `-usercon` to your Launch Options.

And the rest of the configuration for 64 bit update is placed in the config file "TF2SpectatorRCON" that you have to use by either typing `exec TF2SpectatorRCON` in the console after launching TF2, or adding that line to your autoexec.cfg

### Commands
With Twitch linked it'll work now with a default set of commands that includes:
* !vrmode (runs "cl_first_person_uses_world_model 1;wait 20000;cl_first_person_uses_world_model 0")
* !burninggibs (useless I think...runs "cl_burninggibs 1;wait 20000;cl_burninggibs 0")
* !showposition (runs  cl_showpos 1;wait 20000;cl_showpos 0)
* !crosshair (needs a filename like "!crosshair default"; runs "cl_crosshair_file {0};wait 20000;cl_crosshair_file \"\"")
* !hitSound (runs "tf_dingalingaling_effect" and chats "Current hit sound is {1|0:0 (Default)|1:1 (Electro)|2:2 (Notes)|3:3 (Percussion)|4:4 (Retro)|5:5 (Space)|6:6 (Beepo)|7:7 (Vortex)|8:8 (Squasher)}"
* !bigguns (runs "tf_use_min_viewmodels 0;wait 20000;tf_use_min_viewmodels 1")
* !hiderate (runs "cl_showfps 0;wait 20000;cl_showfps 1")
* !boring (runs "cl_hud_playerclass_use_playermodel 0;wait 20000;cl_hud_playerclass_use_playermodel 1"

to use other commands click "Edit Commands..." - see [[Command Suggestions]]
