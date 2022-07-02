# Creating custom actions

Version v2.1.0 brings a new way to create custom actions. They're more secure and are _much_ more customizable than in previous versions. Let's check it out!

## Upgrading from previous versions
If you used Honeypot from version 1.6 to 2.0.1, you may have used custom actions. In Honeypot 2.1, the way custom actions are handled is different. Luckily, you can easily upgrade them! Run `/honeypot upgrade` and **carefully read the message you receive**. Once read, you can use `/honeypot upgrade confirm` to confirm the upgrade. **DO NOT RUN THIS MORE THAN ONCE**. You **WILL** break your existing custom Honeypots and will have a very hard time recovering if you do. To fix this, you will need to edit the `honeypots.db` file in the plugin data folder, and fix all the actions within `honeypots.yml`. Seriously, just don't run this more than once.

I do not suggest renaming the imported actions unless you absolutely need to. Imported actions are listed as `import#`. The upgrade command automatically recreates the Honeypots with the action of `import#`, so that way you don't have to do it yourself. However, if you rename them, your Honeypots will not be able to reference the action and will just not work. Proceed with renaming with caution 😁

## Custom Action Types
There are three types of custom actions, and more may be implemented soon:
1. Command
2. Permission
3. Broadcast

A command action runs a list of commands. No longer are you limited to just one command!
A permission action can grant and remove permissions from a player upon breaking.
A broadcast action broadcasts a message to all players on the server.

## Messages
Each action type, regardless of which one, also supports messages. Messages are a list of, well, messages you'd like to send to a player. You can have one, or you can have 100. There really isn't a limit.

## Placeholders
There are three placeholders for custom actions. These can be used in commands, messages, and broadcasts, but **not** permissions. These are also listed in the config comments in case you forget.

- %player% - The player who broke the Honeypot
- %pLocation% - The location of the Player
- %bLocation% - The location of the Honeypot

## Icons
If you use the Honeypot GUI to create a custom action, you will see 1 of 3 different icons for each custom action you have configured:
1. Command Block
2. Tripwire Hook
3. Book

These correspond to command, permission, and broadcast types, respectively. The name of these items will be the name of your action. This makes it just a bit easier to identify your custom action.

## Example
Take a look at the below action. This is one of the included demo actions in the plugin.

```yaml
demo-command:
  type: command
  commands:
  - eco take %player% 1000
  - minecraft:clear %player%
  messages:
  - Bad player! You've been fined &4$1000&r for breaking Honeypots
```

An action is built first by specifying a root key. In YML, indentation defines the location of the key. A root key is a key with no indentation. This means that `demo-command` is the root key. 

Next, you have three different indented subkeys: type, commands, and messages. Type is where you specify which type of Honeypot you'd like this to be. In this case, it's a command Honeypot. You can specify a list of commands, or just one. It's up to you. Just make sure you format this as a list, regardless of how many commands you have!

Finally, you have a messages subkey. This is also a list of messages you'd like to send the player. Notice that it supports color formatting as well.

***

Let's take a look at another type of action
```yaml
demo-permission:
  type: permission
  permissions-add:
  - my.special.permission
  permissions-remove:
  - essentials.kit
  - essentials.back
  messages: []
```

In this, we see the root key is `demo-permission`, meaning our action is called demo-permission. We also see it's a permission type action. In permission type actions, you can add and remove permissions from a player. If you don't want to add or remove any, you can just leave the corresponding subkey as an empty list. For example:
```yaml
permissions-add: []
```

You can also see the messages field is blank. This means that the player will not receive any notification that they broke a Honeypot.


***

Finally, please note that if you want to start a message, broadcast, etc. with a placeholder, please make sure you include `''` as well, otherwise it will throw an error. For example, this is acceptable

```yaml
  broadcasts:
  - '%player% was caught breaking a Honeypot at %bLocation%! Everyone boo them'
```

This will error
```yaml
  broadcasts:
  - %player% was caught breaking a Honeypot at %bLocation%! Everyone boo them
```