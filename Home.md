## Welcome to the Honeypot wiki!

## Goals
* **👀 Privacy focused.** This plugin only collects basic statistics using bStats and nothing more. If you want to know more about this in layman's terms, I'm happy to share! You can view all stats [here](https://bstats.org/plugin/bukkit/Honeypot/15425)
* **💪 Lightweight.** I wanted this Honeypot plugin to be lightweight. I'm still working on optimizing the code but so far so good.
* **😄 Easy to update.** Honeypot uses pretty basic APIs and is hopefully easy to understand, making it not too complicated to update.
* **🔨 Easy to build upon.** Each object type in the plugin uses a management class which allows me to expand functionality without making major code changes. I designed the command and listener managers to be extensible, enabling me to add commands, subcommands, and listeners at any time without _changing_ existing code, only adding new code. It also has the added benefit of making it easier for other developers to fork and add on things. 

So far I believe I've met those goals, but I'm working on adding more features to the plugin and continuously optimizing as time goes on.

## Commands

Staff will require the `honeypot.commands` permission to use any commands, including `/honeypot help`.

| Command                                                               | Permission       | Description                                                                                                |
|-----------------------------------------------------------------------|------------------|------------------------------------------------------------------------------------------------------------|
| /honeypot                                                             | honeypot.gui     | Alias for `/honeypot gui`                                                                                                           |
| /honeypot create <ban \| kick \| warn \| notify \| nothing \| custom> | honeypot.create  | Creates a honeypot of type `type`                                                                          |
| /honeypot remove (near \| all)                                        | honeypot.remove  | Remove the honeypot you're looking at. Specify `near` or `all` to remove nearby Honeypots or all Honeypots |
| /honeypot reload                                                      | honeypot.reload  | Reloads the honeypot config. This is the only command that'll work in the console                          |
| /honeypot locate                                                      | honeypot.locate  | Locate nearby Honeypots                                                                                    |
| /honeypot help                                                        |                  | Display the help menu                                                                                      |
| /honeypot upgrade                                                     | honeypot.upgrade | Upgrade the DB from versions 1.6-2.0.1 to the 2.1.0+ format                                                |
| /honeypot gui                                                         | honeypot.gui     | Opens the GUI menu                                                                           |
| /honeypot history                                                     | honeypot.history  | Allows looking up a players honeypot history                                                          |

## Other Permissions
| Permission       | Description                                                                                                    |
|------------------|----------------------------------------------------------------------------------------------------------------|
| honeypot.*       | Gives access to all Honeypot commands and permissions below                                                    |
| honeypot.break   | Allows players to break Honeypots, regardless of config values.<br> They still cannot use `/honeypot remove`   |
| honeypot.notify  | Notifies staff if a player breaks a "notify" Honeypot                                                          |
| honeypot.exempt  | Players with this permission will not be affected by Honeypots                                                 |
| honeypot.upgrade | Notifies players with this permission of a plugin update upon joining                                          |

## Configs
See [this link](https://github.com/redstonefreak589/Honeypot/wiki/Example-Config) for an example configs and explanations of all their values.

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

Q) What's the caching feature in version 2.3.0?<br>
A) Caching works by storing the latest `n` queried Honeypots in memory (RAM). That way, when the plugin checks if a block is a Honeypot, it doesn't have to query the database so much. Essentially, when Honeypot needs to check if a block is a Honeypot or not, it'll first check the cache to see if that block exists there. If the block exists, then we know it's a Honeypot and we skip querying the database altogether. If it doesn't exist in cache, it'll then check the database. If the block exists in the Database, then we know it's a Honeypot and it'll _store_ that Honeypot in the cache for future use so if it that same block is queried again it doesn't have to go to the DB 😃

This feature can be disabled and the cache size can also be configured. If you have extra RAM, I'd recommend keeping the cache pretty large. Currently, the maximum size the cache can be is 50 Honeypots (This is a hardcoded value just to ensure my sanity lol).