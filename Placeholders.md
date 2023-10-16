### List of TNTRun_reloaded placeholders

This is the list of placeholders in the latest release of TNTRun_reloaded. Not all placeholders are available in older versions of the plugin.
| Placeholder                           | Description                                      |
|---------------------------------------|--------------------------------------------------|
|%tntrun\_played% | number of TNTRun games played |
|%tntrun\_wins% | number of TNTRun games won |
|%tntrun\_losses% | number of TNTRun games lost |
|%tntrun\_current\_arena% | name of arena the player is currently in |
|%tntrun\_arena\_count% | number of TNTRun arenas |
|%tntrun\_pvp\_arena\_count% | number of PVP TNTRun arenas |
|%tntrun\_nopvp\_arena\_count% | number of non-PVP TNTRun arenas |
|%tntrun\_player\_count% | number of players currently playing TNTRun |
|%tntrun\_pvp\_player\_count% | number of players currently playing PVP TNTRun |
|%tntrun\_nopvp\_player\_count% | number of players currently playing non-PVP TNTRun |
|%tntrun\_player\_count\_&lt;arena&gt;% | number of players currently playing arena |
|%tntrun\_spectator\_count\_&lt;arena&gt;% | number of spectators in arena |
|%tntrun\_spectator\_count% | number of TNTRun spectators |
|%tntrun\_joinfee\_&lt;arena&gt;% | fee required to join arena |
|%tntrun\_currency\_&lt;arena&gt;% | currency item required to join arena |
|%tntrun\_doublejumps% | number of doublejumps the player has |
|%tntrun_allplayers\_&lt;arena&gt;% | list of all players in the arena |
|%tntrun_players\_&lt;arena&gt;% | list of active players in the arena |
|%tntrun_spectators\_&lt;arena&gt;% | list of spectators in the arena |
|%tntrun_leaderboard_wins_player\_&lt;position&gt;% | player at position in "wins" leaderboard |
|%tntrun_leaderboard_wins_score\_&lt;position&gt;% | number of wins at position in "wins" leaderboard |
|%tntrun_leaderboard_wins_rank\_&lt;position&gt;% | rank of player at position in "wins" leaderboard |
|%tntrun_leaderboard_losses_player\_&lt;position&gt;% | player at position in "losses" leaderboard |
|%tntrun_leaderboard_losses_score\_&lt;position&gt;% | number of wins at position in "losses" leaderboard |
|%tntrun_leaderboard_losses_rank\_&lt;position&gt;% | rank of player at position in "losses" leaderboard |
|%tntrun_leaderboard_played_player\_&lt;position&gt;% | player at position in "played" leaderboard |
|%tntrun_leaderboard_played_score\_&lt;position&gt;% | number of wins at position in "played" leaderboard |
|%tntrun_leaderboard_played_rank\_&lt;position&gt;% | rank of player at position in "played" leaderboard |
|%tntrun\_status\_&lt;arena&gt;% | current status of the arena |
|%tntrun\_pvp\_status\_&lt;arena&gt;% | PVP status of the arena (enabled or disabled) |
|%tntrun\_damage\_status\_&lt;arena&gt;% | damage status of the arena (yes, no or zero) |
|%tntrun\_version% | version number of the TNTRun_reloaded plugin |


***

### Creating holograms using the placeholders
The examples below show how this can be done using plugin HolographicDisplays. Other hologram plugins should also work but are untried.

### HolographicDisplays (**v3.0.0+**)

For example, you can create a hologram from a placeholder for the player with the most wins by using placeholder _%tntrun_leaderboard_wins_player_1%_.
```
/hd create TNTRun_Leader {papi: tntrun_leaderboard_wins_player_1}
```

***

### To create a Holographic Leaderboard for TNTRun_reloaded

First create a hologram for the TNTRun leaderboard:
```
/hd create TNTRun_Wins TNTRun Leaderboard
```
Add a line for each position you want on the leaderboard:
```
/hd addline TNTRun_Wins &6{papi: tntrun_leaderboard_wins_player_1} &f: &c{papi: tntrun_leaderboard_wins_score_1}
/hd addline TNTRun_Wins &6{papi: tntrun_leaderboard_wins_player_2} &f: &c{papi: tntrun_leaderboard_wins_score_2}
/hd addline TNTRun_Wins &6{papi: tntrun_leaderboard_wins_player_3} &f: &c{papi: tntrun_leaderboard_wins_score_3}
```
The leaderboard will refresh automatically every tick. This is a known issue with v3.0.0 and should be configurable in a later release of HolographicDisplays.

***

### Example HolographicDisplay config

This is an example of what HolographicDisplay's _database.yml_ may look like with a TNTRun_reloaded leaderboard of player wins.
```yaml
TNTRun_Wins:
  location: world, -392.766, 69.283, 162.659
  lines:
  - '&6&lTNTRun_reloaded Wins'
  - '&6{papi: tntrun_leaderboard_wins_player_1} &f: &c{papi: tntrun_leaderboard_wins_score_1}'
  - '&6{papi: tntrun_leaderboard_wins_player_2} &f: &c{papi: tntrun_leaderboard_wins_score_2}'
  - '&6{papi: tntrun_leaderboard_wins_player_3} &f: &c{papi: tntrun_leaderboard_wins_score_3}'
```

***

### HolographicDisplays (**v2.4.x**)
With this older version placeholders are not natively supported by HolographicDisplays, so you will also need plugins **HolographicExtension** and **ProtocolLib**.

For example, you can create a hologram from a placeholder for the player with the most wins by using placeholder _%tntrun_leaderboard_wins_player_1%_.
```
/hd create TNTRun_Leader {slowest}%tntrun_leaderboard_wins_player_1%
```

***

### To create a Holographic Leaderboard for TNTRun_reloaded

First create a hologram for the TNTRun leaderboard:
```
/hd create TNTRun_Wins TNTRun Leaderboard
```
Add a line for each position you want on the leaderboard:
```
/hd addline TNTRun_Wins {slowest}&6%tntrun_leaderboard_wins_player_1% &f: &c%tntrun_leaderboard_wins_score_1%
/hd addline TNTRun_Wins {slowest}&6%tntrun_leaderboard_wins_player_2% &f: &c%tntrun_leaderboard_wins_score_2%
/hd addline TNTRun_Wins {slowest}&6%tntrun_leaderboard_wins_player_3% &f: &c%tntrun_leaderboard_wins_score_3%
```
The leaderboard will refresh automatically at the rate defined by the Holographic Extension plugin.

***

### Example HolographicDisplay config

This is an example of what HolographicDisplay's _database.yml_ may look like with a TNTRun_reloaded leaderboard of player wins.
```yaml
TNTRun_Wins:
  location: world, -392.766, 69.283, 162.659
  lines:
  - '&6&lTNTRun_reloaded Wins'
  - '{slowest} &6%tntrun_leaderboard_wins_player_1% &f: &c%tntrun_leaderboard_wins_score_1%'
  - '{slowest} &6%tntrun_leaderboard_wins_player_2% &f: &c%tntrun_leaderboard_wins_score_2%'
  - '{slowest} &6%tntrun_leaderboard_wins_player_3% &f: &c%tntrun_leaderboard_wins_score_3%'
```
