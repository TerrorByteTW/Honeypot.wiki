## Welcome to the Honeypot wiki!

## Commands
/honeypot
* The main command for the Honeypot plugin

/honeypot create <ban | kick | warn | notify | nothing>
* Create a Honeypot block with the following action. 

/honeypot remove
* Removes a Honeypot block

/honeypot reload
* Reload the configuration file

## Permissions
honeypot.*
* Wildcard permission. Grants all permissions to players who have this, including Honeypot exemptions

honeypot.commands
* This permission is needed to run any command. Even if you have honeypot.create, honeypot.remove, or honeypot.reload, you must have honeypot.commands to use them

honeypot.create
* Allows players to use the **/honeypot create** command.

honeypot.remove
* Allows players to use the **/honeypot remove** command. Also enables players to break Honeypot blocks regardless of if the config disables Honeypot destruction or not.

honeypot.notify
* Players with this permission are notified to the destruction of *notify* Honeypots, meaning any Honeypot created with **/honeypot create notify** will notify players with this permission.

honeypot.exempt
* Players with this permission are exempt from all Honeypot actions. Please note if the plugin config disables Honeypot breaking, the player is exempt from an action, and does not have the honeypot.remove permission, the honeypot block block will not be removed however no action will be taken.

honeypot.reload
* Allows players to reload the configuration file

honeypot.update (Applies to version 1.3+)
* Notifies anyone with this permission if there are updates to the plugin at player join

## Config.yml
See [this link](https://github.com/redstonefreak589/Honeypot/wiki/Example-Config) for an example config.yml

database: sqlite
* This value determines whether the plugin uses JSON or SQLite for storage. Defaults to SQLite which is lightyears better, but you still have the option. Valid options are sqlite or json. Defaults to sqlite if this value is incorrect or doesn't exist.

blocks-broken-before-action-taken: 1
* The amount of Honeypot blocks a player is required to break before action is taken. Default is 1

allow-player-destruction: true
* Enables or disables the destruction of Honeypot blocks. If this is true, blocks-broken-before-action-taken will be ignored and default to 1. Default is true.

allow-explode: false
* Enables Honeypot blocks to be blown up (Creepers, Ghasts, TNT, etc.)

allow-enderman: false
* Enables enderman to pick up and remove Honeypot blocks

enable-container-actions: true
* Enables honeypot actions on containers if they are opened, not just if they are broken. Does not apply to Enderchests since their inventories are unique to each player (Applies to version 1.2+) 

kick-reason: "Kicked for breaking honeypot blocks. Don't grief!"
* This message will be displayed for *kick* type Honeypots.

ban-reason: "You have been banned for breaking honeypot blocks"
* This message will be displayed for *ban* type Honeypots.

warn-message: "Please don't grief builds!"
* This message will be send to the player if they attempt to break a *warn* type Honeypot.

chat-prefix: "&b[Honeypot]&r"
* The prefix the plugin will use when spitting out chat messages (Applies to version 1.2+)