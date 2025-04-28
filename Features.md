The following list of features applies to the latest release and so not all features will be present in older versions of the plugin.

## Index
1. [Supports multiple arenas](#multiple-arenas)
1. [Automatic arena regeneration](#automatic-arena-regeneration)
1. [Configurable block destroy delay](#configurable-block-destroy-delay)
1. [Force-start voting system](#force-start-voting-system)
1. [Force-start command with permission](#force-start-command)
1. [Custom Events](#custom-events)
1. [Parties](/steve4744/TNTRun/wiki/Parties)
1. [Join fee can be set per arena](#join-fee)
1. [Join fee currency can be money or Minecraft material](#join-fee)
1. [Configurable anti-camping system](#anti-camping-system)
1. [Custom messages](#custom-messages)
1. [Formatting codes support](#formatting-codes)
1. [Full tab completion based on permissions](#tab-completion)
1. [Kits - can be enabled per arena](#kits)
1. [Heads - interfaces with HeadsPlus plugin](#heads)
1. [Signs](/steve4744/TNTRun/wiki/Signs)
1. [Configurable per-arena time limit](#time-limit)
1. [Configurable per-arena countdown](#countdown)
1. [Configurable sounds](#sounds)
1. [Customisable arena join menu](#join-menu)
1. [Autojoin command to join first available arena](#auto-join)
1. [In-game scoreboard](/steve4744/TNTrun/wiki/Scoreboard)
1. [Titles and bossbars](#titles-and-bossbars)
1. [Spectator system](#spectators)
1. [Player stats](#player-stats)
1. [Leader board](#leaderboard)
1. [Auto updating leader board sign](#)
1. [Arena leave checker](#)
1. [Customizable shop](#)
1. [PVP can be enabled/disabled per arena](#)
1. [Player rewards](#)
1. [Built-in placeholder support](#)
1. [MySQL support](#)
1. [Bungeecord support](#)
1. [One player test mode](#)

***

## Multiple arenas
Multiple arenas can be created in a world or across multiple worlds. The plugin is fully compatible with the Multiverse group of plugins.


## Automatic arena regeneration
At the end of a game all the blocks broken by players stepping on them will be automatically regenerated. The time allowed for the regeneration (before players can rejoin the arena) can be set in the config file for each arena. The default is 60 ticks (3 seconds).

## Configurable block destroy delay
If your arena experiences some lag or delay before blocks are broken underneath a player, the 'game level destroy delay' setting can be changed in the arena config file. The default is 8 ticks which should be good for the majority of arenas.


## Force-start voting system
Players waiting in an arena can vote to force-start the arena before the minimum number of players is reached. The number of votes required is determined by the values of 'votepercent' and 'minplayers' set for the arena.

For example, to allow 2 players to be able to force-start an arena when 'minplayers' is set to 3.<br>
When the first player votes, the arena will have 1/3 (33%) votes, and when the second player votes the arena will have 2/3 (66%) votes.
The 'votepercent' should be set to 0.65 (65%) or less to allow the force-start.

If 'minplayers' is changed to 4, two votes would not be enough to force-start the arena because 2/4 (50%) is less than the 'votepercent' (65%).
In this case 3 votes would be required as 3/4 (75%) is greater than the 'votepercent'.

The value of 'votepercent' is specified as a decimal between 0 and 1. The default is 0.75.

## Force start command
If you wish to give certain players the ability to force start an arena before the minimum number of players has been achieved, they can be given the 'tntrun.start' permission. They will then be able to run the command '/tntrun start [arena]'.


## Custom events
The current list of events are:

    PlayerJoinArenaEvent
    PlayerLeaveArenaEvent
    PlayerWinArenaEvent
    PlayerSpectateArenaEvent
    ArenaStartEvent
    ArenaTimeoutEvent
    RewardWinnerEvent

Each custom player event will give you the player object and also the arena.
The arena events will return the arena object.

Example usage:
```java
@EventHandler
public void onPlayerJoinArena(PlayerJoinArenaEvent event) {

    Player player = event.getPlayer();
    String arena = event.getArena().getArenaName();

    getLogger().info("TNTRun_reloaded: Player " + player.getName() + " has joined arena " + arena.getArenaName())
}
```

## Join fee
Each arena can be configured to charge a fee to join the arena. This can be monetary or any Minecraft item such gold_nuggets. This can be enabled using commands `/trsetup setfee` and (to use a minecraft item as currency) `/trsetup setcurrency`.


## Anti-camping system
When the arena countdown reaches 5 seconds, all the players in the arena are teleported back to the arena spawn point. This can be disabled or amended in the plugin config file.


## Custom messages
All in-game messages are customisable in the _messages.yml_ file. A message can be suppressed by setting the value to an empty string using 2 single quotes.  
The messages can be reloaded using command _**/trsetup reloadmsg**_.

See the [Language Support](/steve4744/TNTrun/wiki/Language-Support) section for information on translating the messages into your chosen language.


## Formatting Codes
Most of the strings in _messages.yml_ support Bukkit colour (_&6_) and formatting (_&l_) codes as well as hex/rgb colours (_<#ff11aa>_). See the [Scoreboard](/steve4744/TNTrun/wiki/Scoreboard) section for details on using colour codes in the scorebboards.


## Tab-completion
Full tab completion for all commands is enabled. Players will only be able to see commands that they have permissions to use.


## Kits
A kit is a set of items, weapons, food and potions that can be allocated to players at the start of a game.  
A kit is created with command _**/trsetup addkit [kitname]**_

The addkit command adds all the items in your inventory including armour and active potion effects to the kit.  
Kits are enabled on a per arena basis using command _**/trsetup enablekits [arena]**_  
Players joining an arena (with kits enabled) will be allocated a random kit from those that have been created. If there is only one kit, everyone will receive the same kit.

A kit can also be linked to an arena using command _**/trsetup linkkit {arena} {kit}**_. Every player joining the arena will then receive the same kit.

If more than one kit is linked to an arena, by default players will receive a random kit from this list.  
To force all players to receive the same linked kit, set the following in the _{arena}.yml_ file.
```yaml
randomLinkedKit: false
```

The list of available kits can be displayed with command _**/tr listkits**_  
The contents of a kit can be displayed with command _**/tr listkit [kitname]**_  
A kit can be deleted with command _**/trsetup deletekit [kitname]**_  

Item slot 9 in the hotbar will always be the configured 'leave' item for the arena unless removed in the config.


## Heads
An optional feature is to allow players to purchase different heads to wear during the game. To enable this feature you will need to have the plugin [HeadsPlus by Thatsmusic99](https://www.spigotmc.org/resources/40265/) installed on your server.

After joining the arena, players can use a hotbar item to open the HeadsPlus interface and purchase a head to wear during the game. The head is automatically equipped on the player's head when purchased, and removed at the end of the game.

Players will need the permission node below to use this feature.
```yaml
tntrun.heads: true
```

The price for each head is set in _plugins\HeadsPlus\customheads.yml_. The default price is 10.0 and is set in the same file, so if you want all heads to be free just change the default price to 0.0.

You may need to explicitly set permission below if players can buy heads at 0 cost even with a price set.
```yaml
headsplus.bypass.cost: false
```

## Time limit
A time limit can be set per arena with command _**/trsetup settimelimit {arena} {seconds}**_  
The default is 300 seconds. If no time limit is required then set the number of seconds to zero.


## Countdown
Once the minimum number of players to start the game has been reached, the countdown will commence. The default countdown is 10 seconds and can be changed with the command _**/trsetup setcountdown {arena} {seconds}**_ 


## Sounds
Sounds can be configured in the plugin config file. See the [Configuration](/steve4744/TNTrun/wiki/Configuration) section for details.


## Join menu
The arena join menu allows TNTRun_reloaded arenas to be selected from an inventory menu. This is accessed using the _**/tr join**_ command without specifying an arena name. The command is avaiable to all players by default but can be disabled by disallowing permission _tntrun.joinmenu_.

The list of arenas can be limited to only show enabled arenas in the _config.yml_.

The clickable items (TNT by default) and the coloured tiles can be changed in the _config.yml_ file.  
The menu heading and other text can be changed in the _messages.yml_ file.

```yaml
menutitle: '&1TNTRun_reloaded Arenas'
menuarenaname: '&a{ARENA}'
menutext: '&5Players: &6{PS}/{MPS}'
menufee: '&5Join Fee: &6{FEE}'
menupvp: '&5PVP: &6Enabled'
```

## Auto join
To automatically join the arena with most waiting players, the command _**/tr autojoin**_ can be used.  
To filter arenas on whether they have pvp enabled or not, use command _**/tr autojoin [pvp | nopvp]**_


## Titles and Bossbars
Titles and bossbars can be enabled/disabled in the plugin config file - see the [Configuration](/steve4744/TNTrun/wiki/Configuration) section.  
The title messages can be configured in _titles.yml_ and reloaded with command _**/trsetup reloadtitles**_.  
The bossbar messages can be configured in _bars.yml_ and reloaded with command _**/trsetup reloadbars**_.


## Spectators
When a player loses a game he automatically becomes a spectator in that arena. The player can fly within the arena bounds but cannot interact with players or blocks within the arena and is invisible to other players.  
Spectators are given a tracking item (default compass) as a hotbar item which can be used to teleport to any of the remaining players in the arena.

To join an arena as a spectator players need permission _tntrun.spectate_ with command _**/tr spectate [arena]**_.

The signs configuration in _config.yml_ has a setting to allow players clicking on a sign of an in-game arena to join as spectators
```yaml
signs:
   allowspectate: true
```

The invitation message configuration in _config.yml_ also includes a setting to allow players to join an in-game arena as a spectator by clicking the message.


## Player stats
A total of the number of games played and the number of games won by each player is recorded by default in file _stats.yml_. MySQL can also be used in place of the file to record player stats - the settings are configured in _config.yml_.

Stats can be enabled/disabled per arena in arena config file.  
There is also a setting to only record stats if a minimum number of players start the game.


## Leaderboard