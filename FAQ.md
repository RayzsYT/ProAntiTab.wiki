# Can I install PAT just on my proxy server?  
Actually, yes, you can. It is possible but only under specific conditions, and it's not without sacrifices.  
<br>If you want to install ProAntiTab on your proxy server alone and not on all backend servers, you need to know this:  
- If your proxy happens to be Bungeecord, then the sub-argument system won't filter the tab-completions. For it to work, it is required to have the backend servers connected to the proxy server using the PAT token again.
- The "Custom-Unknown-Command" feature won't work if it's enabled on the proxy.  
- Commands of a player will not automatically update (even after giving a permission). It is required for the player to rejoin/switch the servers, in order to update its commands. (Referring to the tab-completions only)
<br>

**But remember this:** It wasn't intended to work that way! Therefore, I cannot and won't guarantee that it's going to work!  

<br><br>  

# Why do I not have the permission to execute a command?
Some people might assume that by registering a command in PAT automatically makes the command work completely, but then get a "No permissions" message instead.
<br>
Well, if this is a message you haven't set in ProAntiTab, then it is most certainly not from ProAntiTab and actually sent by the plugin which created this command.
<br><br>
**Here an example:**
Let's say you have registered the following command from Essentials:

```yaml
global:
  commands:
    - gm
```

Then according to PAT, you are allowed to execute and tab-complete ``/gm``. 
<br>
But if you don't have the actual permission for this command, then you would most likely get message saying something like "No permission".
<br>
You might not even be able to tab-complete the command.
<br><br>
This basically just means that you are missing the actual permission for this command.
<br>
In this case, it would be the ``essentials.gm`` permission, which the user requires additionally.
<br><br>
**Or to put it more simply:**
<br>
Just because a command is registered in PAT, doesn't automatically mean that it can be accessed comepletely. You still require the actual permission for the command.
<br><br>
**Here's another example:**
<br>
Let's say you registered the ``/ban`` command for a PAT group or listed it in the general list. The player still would require the actual ban permission from the ban plugin to use the command.

<br>

Just think of the way you would give a player the permissions to use a command the normal way, if PAT would not be installed.
This is also the way PAT was intended to be used.

<br>

You see. PAT only filters all available tab completions a player already has.
It's able to filter them out to the way the administrator want them to be.
<br>
But PAT **cannot** create new tab completions and commands out of nowhere.
<br>
It can only remove the already available once.

<br><br>  

# Can PAT automatically read and allow commands using LuckPerms permissions?

I am going to assume that you want to allow something like ``/gm`` in PAT automatically, by only giving your player the ``essentials.gamemode``.
<br>
Well, this is simply not possible for me to do. There is not way for me to get certain information out of every command and its connected permission.
<br>
Why? Because each and every plugin has different ways of checking for command permissions. Therefore, impossible to check.
<br>
<br>
Also, permissions don't really have a **command** which they are connected to. Only the other way around, and only able to check, if the command has been made properly using the plugin.yml, which most plugins haven't done.
<br>
<br>
So to put it shortly: Nope, it's unfortunately impossible to make.

<br><br>

# Why do my PAT group commands not work?

Well, in general you have to make sure that the user actually has the permission for this group. Here I'm referring to the `proantitab.group.<group>` permission.
<br><br>
But let's say you've already done that. Let's say your storage.yml looks like this:
```yaml
etc . . .
groups:
  admin:
    priority: 1
    commands:
      - tell
      - msg
    moderator: 2
    commands:
      - ban
      - kick
``` 
and you have both the ``proantitab.group.admin`` and ``proantitab.group.moderator`` permission.
<br>
Then according to the way the [priority system](https://github.com/RayzsYT/ProAntiTab/wiki/How-to#what-exactly-does-the-priority-system-do) acts, you can **only** use ``/tell`` and ``msg``, but would be unable to use ``ban`` and ``kick``.

<br>
For an easy and simple solution, just set all group priorities to *1*.
<br>
Once you understood how the group priority system was actually meant to work, you can use it again.

```yaml
etc . . .
groups:
  admin:
    priority: 1
    commands:
      - tell
      - msg
    moderator: 1
    commands:
      - ban
      - kick
```

<br>
But until then, perhaps avoiding it first would be the best approach. It's not mandatory to use after all. ^^