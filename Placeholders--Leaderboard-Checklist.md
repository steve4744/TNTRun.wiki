If the leaderboard placeholders don't appear to work, the following is a list of checks that should be performed to ensure you have everything set up correctly.

1) Ensure you have TNTRun_reloaded version 9.0 or above, as the current leaderboard placeholders did not exist in earlier versions. Check the console log for the version, or run `/tr info`.

2) Stats must not be disabled. Running `/tr stats` will tell you if its disabled or not. If it is disabled, check the console log for the reason.

3) The TNTRun_reloaded placeholders have been tested with the plugins listed below. Other "hologram" plugins are available but are untested and may have their own additional dependencies.<br> 

      `PlaceholderAPI v2.11.1`<br>
      `HolographicDisplays v3.0.0`<br>
      `TNTRun_reloaded v9.18`<br><br>

4) If `Expansion-TNTRun.jar` is present in folder `plugins/PlaceholderAPI/expansions`, stop the server, delete the expansion, and restart the server. It is no longer required and can cause issues with some placeholders.

5) Check there are no startup errors in the console log relating to the above plugins.

6) Confirm a simple placeholder works by running `/papi parse me %tntrun_version%` - this should return the version, for example `9.18`.

7) Repeat with a leaderboard placeholder `/papi parse me %tntrun_leaderboard_wins_player_1%` - this should return a player name.

8) If you are using HolographicDisplays v2.x, this version does not support placeholders, and so you will also need plugins HolographicExtensions and ProtocolLib to be installed.
<br><br>

If you have checked all of the above and still have issues, then you are welcome to ask for help on Discord by clicking the link below.