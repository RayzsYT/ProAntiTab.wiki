# Only Spigot

**Step 1**
<br>
Install ProAntiTab on your Spigot server.
<br>For that, you need to put the ProAntiTab jar-file in the _"plugins"_ folder of your server. 
<br><br>
**Step 2**
<br>
Start your server and everything is done! ^^
<br><br><br>
# Proxy & Spigot (e.g.: Bungeecord & Spigot)

**Trick for Velocity servers:**
<br>
If you are using **Velocity**, then you can actually just install ProAntiTab on your Velocity proxy alone.
<br>
To put it more simply. You can just put the ``ProAntiTab.jar`` file into the ``plugins`` folder of your proxy server, and could use it this way instead and avoid the whole setup down below. ^^
<br>
For additional information regarding this and how to avoid issues while doing so, please check the following pages below:
<br>
- https://github.com/RayzsYT/ProAntiTab/wiki/FAQ#can-i-install-pat-just-on-my-proxy-server
- https://github.com/RayzsYT/ProAntiTab/wiki/FAQ#why-do-my-commands-not-appear-on-some-servers

<br> <br>

**Step 1**
<br>
Install ProAntiTab on all servers. That includes your proxy and all backend servers.
<br>Your backend servers are all of your Spigot servers that are connected with your proxy.
<br>The proxy can be your Bungeecord, Waterfall, or your Velocity server. Depends on the software you use to connect your backend servers with.
<br><br>**In short:** You put the ProAntiTab jar-file in the _"plugins"_ folders of all your servers. 
<br><br>
**Step 2**
<br>
Go to your proxy plugins folder, open the _ProAntiTab/token.yml_ file, search for the token and copy this token. This token is the access token so that the Spigot server can communicate with the proxy afterwards and exchange information.
<br>Here's an example of how this token looks like:
<br>
```yaml 
token: ID32-FNI3-3FOc-34FD
```
<br><br>
**Step 3**
<br>
Next, go to your backend server plugins folder, open the _ProAntiTab/config.yml_ and search for "handle-through-proxy".
<br>This will look like this:
<br>
```yaml
handle-through-proxy:
  enabled: false
  token: insert-token-of-proxy-here
```
Here you have to set the option "enabled" to true and insert the token you have copied from your proxy before.
<br><br>
**Step 4**
<br>
Start all servers and everything is done! ^^