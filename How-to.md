# Introduction
It might sound weird, but ProAntiTab tries to be as user-friendly as possible.
<br>I know that the number of commands and possibilities might frighten or confuse some server owners, and this is quite understandable.
<br><br>"Who wouldn't be? It's a lot to learn, after all!"
<br>Well, it's actually pretty easy and self-explanatory once it's understood!
<br>Allow me to explain how my plugin can be used and how you can customize it to your personal liking! ^^

<br> <br>

**Notice**:
<br>

Throughout this wiki commands will be explained in the following format: ``/(b)pat ...``.
<br>
This simply refers to the main command which changes depending on whether ProAntiTab is on a proxy or on a standalone Spigot server.
<br>

**(!)** On a standalone Spigot server (e.g: Spigot/Paper/Folia etc...) it's: **/pat ...**
<br>
**(!)** On a proxy server (e.g: Bungeecord/Velocity) it's: **/bpat ...**

<br><br><br>

# Block or whitelist commands
<br>In the config.yml of ProAntiTab, there is an option called "turn-blacklist-to-whitelist" that is enabled by default.
<br>When this option is enabled, the general list of PAT acts as a whitelist. That means that every other command is blocked.
<br>If this option is disabled, every command is accessible and tab-able except for those commands in the general list.
<br>I call these two scenarios the **BLACKLIST** and **WHITELIST** mode.
<br>Here to sum it up:
```yaml
true: WHITELIST mode
false: BLACKLIST mode
```
Knowing this, we can go to the next step.

<br>In your ProAntiTab folder, you'll find a file called "storage.yml" where all your commands, groups, and other information are stored.
<br>Depending on whether you open it on your proxy or your backend server, the file might be bigger or smaller.
<br>But what both lists have in common is the general list, which looks like this:
```yaml
global:
  commands:
    - spawn
```
The commands listed here are affected by the BLACKLIST and WHITELIST modes.
<br>If the WHITELIST mode is active, only the commands listed here will be accessible to players.
<br>In contrast, the BLACKLIST mode blocks only the commands listed here.
<br><br>

To put a command to that list you have two options:
<br>
<br>**Option 1:**
<br>Use the in-game commands.
<br>Just type ``/(b)pat add (command)`` to add a command to the list or ``/(b)pat rem (command)`` to remove a command from the list.
<br>

You can also add commands with sub-arguments. Just type ``/(b)pat add/rm "... ..." <group>``.
<br>
For example: ``/pat add "help Minecraft"``.
<br>

And at last, you can clear the entire list using ``/(b)pat clear <group>``.
<br>

<br>**Option 2:** 
<br>Manually add more lines and write the commands in the file yourself.
<br>After making changes, simply execute the ``/(b)pat reload`` command, and everything should be set!
<br>

<br>If you lose track of which commands you've added, don't worry. PAT tab-completes only possible commands.
<br>And even if that doesn’t help, you can always check your current list with the ``/(b)pat ls`` command.
<br><br><br>

## Block or whitelist commands only on specific servers
Yes, you heard right! You can set an entirely separate list for a specific server, and using it is very simple!
<br><br>

In your storage.yml file on your proxy server, you’ll find a section that looks like this:
```yaml
global:
  commands:
    - hub
  servers:
    lobby-*:
      commands:
        - spawn
    faction-1:
      commands:
        - kit
```
... but what does that mean?
<br><br>

To explain it simply: Think of each server-section in this list as an entire general list specifically for that one server.

<br>It's similar to what I explained in the section "[Block or whitelist commands](https://github.com/RayzsYT/ProAntiTab/wiki/How-to...#block-or-whitelist-commands)" but with the difference that each list is separated by a server name.
<br><br>

That results in the following:
<br>If a player is on the faction-1 server:
<br>They will only be able to execute the ``/kit`` and ``/hub`` commands. (Depends on which mode is being used.)
<br><br>If a player is on the lobby-1 or lobby-2 servers:
<br>They will only be able to execute the ``/spawn`` and ``/hub`` commands. (Depends on which mode is being used.)
<br><br>

As you may have noticed, both servers include the ``/hub`` command, even though it's not listed under them.
<br>ProAntiTab merges the commands from the general list with the server-specific lists—but there are exceptions.

<br>Editing this list works almost the same way as editing the general command list.
<br>The command stays the same but with two additional words.
<br>So it changes from ``/bpat add (command)`` to ``/bpat serv add (server) (command)``.
<br><br>

If you have multiple servers with the same name prefix, like ``lobby-1`` and ``lobby-233``, you can use a ``*`` where the variation starts.
<br>For example: ``lobby-*``.
<br>Another example: If your server names are ``CB01``, ``CB02``, etc., you can use ``CB*`` or ``CB0*``.
<br>Simple, right? ^^
<br><br>

### Exclude general-listed commands from specific servers
You might have noticed the ``ignored-servers`` section in storage.yml, which looks like this:
```yaml
  ignored-servers:
    - auth-*
```
<br>Normally, commands for specific servers merge with the general list, except for servers listed in ``ignored-server``.
<br>Servers listed here will only have the commands explicitly listed for them in the server-specific commands list.

