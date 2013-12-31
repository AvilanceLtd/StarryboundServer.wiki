You will need to run the server at least once so all of the directories, configuration files and settings have been created. You will receive a message in your console with an authentication code you'll need to use in order to get superadmin access, the message will be "Important notice: To become SuperAdmin, you need to join the game and type /auth" followed by a 6-8 digit number. If you can't read the message in time, check your log.txt file in the starrybound directory.

For all further modifications to the groups or player assignments, you can do so via in-game commands listed further in this document. All groups and player files are in JSON format, groups are read on start-up only, player files are read on join and get written to disk on leave.

## Permission Nodes
All groups have a specified set of permission nodes, they can be defined as a single node (parent.child), a single root (parent.\*) or a global root (\*).

When a single node is used the group will have access to only the commands that use the permission node, any other commands under that parent node will not be useable.

When a single root is used the group will have access to all commands that use that parent root node. For example, if admin.\* is used then the group would have access to admin.build, admin.kick, admin.ban etc.

When a global root is used the group will have access to **_ALL commands_** on the server. There is no exception to this node except where the flag is marked as **false**, this can only be done via the groups.json file manually.

## Commands
### /group list
**Description**: Lists all groups on the server<br>
**Arguments**: _None_<br>

### /group add
**Description**: Creates a new group on the server<br>
**Arguments**: Group name (string)<br>

### /group del
**Description**: Deletes an existing group on the server<br>
**Arguments**: Group name (string)<br>

### /group adduser
**Description**: Adds a player to the specified group<br>
**Arguments**: Player username (string), Group name (string)<br>

### /group deluser
**Description**: Demotes the specified player to the default group<br>
**Arguments**: Player username (string)<br>

### /group info
**Description**: Shows basic information about a group (Prefix, name color)<br>
**Arguments**: Group name (string)<br>

### /group mod
**Description**: Modification of a group parameter<br>
**Arguments**: Group name (string), Parameter (string, prefix/color), Value (string)<br>

### /group permissions * list
**Description**: Lists all permissions for a specific group<br>
**Arguments**: Group name (string)<br>

### /group permissions
**Description**: Adds or removes a permission for a specific group<br>
**Arguments**: Group name (string), Action (string, add/del), Permission (string)<br>