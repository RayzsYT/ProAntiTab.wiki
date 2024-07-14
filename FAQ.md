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

# Why my commands don't appear on specific servers
If ProAntiTab doesn't display ANY commands at all on a specific server, it's most likely because your server names are with uppercased letters.
<br>
It is a bug in the system I'm still trying to fix but it won't dissappear that easy. So it seems at least.
<br>
In short: It should actually even work with uppercased server names, but it does not if the server names in the storage.yml are uppercased!
<br>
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
Then please lowercase all your server names so that your storage.yml looks like this instead:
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