Here’s an example:

```yaml
global:
  commands:
    - hub
  ignored-servers:
    - auth-*
  servers:
    lobby-*:
      commands:
        - spawn
    auth-*:
      commands:
        - login
        - register
```

<br>If the player is on **lobby-1** or **lobby-2**:
<br>They will only be able to execute the **/spawn** and **/hub** commands. (Depends on which mode is being used.)
<br><br>If the player is on **auth-1** or **auth-2**:
<br>They will only be able to execute the **/login** and **/register** commands. (Depends on which mode is being used.)
<br><br><br>

# Use the Group-System
The PAT group system helps you creating entire lists of commands only certain players should be able to use.
<br>

With that, you can create completely seperate lists of commands for moderators or other ranks and give them to the player, so those players are able to use all of the commands from that PAT group.
<br>

A player can be in multiple groups, therefore allowing you to infinitely stack them as much as you like, as long the priorities of the groups the player have the exact same low priority number.

<br>

**IMPORTANT:**
<br>
> **Note that PAT groups are not affected by the ``turn-blacklist-to-whitelist`` option.**
> PAT groups are always running in **whitelist** mode and should be considered as such.
<br>

## Create a group

Creating a PAT group is pretty easy.
<br>
The easiest and simplest way would be to use the ingame command:
``/(b)pat creategroup testgroup``

Of course, you can also do it in the ``storage.yml`` directly.
```yaml
groups:
  testgroup:
    priority: 1
    commands:
     ...
```

<br>

As you can see, a PAT group consist of 2 elements.
- A priority
- A list of commands

What the priority means will be discussed later on this wiki.
For now, we will focus on the list of commands.
<br>
This list of commands here are all the commands people with permissions of that group will inherit afterwards.

## Assign a PAT group to a player / LuckPerms group

In order for a player to inherit the commands from a PAT group, you simply have to give the following permission: ``proantitab.group.<group>``

<br>

Example with the PAT group: ``examplegroup``
<br>

Required permission: ``proantitab.group.examplegroup``
<br>
<br>

