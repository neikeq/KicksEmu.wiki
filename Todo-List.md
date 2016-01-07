##### Misc
  - [x] ~~Udp ping schedule.~~
  - [ ] Different password for deleting characters.
  - [x] ~~Clean possible connected users on startup.~~
  - [x] ~~Quests system.~~
  - [x] ~~Random match missions.~~
  - [ ] Make use of stars and diamond emblems in room.
  - [x] ~~Display yellow ping ray icon (not only red and green).~~
  - [x] ~~Optimize stats reset method.~~
  - [ ] Validate country when updating user settings.
  - [ ] Check servers filtering and fix it if not working properly.
  - [x] ~~Fix wrong team camera when joining room.~~
  - [ ] Update packets documentation (I cannot remember the last time I touched it...).
  - [ ] Schedule NextTip message broadcasting in rooms.
  - [ ] Rename NextTip message to something like Notification (the message includes a Tip and ClubTime, GoldenTime, TournamentTime information)
  - [ ] Find a way to stop displaying the _Mission completed_ message on the match results screen, after all missions are completed.
  - [ ] Add a debug.enabled property in the configuration files. If enabled, some emulator behaviours will be disabled to ease debugging, like session closing on ping timeout.
  - [ ] Add daily rewards, like 'First match of the day'.

##### Code base
  - [ ] Replace kicksemu.io.logging with java.util.logging (why reinvent the wheel...).
  - [x] ~~Better implementation of [PlayerCache](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/game/sessions/PlayerCache.java) with [PlayerInfo](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/game/characters/PlayerInfo.java) (current one looks ugly and repetitive).~~
  - [x] ~~Sort methods in [MessageBuilder](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/network/packets/out/MessageBuilder.java) and references in [Message Handlers](https://github.com/neikeq/KicksEmu/tree/master/src/main/java/com/neikeq/kicksemu/network/packets/in/handle) by its respective id in [MessageId](https://github.com/neikeq/KicksEmu/blob/master/src/main/java/com/neikeq/kicksemu/network/packets/MessageId.java).~~

##### Matchmaking
  - [x] ~~Fix Golden Goal bug.~~
  - [x] ~~Alternative to MatchBroadcaster for lost connections.~~
  - [ ] Fix possible invalid display of checked buttons on result screen.
  - [x] ~~Do not reward with experience to players who already reached the limit.~~
  - [x] ~~Notify players in room about level updates after match.~~
  - [x] ~~Notify players in room about bonus stats updates.~~
  - [x] ~~Reconnecting system.~~

##### Club System
  - [x] ~~Website.~~
  - [x] ~~Display info in client's pop-up.~~
  - [x] ~~Club Match Server.~~
  - [ ] Tournament System.
  - [ ] Club Inventory.
    - [ ] Special items purchasing.
    - [x] ~~Club uniform.~~

##### Inventory
  - [x] ~~Limit inventory size (original limit was 70).~~
  - [x] ~~Item reselling.~~
  - [x] ~~Item merging.~~
  - [ ] Item exchange (_not gonna happen?_).
  - [ ] Update inventory after reselling item.
  - [ ] Add Random Box item.

##### History/Ranking
  - [ ] Add Shooting, Stealing and Tackling.
  - [ ] Calculate average scores and rates.
  - [ ] Fix ranking displaying in client.
  - [ ] Fix history and ranking displaying in 'Player Details' pop-up.

##### Optimizations
  - [x] ~~Reduce channel.write() calls by joining various packets into one.~~
  - [x] ~~Multiple MySql calls can be grouped in one.~~
  - [ ] Optimize ranking queries (may need to re-design the table structure).
