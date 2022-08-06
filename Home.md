## Welcome to the Honeypot wiki!

## Commands
/honeypot
* The main command for the Honeypot plugin. This will bring up the GUI by default

/honeypot create <ban | kick | warn | notify | nothing | custom>
* Create a Honeypot block with the following action. 

/honeypot remove
* Removes a Honeypot block

/honeypot reload
* Reload the configuration file

/honeypot locate
* Locates all Honeypots within a defined radius (Configuration in config.yml)

/honeypot help
* Shows the Honeypot help message

/honeypot upgrade
* Upgrades custom honeypots from version 1.6 to < 2.1.0 to the 2.1.0 format.

## Permissions
honeypot.*
* Wildcard permission. Grants all permissions to players who have this, including Honeypot exemptions

honeypot.commands
* This permission is needed to run any command. Even if you have honeypot.create, honeypot.remove, or honeypot.reload, you must have honeypot.commands to use them

honeypot.create
* Allows players to use the **/honeypot create** command.

honeypot.custom
* Allows players to use the **/honeypot create custom** subcommand.

honeypot.remove
* Enables players to break Honeypot blocks regardless of if the config disables Honeypot destruction or not.

honeypot.removecommand
* Allows players to use the **/honeypot remove** command.

honeypot.notify
* Players with this permission are notified to the destruction of *notify* Honeypots, meaning any Honeypot created with **/honeypot create notify** will notify players with this permission.

honeypot.exempt
* Players with this permission are exempt from all Honeypot actions. Please note if the plugin config disables Honeypot breaking, the player is exempt from an action, and does not have the `honeypot.remove` permission, the honeypot block will not be removed however no action will be taken.

honeypot.reload
* Allows players to reload the configuration file

honeypot.update
* Notifies anyone with this permission if there are updates to the plugin at player join

honeypot.upgrade
* Allows use of the /honeypot upgrade command. This command can be extremely destructive, so please be careful!

## Config.yml
See [this link](https://github.com/redstonefreak589/Honeypot/wiki/Example-Config#configyml) for an example config.yml and an explanation of all values.

## Gui.yml
See [this link](https://github.com/TerrrorByte/Honeypot/wiki/Example-Config#guiyml) for an example gui.yml and an explanation of all values.

## Honeypots.yml
See [this link](https://github.com/TerrrorByte/Honeypot/wiki/Example-Config#honeypotsyml) for an example honeypots.yml and an explanation of all values.

## Creating custom actions
1. Create your Custom Action in the honeypots.yml file (See [this page](https://github.com/TerrrorByte/Honeypot/wiki/Creating-Custom-Actions) for more info)
2. Type `/honeypot create custom <action name>`. Action Name will tab-complete based on values in the config!
3. You may also use the GUI to create custom actions. See [this page](https://github.com/TerrrorByte/Honeypot/wiki/Creating-Custom-Actions#icons) for info one what each icon means in the GUI.

## FAQ
Q) Is Honeypot efficient?<br>
A) Honeypot tries to be as efficient as possible. It shouldn't cause too much lag on your server, however I'm always optimizing. If you have an issue with the plugin or a suggestion on how to improve it, please let me know!

Q) Is Honeypot secure?<br>
A) I've taken all precautionary steps to ensure Honeypot is secure. Honeypot is obviously a Spigot plugin so it is only as secure as Spigot. It doesn't store any personal information about players or servers, and only collects anonymous statistics via [bStats](https://bstats.org/plugin/bukkit/Honeypot/15425). The plugin is open source for peer review and I also use SonarCloud to scan my code and ensure no slippery security flaws sneak in. Of course, this is all available to the public. Clicking the SonarCloud badge on the README.md page will take you to the SonarCloud dashboard.

Q) How does Honeypot work?<br>
A) Great question! Honeypot, at its core, is simply a tool for storing and retrieving data from a database, and running actions depending on that retrieved data. A staff member creates a Honeypot and defines an action which is then stored in an SQLite database. Then, when a player interacts with that Honeypot, the action is retrieved from the DB and ran against the player. That's the simple definition, there's a lot more to it, of course 😉

Q) I hear there's a new caching feature. What's that?<br>
A) Yeah, so that feature is being released in an upcoming version, 2.3.0 (By the time you read this it may already be out). Caching works by storing the latest `n` queried Honeypots in memory (RAM). That way, when the plugin checks if a block is a Honeypot, it doesn't have to query the database so much. Essentially, when Honeypot needs to check if a block is a Honeypot or not, it'll first check the cache to see if that block exists there. If the block exists, then we know it's a Honeypot and we skip querying the database altogether. If it doesn't exist in cache, it'll then check the database. If the block exists in the Database, then we know it's a Honeypot and it'll _store_ that Honeypot in the cache for future use so if it that same block is queried again it doesn't have to go to the DB 😃

This feature can be disabled and the cache size can also be configured. If you have extra RAM, I'd recommend keeping the cache pretty large. Currently, the maximum size the cache can be is 50 Honeypots (This is a hardcoded value just to ensure my sanity lol).