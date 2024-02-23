# Creating custom actions

Version v2.1.0 brings a new way to create custom actions. They are more secure that previous methods by requiring customization via the filesystem (Meaning: Access to your panel or the host itself) and are _much_ more customizable than in previous versions. Let's check it out!

## Custom Action Features
Custom actions may implement one or more features, and more may be implemented:
* Command
* Permission
* Broadcast

A command action runs a list of commands. No longer are you limited to just one command! <br>
A permission action can grant and remove permissions from a player upon breaking. <br>
A broadcast action broadcasts a message to all players on the server. <br>

## Messages
Actions also supports messages. Messages are a list of, well, messages you'd like to send to a player. You can have one, or you can have 100. There really isn't a limit.

## Placeholders
There are four placeholders for custom actions. These can be used in commands, messages, and broadcasts, but **not** permissions. These are also listed in the config comments in case you forget.

- %player% - The player who broke the Honeypot
- %pLocation% - The location of the Player
- %bLocation% - The location of the Honeypot
- %world% - The world the Honeypot was in

## Icons
To make it easier to identify your actions if you chose to use the GUI to create Honeypots, you may provide an `icon` in the action definition. These icons are simply the name of a block or item you'd like them to display. However, they must be formatted in a specific way. To get a list of _all_ the Materials you can use as icons, [visit the Spigot documentation here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html).

## Example
Take a look at the below action. This is one of the included demo actions in the plugin.

```yaml
demo-everything:
  commands:
    - "eco take %player% 1000"
    - "minecraft:clear %player%"
  permissions-add:
    - my.special.permission
  permissions-remove:
    - essentials.kit
    - essentials.back
  broadcasts:
    - "%player% was caught breaking a Honeypot at %bLocation%! Everyone boo them"
    - "You can have more than one message in the broadcast field"
  messages:
    - "Bad player! You've been fined &4$1000&r for breaking Honeypots"
  icon: HONEY_BLOCK
```

An action is built first by specifying a root key. In YAML, indentation drives pretty much the entire file format, and determines "where" a key lives in the document tree. A root key is a key with no indentation. This means that `demo-everything` is the root key. 

Next, you have multiple different indented options: commands, permissions-add, permissions-remove, broadcasts, messages, and icon. You can have all of these options, or omit some of these options. It really doesn't matter. You can also specify lists in each option, or just have a single item. It's up to you. Just make sure you format this as a list, regardless of how many commands you have!

***

Please note that if you want to start a message, broadcast, etc. with a placeholder (Internal or part of PlaceholderAPI), please make sure you include `''` as well, otherwise it will throw an error. For example, this is acceptable

```yaml
  broadcasts:
  - '%player% was caught breaking a Honeypot at %bLocation%! Everyone boo them'
```

This will error
```yaml
  broadcasts:
  - %player% was caught breaking a Honeypot at %bLocation%! Everyone boo them
```

This is due to the syntax of YAML, and not Honeypot. Be sure you always follow YAML syntax rules!