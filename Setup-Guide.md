For building the project check [this guide](https://github.com/neikeq/KicksEmu/wiki/Building).

You can find a short description about directories structure
[here](https://github.com/neikeq/KicksEmu/wiki/Directory-Tree).

### Database Creation

The projects uses MySQL to store all the data. All the SQL files are located in the directory [/misc/sql](https://github.com/neikeq/KicksEmu/tree/master/misc/sql) For everything to work well you follow these steps:

  - Running **kicksdb.sql**: The main file. It creates the database and all its tables.
  - The database needs some scheduled events to be created:
    - **e_sessions_gc.sql**: This event is responsible for deleting all expired sessions in the _sessions_ table every time it runs.
    - **e_daily_gc.sql**: This event is responsible for deleting all expired _items_, _skills_, _ceres_, _bans_ and rows in the _blacklist_ table every time it runs.
    - **e_daily_ranking.sql**: Calculates the ranking and monthly ranking (in the _ranking_ table) every day based on the players history.
    - **e_monthly_rank_reset.sql**: This event resets the monthly ranking/history (setting all of these to 0) every month.

### Users registration

You can find a basic example for user registration and password changing in the [/misc/web](https://github.com/neikeq/KicksEmu/tree/master/misc/web) directory. Keep in mind that this files are only used as a guide to show how password hashing works and how to add a new user to the database. This files are not intended for usage in real scenarios and are not made with security in mind.

### Configuration files

The emulator works with configuration files which are located at [/data/config](https://github.com/neikeq/KicksEmu/tree/master/data/config). This files must finish with the **.properties** extension, otherwise the emulator will ignore them. Only one configuration file can be used for a server instance.

The following is a list of supported types and can be accessed with its respective static getter in [Configuration](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/config/Configuration.java):

| Type | Getter |
|------|--------|
| Boolean | ```getBoolean(String key)``` |
| Byte | ```getByte(String key)``` |
| Short | ```getShort(String key)``` |
| Integer | ```getInt(String key)``` |
| String | ```getString(String key)``` |
| com.neikeq.kicksemu<br>.io.logging.Level | ```getLevel(String key)``` |

Here is some information about each property:

##### Output properties

| Property | Type | Description |
|----------|------|-------------|
| output.logging | Boolean | Specifies if logs are enabled or disabled. |
| output.verbosity | Integer | The verbosity level for logging. Range 0-3 (inclusive). Check [output levels](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/io/logging/Level.java). |

##### MySql properties

I think the meaning of these properties is pretty obvious so I'll skip the description.

| Property | Type | Default |
|----------|------|---------|
| mysql.idle.min | Integer | 5 |
| mysql.idle.max | Integer | 20 |
| mysql.user | String | root |
| mysql.password | String |  |
| mysql.host | String | 127.0.0.1 |
| mysql.port | Integer | 3306 |
| mysql.database | String | kicksdb |

##### Network properties

| Property | Type | Description |
|----------|------|-------------|
| net.backlog | Integer | Default: 50. |

##### Language property

The **lang** property is a _String_ which represents the language acronym to be used for the localization file in [/data/lang](https://github.com/neikeq/KicksEmu/tree/master/data/lang). E.x.: If this property is set to **_en_**, the server will use the file **_lang_en.properties_** for localization.

##### Game properties

The next list contains all the properties required for any type of server (game.type).

| Property | Type | Description |
|----------|------|-------------|
| game.id | Short | The server id. In case of authentication server this value is ignored and the id is always 99. |
| game.type | String | Determines the type of game server we are running. Default is MAIN. Check all possible values [here](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/game/servers/ServerType.java). |
| game.users.max | Short | The maximum number of connected users allowed. |
| game.tcp.port.factor | Short | Port factor for the Tcp server. The port to use is equal to the port factor + the __game.id__. Default value is 1200. E.x.: 1200 + 1 = the port for the server to bind to is 1201. |

**NOTE:** The following properties are only required for servers whose **game.type** property is not set to **main** (game servers).

| Property | Type | Description |
|----------|------|-------------|
| game.udp.port.factor | Short | Same as __game.tcp.port.factor__ but for Udp server. Default value is 1300. |
| game.address | String | Ip address of the server. Required for the client to connect. |
| game.name | String | Name of the server to display in the 'server list' screen. |
| game.filter | Short | This filter determines in which tab of the client's 'server list' screen this server should appear. By default the value is set to 1 (the main tab). Check [ServerFilters](https://github.com/neikeq/KicksEmu/blob/master/doc/ServerFilters). |
| game.level.min | Byte | Minimum player level allowed to join this game server. |
| game.level.max | Byte | Maximum player level allowed to join this game server. |
| game.rewards.exp | Integer | The experience rewards factor. By default 1. The final experience reward equals **experience * game.rewards.exp**. E.x.: If set to 2, players will receive double amount experience. |
| game.rewards.point | Integer | The points rewards factor. By default 1. The final points reward equals: **points * game.rewards.point**. E.x.: If set to 2, players will receive double amount points. |
| game.rewards.cash | Integer | Currently ignored. |
| game.rewards.practice | Boolean | If set to true, players can receive rewards for finishing a training match (requires match to finish at countdown 0 and with at least 3 goals scored by the player). |
| game.match.broadcast | Boolean | There is a bug with client which makes players not to be able to communicate each other. In this case the client will send the game udp packets to the server and this one will send it to the target/s. If set to false, server won't broadcasts this packets to the targets. As this is an unnecessary waste of bandwidth for server, I am currently looking for an alternative. |
| game.match.bonus.lowers | Boolean | Enables/disables rewards bonus for lower levels based on average level in room. |
| game.match.result.force | Boolean | If enabled, match will end forcibly when a player disconnects. Otherwise the match will continue until it finishes either by timeout or golden goal. |
| game.proxy.enabled | Boolean | Determines if the server must handle proxy packets. |

##### Table properties

The following properties are optional and allows to override table file names (not to be confused with the path).

| Property | Type |
|----------|------|
| table.skill | String |
| table.cele | String |
| table.learn | String |
| table.item.free | String |
| table.item | String |
| table.bonus | String |
| table.option | String |
| table.level | String |
| table.mission | String |
| table.golden.time | String |
| table.club.time | String |
| table.tips | String |


### Running

For running the emulator after building it, you can do either execute **`./run` for unix** or **`run.bat` for windows** to run the class files or using directly the jar artifacts.

[Read this](https://github.com/neikeq/KicksEmu/wiki/Building#running) for more information.

##### Running with custom configuration files

The default configuration file used is **config.properties**, and if this file cannot be found/loaded the configuration will be initialized with the [default values](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/config/Configuration.java#L33). But in most cases, specially when running a game server, you will need to specify a custom configuration file to be used. This can be done by passing this file name (**not the path**) as the first argument when running the emulator. Optionally, the file extension **.properties** can be skipped for this argument.

E.x.:

| Unix | Windows | Description |
|------|---------|-------------|
| `./run config` | `run.bat config` | Runs with _data/config/config.properties_ file |
| `./run config_game_one` | `run.bat config_game_one` | Runs with _data/config/config_game_one.properties_ file |
