If you wish to develop TNTRun_reloaded further or import it into your own plugin then TNTRun has a Maven repository currently hosted by jfrog.

**Note: The repo on jfrog no longer exists!**

## Maven Dependency Info
Repository Info:
```
<repository>
    <id>steve4744-repo</id>
    <url>https://steve4744.jfrog.io/artifactory/steve4744-repo</url>
</repository>
```
Dependency Info:
```
<dependency>
    <groupId>io.github.steve4744</groupId>
    <artifactId>TNTRun_reloaded</artifactId>
    <version>9.18-SNAPSHOT</version>
    <scope>provided</scope>
</dependency>
```
## TNTRun_reloaded API
This is a work in progress. The TNTRun_reloaded party commands are available in the API.

### Party API

[Import the party API class](https://github.com/steve4744/TNTRun/wiki/Developer-Info/#party-api)
```
import tntrun.api.PartyAPI;
```

[Create a party](https://github.com/steve4744/TNTRun/wiki/Developer-Info/#party-api)  
The player creating the party is the party leader:
```
PartyAPI.createParty(player);
```

[Invite someone to join your party](https://github.com/steve4744/TNTRun/wiki/Developer-Info/#party-api)
```
PartyAPI.inviteToParty(player, name_of_player_to_invite);
```

[Join a party](https://github.com/steve4744/TNTRun/wiki/Developer-Info/#party-api)  
A party can only be joined if an invitation has been sent by the party leader:
```
PartyAPI.joinParty(player, name_of_party_leader);
```

[Leave a party](https://github.com/steve4744/TNTRun/wiki/Developer-Info/#party-api)  
If the party leader leaves then the party is deleted:
```
PartyAPI.leaveParty(player);
```




