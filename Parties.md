Players can create parties and invite other players to join their party. The player creating the party is the party leader. The invited players will receive an invitation in chat to either "Accept" or "Decline" the party invitation. If they click on "Accept" they will join the party and the party leader will receive notification that the player has accepted and has joined the party.

Players that have accepted the party invitation (party members) will then automatically join the same arena as the party leader.

## Configuration
Parties can be enabled/disabled in the config:

```
parties:
  enabled: true
```

## Commands
The `/tr party {options}` command controls all aspects of TNTRun_reloaded parties.

The available options to `/tr party` are listed below.
```
/tr party create - create a party
/tr party invite {player} - invite a player to join the party
/tr party leave - leave the party
/tr party kick {player} - kick the player from the party
/tr party unkick {player} - allow a kicked player to rejoin a party
/tr party info - list information about your current party
```

## Notes
Only the party leader can `invite`, `kick` and `unkick` players.

Party members will join the same arena as the party leader provided they satisfy the standard conditions to join the arena (max players not exceeded, have access to the arena world, are not already in a different TNTRun arena, etc.)

If the party leader leaves the party, then the party is disbanded and deleted.

Parties are transient and will no longer exist following a server restart.

The party commands do not apply to bungee mode, (as the hub server would not normally have TNTRun_reloaded installed), and the same functionality can already be achieved by using 3rd party plugins.


