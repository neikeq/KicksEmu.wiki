Chat commands are a way to add new functionality by using the game chat.

You can type a command by using the prefix **#**.

**Example:** _#command [params]_

#### List of commands:

- Multiple parameters are split by commas **,**
- Optable parameters (can choose only one) are split by commas **,** inside braces **{}**
- Optional parameters are enclosed in square brackets **[]**

| Command | Parameters | Description |
|------|------|------|
| host | player_name | Set another player as the room host. Usable only by the room's master and moderators. |
| progress | [ target_level ] | Displays the experience required for the specified level (the next one if the parameter is omitted). |
| who | { host, master } | Displays the name of the room's host/master. |
| kick | player_name | Kicks a player from the room. This is useful for moderators which won't need to be the room's master to kick a player. Usable only by the room's master and moderators. |
| punish | player_name | Disconnects a player from the server. Usable by moderators only. |
| notice | notice_message | Broadcast a notice message to all the players in the server. Usable by moderators only. |
| observer | **_none_** | Enables/disables observer mode. If the player is in a room, he must leave it and rejoin to use the new mode. Usable by moderators only. |
| visible | **_none_** | Enables/disables visibility in lobby. Usable by moderators only. |
| goldentime | duration _- Format H:m (hours and minutes). If the duration equals 0:0 (or just 0), the custom golden time is disabled._ | Command to manage custom golden time schedules. Usable by moderators only. This command won't affect normal golden time scheduled. |
| block | player_name | Add a player to the ignore list. |
| unblock | player_name | Remove a player from the ignore list. |
