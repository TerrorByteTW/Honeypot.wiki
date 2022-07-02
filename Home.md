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

## Config.yml
See [this link](https://github.com/redstonefreak589/Honeypot/wiki/Example-Config#configyml) for an example config.yml and an explanation of all values.

## Gui.yml
See [this link](https://github.com/TerrrorByte/Honeypot/wiki/Example-Config#guiyml) for an example gui.yml and an explanation of all values.

## Honeypots.yml
See [this link](https://github.com/TerrrorByte/Honeypot/wiki/Example-Config#honeypotsyml) for an example honeypots.yml and an explanation of all values.

## Creating custom actions
1. Run /honeypot create custom _or_ use the GUI (Be sure custom actions are enabled in the config and you have the honeypot.custom permission)
2. Type your action command in chat without the / (For example, `/say Hi!` would be `say Hi!`). Type `cancel` to cancel creation.
3. Test your block!

If you do not type an action within 10 seconds, creation is cancelled.
