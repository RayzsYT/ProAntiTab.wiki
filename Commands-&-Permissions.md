Here's an entire table of all available PAT commands, their syntax, and permissions.

<br>

**<...>** = Optional | **(...)** = Required

 Command            | Aliases  | Permission             | Syntax/Usage                                    | Description
--------------------|----------|------------------------|-------------------------------------------------|---------------
(bungee)proantitab  | (b)pat   | proantitab.use         | /                                               | Main command
... reload          | rl       | proantitab.reload      | ... reload                                      | Reloads the config- and storage.yml.
... perms           | /        | proantitab.perms       | ... perms <user>                                | Updates PAT related permissions for all or one player.
... stats           | /        | proantitab.stats       | ... stats                                       | Receive network related information about PAT.
... info            | /        | proantitab.info        | ... info                                        | Receive general information about PAT.
... notify          | /        | proantitab.notify      | ... notify                                      | Toggles the notification.
... postdebug       | /        | proantitab.postdebug   | ... postdebug                                   | Posts PAT related information on a haste page for me to work with.
... update          | /        | proantitab.update      | ... update <user>                               | Update commands for all or one player.
... extract         | /        | proantitab.extract     | ... extract (plugin) \<mode\> / \<group\> \<mode\>    | Extract all commands from a plugin and writes them directly into the storage.yml.
... convert         | /        | proantitab.convert     | ... convert (plugin)                            | Converts the config file from another "plugin hider" into PAT's format.
... creategroup     | cg       | proantitab.creategroup | ... creategroup (group)                         | Creates a PAT group.
... deletegroup     | dg       | proantitab.deletegroup | ... deletegroup (group)                         | Deletes an existing PAT group.
... add             | /        | proantitab.add         | ... add (command) \<group\>                       | Adds a command to the storage.yml.
... remove          | rem / rm | proantitab.remove      | ... rem (command) \<group\>                       | Removes a command from the storage.yml.
... clear           | clr      | proantitab.clear       | ... clear \<group\>                               | Clears the list of commands.
... list            | ls       | proantitab.list        | ... list \<group\>                                | Lists all commands.
... serv add        | /        | proantitab.add         | ... serv add (server) (command) \<group\>         | Adds a command for a server.
... serv remove     | rem / rm | proantitab.remove      | ... serv rem (server) (command) \<group\>         | Removes a command from a server.
... serv clear      | clr      | proantitab.clear       | ... serv clr (server) \<group\>                   | Clears all commands from a server.
... serv list       | ls       | proantitab.list        | ... serv ls (server) \<group\>                    | Lists all commands from a server.

