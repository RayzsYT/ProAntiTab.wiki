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
# Proxy & Spigot (e.g.: Bungeecord/Velocity & Spigot)

Installing ProAntiTab on the proxy is actually pretty easy.
<br>

You can just put ProAntiTab onto the plugins folder of your proxy server and be done with it. Since the proxy will then handle the tab-completion and command execution by its own completely. It will **not be necessarily required** to install ProAntiTab on your backend servers as well. (which would be the **official way**)
<br>

But installing ProAntiTab the more **official way** gives you some small benefits like having the commands auto-update live while managing PAT.
<br>

It also synchronizes config changes from the proxy with all backend servers, making it only important to apply PAT changes on the proxy alone and not on all the backend servers as well. You can read more about all the benefits you gonna miss out here:
> https://github.com/RayzsYT/ProAntiTab/wiki/FAQ#can-i-install-pat-just-on-my-proxy-server

<br> <br>
But if you would like to follow the more **official way** to use all of the PAT features, then follow the instructions below:

<br>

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
<br>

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

<br> <br>

**(!) It is recommended to use ProAntiTab with LuckPerms on both proxy and backend with a connected database, so that PAT related permissions are all the same on all servers.** But of course this is not a must have.