Here are a few examples using [LuckPerms](https://luckperms.net/):

> **For a certain player**: 
> ``lp user <user> permission set proantitab.group.examplegroup``
> <br>
> **For an entire LuckPerms group**: 
> ``lp group <group> permission set proantitab.group.examplegroup``

<br>

**Note**
> You can assign as many PAT groups onto a player or LuckPerms group as you like.

## Add/Remove commands for PAT groups

With that being said, adding or removing a command from/to a group isn't that hard either.
<br>
As always, the easiest and simplest way would be to use the ingame command: ``/(b)pat add/remove <command> <group>``
Here an example:

If we were to execute ``/(b)pat add spawn testgroup``, then our storage.yml would change as follow:
```yaml
groups:
  testgroup:
    priority: 1
    commands:
    - spawn
```
<br>

We can also add commands with sub-arguments in-game by executing ``/(b)pat add/rm "... ..." <group>``.
<br>
For example if we were to execute ``/(b)pat add "help Minecraft" testgroup``, then our storage.yml would change as follow:
```yaml
groups:
  testgroup:
    priority: 1
    commands:
    - spawn
    - help Minecraft
```

<br>
<br>

## What exactly does the priority system do?

There priority system works as follow.
<br>

If a user is in multiple PAT groups with different priorities, then only the group(s) with the lowest priority number gets chosen to inherit its commands. All other groups will be ignored. 
<br>

The user can also inherit the commands from multiple PAT groups, if their priority numbers are all the exact low number. 
<br>
For example if all PAT group priorities the player is in are set to 1.

<br>

Here an example I once sent on my [Discord](https://discord.com/channels/823248727212818452/1164728711858376774/1321153767235911760) server.
<br>
<br>
Let's say a player is given the permission for two PAT groups. (``verified`` and ``unverified``)
<br>
The group ``verified`` has a priority of ``1`` and the ``unverified`` group has a priority of ``2``.
<br>
Because the player is in both groups, only the commands from the group with the ``lower`` priority will show up for the player.
<br>
The commands in the group with the higher priority number is being ignored and the player won't inherit any commands from that group.

Example:
```yaml
groups:
  unverified:
    priority: 2
    commands:
      - hub
  verified:
    priority: 1
    commands:
      - msg
```
The player has the permission ``proantitab.group.verified`` and ``proantitab.group.unverified``.
<br>
If both groups would have the exact same priority, then the player could use ``/hub`` and ``/msg``.
<br>

But in the shown example, both priorities are different. With that, the player can only see and execute ``/msg``.
<br>
All the other commands from the general list will be added to the player automatically of course.

# Add all commands from a plugin
**Only for STANDALONE servers. Not for proxies! (ref. to Bungeecord/Velocity)**
<br>
To allow all commands from a plugin, simply add the following line to your list of commands in question: ``plugin=essentials``
<br>
Here an example:

```yaml
# Allows all Essentials commands
# except /anvil, and /gamemode is 
# limited to only two sub-arguments
- "plugin=essentials"
- "!anvil"
- "gamemode creative"
- "gamemode survival"
```

<br> <br>

# Write all commands from a plugin into the storage.yml automatically

If you want to write all commands from a plugin into your storage.yml automatically, then you can use the ``extract`` command.
<br>

The syntax for this command is as follow: 
<br>

``/(b)pat extract (plugin) <mode>``
<br>
or if you want to write the commands inside a group:
<br>
``/(b)pat extract (plugin) (group) <mode>``
<br>

The `mode` consist of three types you can choose from. 
```yaml
only-colon: Only all plugin:command commands. (e.g: essentials:spawn)
no-colon: All non-colon commands. (e.g: spawn)
both: Includes both colon and non-colon commands.
```

The **mode** does not necessarily have to be written out. Writing no mode will choose ``no-colon`` by default.
<br>

Let's make an example where we want to extract all **non-colon** WorldEdit commands inside a PAT group called **builder**:
<br>
``/(b)pat extract WorldEdit builder`` or ``/(b)pat extract WorldEdit builder no-colon``
<br>

With that, our storage.yml will change as follow:
```yaml
# This is just an example.
global:
  commands:
    ...
groups:
  builder:
    priority: 1
    commands:
      - /wand
      - /pos1
      ... etc ...
```
  

<br>

Now let us extract all non-colon Essentials commands inside the ``global`` section of PAT:
<br>
``/(b)pat extract Essentials`` or ``/(b)pat extract Essentials no-colon``
<br>

With that, our storage.yml will change as follow:
```yaml
# This is just an example.
global:
  commands:
    - spawn
    - home
    - ehome
    ... etc ...
groups:
  ...
```

# Use the Sub-Argument System

The sub-argument system in PAT is actually quite easy to use.
<br>
Let's say you want to allow a command something like `/help Minecraft` and `/help Minecraft <anything-after>` only, then it would look like this:
```yaml
global:
  commands:
    - help Minecraft
```

Now let's make it a bit more complicated. PAT has so called "variables" which allow certain things.
<br> 
Here's a list of them:
```yaml
# %hidden_online_players% = Online players (Removed from tab-completion)
# %online_players%        = Online players
# %hidden_players%        = Registered players (Removed from tab-completion)
# %players%               = Registered players
# %numbers%               = Numbers, such as 1000 or 1.000
# _-                      = Block everything after
# -_                      = Block base-command
```
<br>
Here are a few examples:
<br>

Allow **/tpa <player>** with online players only:
```yaml
- tpa %online_players%
```
<br>

Allow **/help Minecraft** but block **/help**:
```yaml
- help -_
- help Minecraft
```
<br>

Allow **/pay <numbers>** only with actual numbers:
```yaml
- pay %numbers%
```
<br>

Allow **/system gui** but blocks **/system gui (anything-after)**
```yaml
- system gui _-
```

<br>

**Note**
> It's not required to use those `variables`. It's only for those who would like to control their sub-arguments in a bit more directed way.

# Make a command executable only:

If you wish to make a command only executable, then just add the `[CMD]` prefix to your command.
<br>

Example with **/cmi tpa**:
```yaml
- "[CMD]cmi tpa"
```

# Make a command tab-completable only:

If you wish to make a command only tab-completable, then just add the `[TAB]` prefix to your command.
<br>

Example with **/cmi tpa**:
```yaml
- "[TAB]cmi tpa"
```

# Create a custom response

You might have already noticed, but you can create custom responses with PAT for each and every command combination, as long as they are blocked by PAT.
<br>

Those custom responses can be done within the `plugins/ProAntiTab/custom-responses.yml` file.
<br>
In there are examples including all their actions listed. Considering it's more of a copy-paste task and easy to read, I'll focus more on how to apply the examples.
<br>

Let's take one of those pre-made examples and turn it into an actual custom-response:
```yaml
#example-with-kits:
#  triggers:
#    - "kit *"
#  message:
#    - "&cThis kit does not exist!"
#  actions:
#    - "actionbar::&cSorry %player%, but this kit does not exist!"
```

To activate this example, just remove the `#`'s:
```yaml
example-with-kits:
  triggers:
    - "kit *"
  message:
    - "&cThis kit does not exist!"
  actions:
    - "actionbar::&cSorry %player%, but this kit does not exist!"
```

Now you can change it to your personal liking. Other trigger commands, messages, actions, etc...
<br>

Also, the name at the very top **example-with-kits** can actually be anything. You could even literally call it **apple-pie**.
<br>
But it's important to keep each name for the custom-responses unique. So please don't do something like:
```yaml
kits-response:
  triggers:
    - "kit *"
  message:
    - "&cThis kit does not exist!"
  actions:
    - "actionbar::&cSorry %player%, but this kit does not exist!"

kits-response:
  triggers:
    ...
  message:
    - ...
  actions:
    - ...
```

**All custom-response must have unique names!**
```yaml
kits-response:
  triggers:
    - ...
  message:
    - ...
  actions:
    - ...

help-response:
  triggers:
    - ...
  message:
    - ...
  actions:
    - ...

plugin-response:
  triggers:
    - ...
  message:
    - ...
  actions:
    - ...
```