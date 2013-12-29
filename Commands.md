**Commands marked with [DEVEL] are not in the current release**

***


### /admin
**Description**: Sends a message to all online admins<br>
**Permissions**: chat.admin (Write only), admin.chat (Read & Write)<br>
**Arguments**: Message (string)<br>

### /ban
**Description**: Bans the target user from the server for the specified time (in minutes) and reason.<br>
**Permissions**: admin.ban<br>
**Arguments**: Username (string), Length (number, minutes), Reason (string)<br>

### /unban
**Description**: Unbans the specified player using a search string, checks Username, UUID and IP Address<br>
**Permissions**: admin.unban<br>
**Arguments**: Username/UUID/IP Address (string)<br>

### /banreload
**Description**: Reloads the all of the ban data from file<br>
**Permissions**: admin.reload<br>
**Arguments**: _None_<br>

### /broadcast
**Description**: Sends a server-wide message to all clients.<br>
**Permissions**: admin.broadcast<br>
**Arguments**: Message (string)<br>

### /build
**Description**: Allows you to grant/revoke a player's building rights, this command is toggled.<br>
**Permissions**: admin.build<br>
**Arguments**: Player username (string)<br>

### /find
**Description**: Find your world co-ordinates or those of a specified player.<br>
**Permissions**: _None_<br>
**Arguments**: Player username (string) [Optional]<br>

### /fuel
**Description**: Provides enough fuel to travel to another planet from spawn.<br>
**Permissions**: _None_<br>
**Arguments**: _None_<br>

### /group
**Description**: Allows you to manage permission groups.<br>
**Permissions**: admin.managegroups<br>
**Arguments**: See [Group & Player Management](https://github.com/AvilanceLtd/StarryboundServer/wiki/Group-&-Player-Management)<br>

### /help, /?, /commands, /commandlist
**Description**: Provides help for using commands<br>
**Permissions**: _None_<br>
**Arguments**: Command (string) [Optional]<br>

### /home
**Description**: Allows you to teleport to your home planet.<br>
**Permissions**: client.home<br>
**Arguments**: _None_<br>

### /item, /give
**Description**: Allows you to give items to yourself.<br>
**Permissions**: admin.give<br>
**Arguments**: Item (string), Amount (number)<br>

### /kick
**Description**: Kicks the user from the server.<br>
**Permissions**: admin.kick<br>
**Arguments**: Player username (string)<br>

### /players, /list, /who
**Description**: Lists all of the players connected to the server.<br>
**Permissions**: _None_<br>
**Arguments**: _None_<br>

### /me
**Description**: Sends an emote message.<br>
**Permissions**: _None_<br>
**Arguments**: Message (string)<br>

### /mute
**Description**: Allows you to mute/unmute a player, this command is toggled.<br>
**Permissions**: admin.mute<br>
**Arguments**: Player username (string)<br>

### /planet
**Description**: Teleports you to the planet your ship is orbiting.<br>
**Permissions**: client.planet<br>
**Arguments**: _None_<br>

### /rules
**Description**: Shows the list of all rules on the server.<br>
**Permissions**: _None_<br>
**Arguments**: _None_<br>

### /ship
**Description**: Teleports you to your or another player's ship.<br>
**Permissions**: client.ship (Own ship), admin.ship (All ships)<br>
**Arguments**: Player username (string) [Optional]<br>

### /shipaccess [DEVEL]
**Description**: Allows you to control who can access your ship.<br>
**Permissions**: client.shipaccess<br>
**Arguments**:<br> Mutli-usage command:<br>
**/shipaccess status** - shows the current access-control status of your ship, with details on the blacklist, whitelist and access type.<br>
**/shipaccess private/public** - sets your ship access type. Public means anyone (except for blacklisted players and admins) can access it, while private means only people in your ship's whitelist (and admins) can access it.<br>
**/shipaccess allow/disallow** - adds or removes a player from the ship's whitelist.<br>
**/shipaccess block/unblock** - adds or removes a player from the ship's blacklist.<br>

### /shutdown
**Description**: Gracefully closes all connections.<br>
**Permissions**: admin.shutdown<br>
**Arguments**: _None_<br>

### /restart
**Description**: Initiate a restart of the server, 30 second delay. (Toggle, use again to cancel)<br>
**Permissions**: admin.restart<br>
**Arguments**: _None_<br>

### /spawn
**Description**: Warps your ship to the spawn planet.<br>
**Permissions**: world.spawn<br>
**Arguments**: _None_<br>

### /starteritems [DEVEL]
**Description**: Gives you a few starting items as specified by the server.<br>
**Permissions**: _None_<br>
**Arguments**: _None_<br>

### /uptime
**Description**: Shows how long has past since the server was last restarted.<br>
**Permissions**: _None_<br>
**Arguments**: _None_<br>

### /version
**Description**: Shows the version information for the server.<br>
**Permissions**: _None_<br>
**Arguments**: _None_<br>

### /warpship
**Description**: Warps your ship to the location of another player.<br>
**Permissions**: world.warpship
**Arguments**: Player username (string)<br>

### /whosthere
**Description**: Shows a list of all players active in your current world.<br>
**Permissions**: world.listplayers<br>
**Arguments**: _None_