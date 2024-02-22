# THIS PAGE IS BEING UPDATED
Here be dragons! This page is out of date, and is in the process of being updated. Check back later for the most up-to-date info!

# Creating custom actions

Version v2.1.0 brings a new way to create custom actions. They're more secure and are _much_ more customizable than in previous versions. Let's check it out!

## Custom Action Features
Custom actions may implement one or more feature, and more may be implemented soon:
1. Command
2. Permission
3. Broadcast

A command action runs a list of commands. No longer are you limited to just one command!
A permission action can grant and remove permissions from a player upon breaking.
A broadcast action broadcasts a message to all players on the server.

## Messages
Actions also supports messages. Messages are a list of, well, messages you'd like to send to a player. You can have one, or you can have 100. There really isn't a limit.

## Placeholders
There are three placeholders for custom actions. These can be used in commands, messages, and broadcasts, but **not** permissions. These are also listed in the config comments in case you forget.

- %player% - The player who broke the Honeypot
- %pLocation% - The location of the Player
- %bLocation% - The location of the Honeypot
- %world% - The world the Honeypot was in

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