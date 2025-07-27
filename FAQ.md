# Can I install PAT just on my proxy server?  
Actually, yes, you can. It is possible but only under specific conditions, and it's not without sacrifices.  
<br>If you want to install ProAntiTab on your proxy server alone and not on all backend servers, you need to know this:  
- You MUST have a Waterfall (+Forks) or Velocity proxy server.  
- The "Custom-Unknown-Command" feature won't work if it's enabled on the proxy.  
- Commands of a player might not automatically update after receiving a bypass permission. Nevertheless, a simple rejoin should solve this.  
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
Let's say you registered the ``/ban`` command for a PAT group or listed it in the general list. The player still would require the actual ban permission from the ban plugin to use the command though.

<br>

Just think of the way you would give a player the permissions to use a command the normal way, if PAT would not be installed.
This is just the way PAT works and was intended to be used.

<br>

You see. PAT only filters all available tab completions a player already has.
It's able to filter them out to the way the administrator want them to be.

<br>

But PAT **cannot** create new tab completions and commands out of nowhere.
It can only remove the already available once.

<br><br>
# Why do my commands not appear on some servers?  
## Case 1: Uppercased server names  

If ProAntiTab doesn't display ANY commands at all on a specific server, it's most likely because your server names contain uppercase letters.  
<br>It is a bug in the system that I'm still trying to fix, but it won't disappear that easily— so it seems, at least.  
<br>This goes for both the server names in the ``storage.yml`` and your proxy ``config.yml``.
<br><br>

**In short:** If your storage.yml looks like this:  
```yaml
global:
  ...
  ignored-servers:
    - Auth-*
  servers:
    Lobby-*:
      commands:
        ...
    Factions:
      commands:
        ...
```
... then please lowercase all your server names so that your storage.yml looks like this afterwards:
```yaml
global:
  ...
  ignored-servers:
    - auth-*
  servers:
    lobby-*:
      commands:
        ...
    factions:
      commands:
        ...
```

## Case 2: Velocity with missing server-specific lists  
If you are using ProAntiTab on a Velocity network, you might not have any tab-completion at all on one specific server.  
This is due to a bug within PAT's code that I'm unable to fix. (Yeah, sorry ;c)  
So, how do you fix it? It's pretty easy, actually.  
<br><br>  

Let's say we have a network with the servers ``hub``, ``survival``, and ``creative``  
and the following PAT storage.yml:  
```yaml
global:
  commands:
    - hub
  ignored-servers:
    - auth-*
  servers:
    hub:
      commands:
        - shop
    survival:
      commands:
        - tpa
        - rtp
        - spawn
```
Now let's assume that we are currently on the server ``hub``.  
With that, we are able to execute the following commands: ``/hub & /shop``  
<br>
Now let us join the ``survival`` server. Logically, we would then be able to use the following commands: ``/hub, /tpa, /rtp & /spawn``  
<br>
Now, let us go to the ``creative`` server. ``Creative`` does not have a server-specific list as the others have and therefore only allows the ``/hub`` command.

<br>

Well, this is partially correct and related to the bug. We are indeed able to execute ``/hub``, but we are unable to tab-complete it.  
This is because ``creative`` does not have a specific server list. But how do we fix this?  
<br>
Don't worry. As stupid as this bug is, it's way easier to fix it in the storage.yml. ^^  
Just add an empty list of commands for this one server to avoid this issue. It just requires a list of commands— even if it's empty.  
<br>You could use the list to add actual commands, or you can just leave it empty.  
Here's an example of such an empty command list:   

```yaml
global:
  commands:
    - hub
  ignored-servers:
    - auth-*
  servers:
    hub:
      commands:
        - shop
    survival:
      commands:
        - tpa
        - rtp
        - spawn
    creative:
      commands: []
```
Or we can also add some commands to that list:
```yaml
global:
  commands:
    - hub
  ignored-servers:
    - auth-*
  servers:
    hub:
      commands:
        - shop
    survival:
      commands:
        - tpa
        - rtp
        - spawn
    creative:
      commands:
        - plot
```
With that, the player is now able to tab complete and execute the following commands: ``/hub & /plot``! ^^

# Why can people see /pl and /ver even though it's blocked?
**Warning: This has changed since the v1.9.1 update**

Well, it's pretty simple. You most likely have left the features ``custom-plugins`` and ``custom-version`` enabled.
<br>
You see, enabling those features automatically makes the commands auto tab completable.
<br>
It's intentionally to act this way.
<br> <br>
Disabling those features will solve the issue and the commands shouldn't be tab-able anymore then. ^^