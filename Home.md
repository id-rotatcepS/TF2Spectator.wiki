Welcome to the TF2 Spectator wiki!

# TF2 Spectator
This is just a little Windows program to link your streaming channel on Twitch with your Team Fortress 2 game so your chat's commands or Point Redemptions can run console commands in your TF2 game.

# Installing
Run the setup.exe on the Releases page (I don't own a security signature, so Windows requires you to say "no really, I trust this install"...sorry).
Each time you run it in the future it will check for published updates and offer to install them.

# Setup

## TF2 Bot Detector users
* find your Bot Detector's logs folder and paste that path into the appropriate place.  It will be scanned for new files and the new files will be scanned for rcon options used to launch TF2 so it can copy them and share the Rcon port.
* launch tf2_bot_detector and have it launch TF2
* if you have to quit TF2 and relaunch it without closing tf2_bot_detector, click the "Re-scan current log" button to update the changed rcon values.

## Others
* find your TF2 app folder where hl2.exe is and paste that path into the appropriate place.
* set anything for the Rcon password
* set a number like 45000 for the Rcon port
* click "Launch TF2"
OR
* go to TF2 in your steam library and edit "properties" and "Launch Options" and add the 5 settings mentioned in the app to your current launch options.  Make sure the password and port match the settings in the app, and update them if you change those settings.

## Twitch Setup
* enter your username in the Twitch config and click "Link Twitch"
* The first time it will start an authorization request - log into Twitch and grant permissions to this app.  It will save an authorization token so it doesn't have to do that in the future.
* TF2 Spectator will read your chat, listen for your channel point redemptions, and chat responses to commands as you.

## Commands
* By default a hardcoded set of commands is configured, but you'll want to make your own.
* Create a file named TF2SpectatorCommands.tsv (in the same folder as the .exe) - this is a tab-separated-values file that you could edit in Excel (or just Notepad).
* each line of the file sets up one command with a set of 4 values with a TAB in between each one.
1. the command name and alternate name aliases
2. the command to run in the tf2 console
3. optionally the help text description for the command
4. optionally something to say in chat after the command is run

### command name and aliases
If the command name starts with !, it's a free chat command where the user types `!myCommand` or `!myCommand text to use in command`.
If the command does not start with !, then it's the id or title of a channel points redemption.
If you want both or some additional names/titles/ids to make the command happen, just type them all with a | between them.
`!myCommand|!myOtherCommand|My Point Redemption`

### tf2 console command
Anything you can type in the console can be put here.
* If you add `{0}` it will be replaced by the username of the person who requested the command.
* If you add `{1}` it will be replaced by the "text to use in the command" from the user.
* If you add e.g. `{fov_desired}` it will be replaced by the output after examining that variable or running that command.
* You can further substitute the above replacements with your own interpretation by adding mapping information.
For instance if the user's is prompted to enter the {1} text as "1, 2, or 3" but you want that to choose one of 3 phrases to say you can map the text from 1, 2, or 3 to yes, no, or maybe. Like `say_team {1|1:yes|2:no|3:maybe}`

### help text
When a user types `!help myCommand` TF2 Spectator will respond to chat with this text

### post-command chat
After the command runs, if this isn't empty, TF2 Spectator will say this text to chat.
* If you add `{0}` it will be replaced by the username of the person who requested the command.
* If you add `{1}` it will be replaced by the text result from running the command.  Depending on the commands, this could be empty or could be several lines of text.
* If you add e.g. `{fov_desired}` it will be replaced by the output after examining that variable or running that command.
* You can further substitute the above replacements with your own interpretation by adding mapping information.
For instance if you want to give names to the values in a variable `The current server has {tf_damage_disablespread|0:random damage spread enabled|1:random damage spread disabled}`


