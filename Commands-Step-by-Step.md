Let's say you want to add a command that changes your game to black and white for a few minutes.
1. what tf2 console command does that? - _sometimes that takes a little research._
 * `mat_projection 4;wait 20000;mat_projection 0`
2. what channel point redeem do you want to make it happen?
 * `TF2 Noir Movie`
3. what chat command (if any) do you want to make it happen?
 * `!noir`

Open the command editing window with "Edit TF2 Spectator Commands..."

![image](https://github.com/user-attachments/assets/5c96d1ef-a8fc-45c9-b0f1-01a2991464a8)

Click the "+" to add a new command row

![image](https://github.com/user-attachments/assets/e9504a94-6b99-433b-8fdb-eeaf06e56dfd)
* change the _NameAndAliases_ from "NAME" to `TF2 Noir Movie`
* change the _CommandFormat_ from "COMMAND" to `mat_projection 4;wait 20000;mat_projection 0`
* edit the _CommandHelp_ to `Make my game look like a Noir movie for a few minutes`
* optionally edit the _ResponseFormat_ to `{0} decided to have us all watch {random|in Noir mode|an old movie|black and white movies} for a few minutes!`

Click the "+" to add a new command row - this will be to add "!noir" as a free alias for "TF2 Noir Movie"
* change the _NameAndAliases_ from "NAME" to `!noir`
* change the _CommandFormat_ from "COMMAND" to `TF2 Noir Movie`

Close the Edit window to save it.

In Twitch Viewer Rewards add a **Channel Points Custom Reward** named exactly `TF2 Noir Movie`

If you want to disable the (free) alias, just change the name so it doesn't start with "!" like `DISABLED!noir` - or you can of course delete it by pressing the Delete key while the row is selected.

If you want the **Channel Points Custom Reward** to have a emoji in it or you change the name a lot, use the "redeem id" instead (the first time the named Reward redeem is used, an alias is automatically created using the "redeem id" - after that you can freely rename the reward and it will still work).


