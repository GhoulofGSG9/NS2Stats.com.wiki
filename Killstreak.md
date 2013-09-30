** Overview
This Plugin provides a easy way to count killstreaks. It will print out reached killstreaks of players at the chat and if set so plays Quakesounds to give killstreak.

*All players* are given access to *sh_disablesounds* to disable sounds for their client.


** Default Config
The default config looks something like this:

#+BEGIN_EXAMPLE
{
    "SendSounds": false
  }
#+END_EXAMPLE

The file should be called "Killstreak.json" and should be placed in the directory defined as your plugin config directory (default is config://shine/plugins).

** Config Options
|Option|Description|
|------+-----------|
|SendSounds|If true, Quake sounds will be played for all clients with sounds enabled.|

** Commands
|Command|Arguments|Description|
|-------+------------+---------+-----------|
|sh_disablesounds|N/A|turn on/off Sounds.|
