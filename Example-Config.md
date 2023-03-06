# config.yml:

```yaml
######################################################################
#                 D A T A B A S E   S E T T I N G S                  #
######################################################################

# File verison (do NOT edit):
file-version: 14

# How many Honeypots to store in cache at any given time. The maximum size is 50, and anything larger than that is ignored.
# Setting this to <=0 will disable caching
# Please see https://github.com/TerrorByteTW/Honeypot/wiki#faq for more info. If you don't know what this is, leave it alone
cache-size: 20

# Determines if the config was generated prior to version 1.6 (DO NOT EDIT)
upgraded: true

# The database-type option has been removed for now. The only options were JSON and SQLite.
# JSON support has been removed because I did not like how it was implemented, and it was very difficult to build on to. The default and only option is SQLite, however I plan
# on implementing some more options in the future

######################################################################
#                     P L U G I N   S E T T I N G S                  #
######################################################################

# The number of honeypot blocks a player is allowed to break before any action is taken. Default is 1 (immediate action)
blocks-broken-before-action-taken: 1

# Allow players to break Honeypot blocks. If set to false, the block will not be allowed to be broken
# If set to true, then blocks-broken-before-player-action-taken will be IGNORED
allow-player-destruction: true

# Allow honeypot blocks to be blown up (TnT, Creepers, Ghasts, etc.). Default is false
allow-explode: false

# Allow enderman to pick up Honeypot blocks. Default is false
allow-enderman: false

container-actions:
  # Enable actions when a player opens any container (excluding entity containers like Donkeys and Villagers)
  enable-container-actions: true
  # If you want to use InventoryClickEvents instead of PlayerInteractEvent, set to true. Defaults to false
  use-inventory-click: false
  # Only trigger actions if inventory clicks are set to true and items are taken. Defaults to true.
  only-trigger-on-withdrawal: true

# Enable players to still open inventories if container actions are enabled. Always true if use-inventory-click is true. Defaults to false
always-allow-container-access: false

# Range in which /honeypot locate and /honeypot remove near (And their GUIs) will search
search-range: 5

# enabled: Check for ghost pots periodically.
# check-interval: How often to check for ghost pots, in MINUTES. 20 minutes = 1 Minecraft day.
# Server restarts are required to update these values, as these settings are grabbed on plugin load and are not re-evaluated
ghost-honeypot-checker:
  enable: true
  check-interval: 20

# Enable more detailed logging, stored in a honeypot.log file in the Honeypot folder
enable-logging: true

######################################################################
#                      C H A T   S E T T I N G S                     #
######################################################################

# Select your language. Current supported languages are: [en_US, es_MX, fr_FR, ja_JP]
# Want to create your own translation? Visit here: https://github.com/TerrorByteTW/Honeypot/wiki/Translating-Honeypot
language: en_US

# If you're providing your own language file, set this to true. If you've incorrectly translated it, though, expect errors in console!
# If you don't know what this is, leave it set to false
bypass-language-check: false

# The amount of history entries to return from the '/honeypot history query' command
history-length: 5

######################################################################
#                     F I L T E R   S E T T I N G S                  #
######################################################################

# Enabling these filters will prevent staff from creating honeypot blocks that AREN'T in the respective list below.
filters:
  blocks: false
  inventories: false

# These filter inventory openings and creation of honeypot blocks on inventories. If the filter is enabled and a player tries to open an Honeypot block that has an inventory
# not listed here, they will be allowed to open it without actions being taken. If they try to break the Honeypot, action WILL be taken (Unless block filters are enabled)
allowed-inventories:
  - CHEST
  - FURNACE

# This filter only prevents creation of these types of honeypots. If a honeypot has been previously created but is not a part of the filter, actions will still apply
# This is to prevent honeypots from being created but not removed upon breaking
allowed-blocks:
  - DIAMOND_ORE

######################################################################
#                   3 R D  P A R T Y  S E T T I N G S                #
######################################################################

# Changing this setting to true will allow players to create Honeypots within GriefPrevention areas if they have build permission there. If they don't, Honeypot creation will be blocked
# Changing this to false will always block Honeypot creation within GriefPrevention areas, even if they have permission to build there.
respect-griefprevention: false

######################################################################
#                           C R E D I T S                            #
######################################################################
# Credit where credit is due! If you contribute to Honeypot in any way, you'll get your name here
# Code Contributions: TerrrorByte
# Feature Contributions: MattVid#3488, Jammers
# Translation Contributions: siyukatu#4489 (ja_JP)
# Bug Reports: Casper#9647
# The next line is ignored, just a dummy value so the credits above get populated within the config!
thank-you: true
```

