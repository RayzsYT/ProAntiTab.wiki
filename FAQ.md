# Can I install PAT just on my proxy server?
Actually, yes you can. It is possible but only under specific conditions and it's not without sacrifices.
<br>
If you want to install ProAntiTab on your proxy server alone and not on all backend servers, you need to know this:
- You MUST have a Waterfall (+Forks) or Velocity proxy server.
- The "Custom-Unknown-Command" feature won't work if it's enabled on the proxy.
- Commands of a player might not automatically update after receiving a bypass permission. Nevertheless, a simple rejoin should solve this.
<br><br>
**But remember this:** It wasn't intended to work that way! Therefore I can not and won't gurantee that it's gonna work!

<br><br>

# Why do my commands not appear on some servers?
## Case 1: Uppercased server names

If ProAntiTab doesn't display ANY commands at all on a specific server, it's most likely because your server names are with uppercased letters.
<br>
It is a bug in the system I'm still trying to fix but it won't dissappear that easy. So it seems at least.
<br>
It should work with uppercased server names in general, but it does not if the server names in the storage.yml are uppercased!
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

## Case 2: Velocity with missing server-specfic lists
If you are using ProAntiTab on a Velocity network, there might be that you don't have any tab-completion at all on one specific server only.
<br>
This is due to a bug within PAT's code I'm unable to fix. (Yea sorry ;c)
<br>
So, how to fix it? It's pretty easy actually.
<br><br>

Let's say we have a network with the servers ``hub``, ``survival``, ``creative``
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
<br>
Now let's assume that we are currently on the server ``hub``.
<br>
With that, we are able to execute the following commands: ``/hub & /shop``
<br>
Now let us join the ``survival`` server. Logically we would then be able to use the following commands: ``/tpa, /rtp & /spawn``
<br>
<br>
Now, let us go to the ``creative`` server. Creative does not have a server-specific list as the others have and therefor only allow the ``/hub`` command.
<br>
Well, this is partially correct and related to the bug. We are indeed able to execute ``/hub``, but are unable to tab-complete it.
<br>
This is because ``creative`` does not have a specific server list. But how do we fix this then?
<br>
<br>
Don't worry. As stupid this bug is, it's way easier to fix it in the storage.yml. ^^
<br>
<br>
Just add an empty list of commands for this one server to avoid this issue. It just requires a list of commands to be avoided at all.
<br>
You could use the list to add actual commands, or you just leave it empty.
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
