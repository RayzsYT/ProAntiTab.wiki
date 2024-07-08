# Introduction
It might sound weird but ProAntiTab tries to be as user-friendly as it possibly can.
<br>I know that the amount of commands and possebilities might frighten or confuse the one or another server owner and this is quite understandable.
<br><br>"_Who wouldn't be? It's much to learn after all!_"
<br>Well, it's actually pretty easy and self-explainable once it's understood!
<br>Allow me to explain to you how my plugin can be used and how you can customize it to your personal liking! ^^
<br><br><br>
# Block or whitelist commands?
<br>In the config.yml of ProAntiTab is an option called _"turn-blacklist-to-whitelist"_ that is enabled by default.
<br>When this option is enabled, the general-list of PAT is acting like as a whitelist. That means that every other command is therefore blocked.
<br>If this option is disabled, every command is accessable and tab-able except for those commands that are in the general-list.
<br>I call these two scenarios the BLACKLIST and WHITELIST mode.
<br>Here to sum it up:
```yaml
true: WHITELIST mode
false: BLACKLIST mode
```
Knowing that we can go to the next step.

<br>In your ProAntiTab folder you'll find a file called _"storage.yml"_ where all your commands, groups and other information are stored.
<br>Depending on if you open the on your proxy or on your backend server, the file might be bigger or smaller.
<br>But what both lists have similar is the general-list which looks like this.
```yaml
global:
  commands:
    - pl
    - plugins
    - ver
    - version
    - icanhasbukkit
```
The commands listed in there are the commands that are affected by the **BLACKLIST** and **WHITELIST** mode.
<br>If the **WHITELIST** mode would be active, only the commands listed in there would be accessable for the players.
<br>Therefore the opposide, the **BLACKLIST** mode, blocks only these commands listed in there.
<br><br>
To put a command to that list you have two options:
<br>
<br>**Option 1:**
<br>You use the ingame commands.
<br>Just type ``/(b)pat add (command)`` if you want to add a command to the list or type ``/(b)pat rem (command)`` to remove a command from that list.
<br>You can also clear the whole list with ``/(b)pat clear``. This empties the entire list.
<br>
<br>**Option 2:** 
<br>You just add more lines and write the commands in that file yourself.
<br>After the change you just need to execute the ``/(b)pat reload`` command and everything should be done!
<br>
<br>If you loose track of which commands you have added and not, don't worry. PAT tab-completes only possible commands but even if that doesn't do the job, you can always keep track of your current list by using the ``/(b)pat ls`` command.
<br><br><br>

## Block or whitelist commands only on specific servers
Yes you heard right. You can set an entirely seperate list for one specific server and how to use it is very simple as well!
<br>