# gui.yml
```yaml
######################################################################
#                   C O N F I G   S E T T I N G S                    #
######################################################################

# File verison (do NOT edit):
file-version: 5

######################################################################
#                       G U I   S E T T I N G S                      #
######################################################################

# If multiple pages are present, which item should represent the "next page" button?
next-page-item: ARROW

# If multiple pages are present, which item should represent the "current page" button?
current-page-item: NAME_TAG

# If multiple pages are present, which item should represent the "previous page" button?
previous-page-item: ARROW

# Should honeypots reflect their actual material in the GUI, or should they be a static icon?
display-button-as-honeypot: true

# If the above is false, which item should be used to represent honeypots in the GUI?
default-gui-button: DIAMOND_ORE

# The buttons to display in the main menu
main-buttons:
  create-button: GREEN_CONCRETE
  remove-button: DIAMOND_PICKAXE
  list-button: BOOK
  locate-button: SPYGLASS
  history-button: CLOCK

# The buttons to display in the remove inventory
remove-buttons:
  remove-all-button: RED_CONCRETE
  remove-near-button: YELLOW_CONCRETE
  remove-target-button: GREEN_CONCRETE

# The buttons to display in the create menu
create-buttons:
  kick-button: YELLOW_CONCRETE
  ban-button: RED_CONCRETE
  warn-button: GREEN_CONCRETE
  notify-button: OAK_SIGN
  nothing-button: BARRIER
  custom-button: WRITTEN_BOOK
```

# honeypots.yml
```yaml
##########################################################
# The plugin allows you to run commands, broadcast chat  #
# messages, or add/remove permissions. Some fields are   #
# optional, please review the Honeypot wiki for more     #
# You can have multiple messages, permissions, and       #
# commands in the fields below. Try it out!              #
#                                                        #
# All Honeypot types support sending the player messages #
##########################################################
# Placeholders for messages include:                     #
# %player% - The player who broke the Honeypot           #
# %pLocation% - The location of the Player               #
# %bLocation% - The location of the Honeypot             #
# For more information, please visit the Honeypot wiki   #
##########################################################

demo-command:
  type: command
  commands:
  - eco take %player% 1000
  - minecraft:clear %player%
  messages:
  - Bad player! You've been fined &4$1000&r for breaking Honeypots

demo-permission:
  type: permission
  permissions-add:
  - my.special.permission
  permissions-remove:
  - essentials.kit
  - essentials.back
  messages: []

demo-broadcast:
  type: broadcast
  broadcasts:
  - '%player% was caught breaking a Honeypot at %bLocation%! Everyone boo them'
  - You can have more than one message in the broadcast field
  messages:
  - Shame on you, %player%, the whole server knows now.
```

## Language Files
All language files are formatted like this. Here is the language file for en_US:
```yaml
language-version: 2
prefix: "&6[Honeypot]&r"
kick-reason: "Kicked for breaking honeypot blocks. Don't grief!"
ban-reason: "You have been banned for breaking honeypot blocks"
warn-message: "Please don't grief builds!"
already-exists: "This is already a Honeypot block. If you wish to change the action, please remove and recreate it"
success:
  created: "Successfully created Honeypot!"
  removed: "Successfully removed Honeypot!"
  default: "Success!"
not-a-honeypot: "&cThis is not a Honeypot block"
no-permission: "&cYou don't have permission to use this command"
reload: "Reloading config files. If you've changed the language, please restart the server for that change to take effect."
found-pots: "Highlighting honeypot blocks within range"
no-pots-found: "No honeypot blocks found within range"
update-available: "An update is available for this plugin. Download it at &6https://github.com/TerrorByteTW/Honeypot&r for the latest features and security updates!"
against-filter: "This block is not in the filter, so you can't do that!"
not-looking-at-block: "You need to be looking at a block to perform this command"
no-exist: "Could not find that Honeypot type in the config"
deleted:
  all: "Deleted all honeypot blocks"
  near: "Deleted all honeypot blocks nearby"
upgrade: "&cWARNING!&r After importing, you must not rename the converted actions! Doing so will cause your Honeypots to cease functioning. Run &c/honeypot upgrade confirm&r to upgrade"
already-upgraded: "&cYou have already ran the upgrade command!&r You should NOT use this command again. Please reach out to the plugin author if you need to do another upgrade, they can provide instructions on how to do so"
worldguard: "Honeypots are disabled in this region"
griefprevention: "This area is protected by GriefPrevention, and you don't have permission to build"
unknown-error: "Unknown error. Please contact server admin"
staff-broke: "Just an FYI this was a honeypot. Since you broke it we've removed it"
exempt-no-break: "You are exempt from break actions, but do not have permissions to remove honeypot blocks. Sorry!"
searching: "Searching, please wait..."
truncating: "Trimming results per config settings..."
not-online: "&cThis player is not online!"
no-history: "No history found for this player!"
```