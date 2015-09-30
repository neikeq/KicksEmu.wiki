Chat commands are a way to add new functionality by using the game chat.

You can type a command by using the pad prefix **#**.

**Example:** _#command [params]_

- Multiple parameters are split by commas **,**
- Multiple option parameters (can choose only one) are enclosed in braces **{}**
- Optional parameters are enclosed in square brackets **[]**
- Parameters whose name is the actual required value are enclosed in quotes **'**

#### List of commands:

| Command | Parameters | Description |
|------|------|------|
| host | player_name | Set another player as the room host. Usable only by the room's master and moderators. |
| progress | [target_level] | Displays the experience required for the specified level (the next one if the parameter is omitted). |
| who | {'host', 'master'}, [room_id] | Displays the name of the specified room (the current one if _room_id_ is omitted) host/master. |
| challenge | {'cancel'} | **_cancel_**: Cancels the current challenge in club match sever. |
| kick | player_name | Kicks a player from the room. This is useful for moderators which won't need to be the room's master to kick a player. Usable only by the room's master and moderators. |
| punish | player_name | Disconnects a player from the server. Usable by moderators only. |
| notice | notice_message | Broadcast a notice message to all the players in the server. Usable by moderators only. |
| observer | **_none_** | Enables or disables observer mode. If the player is in a room, he must leave it and rejoin to use the new mode. Usable by moderators only. |
| visible | **_none_** | Enables or disables visibility in lobby. Usable by moderators only. |
| goldentime | [duration] _- Format H:m (hours and minutes). If the duration equals 0:0 (or just 0), the custom golden time is disabled._ | Manages custom golden time schedules. Usable by moderators only. This command won't affect normal golden time scheduled. If the _duration_ parameter is omitted, it prints if golden time is active or not. |
| clubtime | [duration] _- Format H:m (hours and minutes). If the duration equals 0:0 (or just 0), the custom club time is disabled._ | Manages custom club time schedules. Usable by moderators only. This command won't affect normal club time scheduled. If the _duration_ parameter is omitted, it prints if club time is active or not. |
| block | player_name | Add a player to the ignore list. |
| unblock | player_name | Remove a player from the ignore list. |
| gt | **_none_** | Displays the remaining minutes for the next golden time to start, if there is any golden time scheduled that day. |
| ct | **_none_** | Displays the remaining minutes for the next club time to start, if there is any club time scheduled that day. |

#### Server terminal commands:

| Command | Parameters | Description |
|------|------|------|
| save | {'config', 'lang'} | Save the current configuration or language settings. |
| logs | logs_enabled _- true or false_ | Enables or disables logging. |
| verb | The verbosity level for logging. Check [output levels](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/io/logging/Level.java). | Change the output verbosity level. |
| stop | **none** | Disposes and stops the emulator. |
| notice | notice_message | Broadcast a notice message to all the players in the server. |
| stats | **none** | Display the server statistics. |
| goldentime | [duration] _- Format H:m (hours and minutes). If the duration equals 0:0 (or just 0), the custom golden time is disabled._ | Manages custom golden time schedules. This command won't affect normal golden time scheduled. If the _duration_ parameter is omitted, it prints if golden time is active or not. |
| clubtime | [duration] _- Format H:m (hours and minutes). If the duration equals 0:0 (or just 0), the custom club time is disabled._ | Manages custom club time schedules. This command won't affect normal club time scheduled. If the _duration_ parameter is omitted, it prints if club time is active or not. |
| gt | **_none_** | Displays the remaining minutes for the next golden time to start, if there is any golden time scheduled that day. |
| ct | **_none_** | Displays the remaining minutes for the next club time to start, if there is any club time scheduled that day. |
