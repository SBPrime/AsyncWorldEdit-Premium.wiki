[Back to main page](https://github.com/SBPrime/AsyncWorldEdit-Premium/wiki)

# **AsyncWorldEdit** commands

All commands should be in this format: **/awe <command> <arg1> <arg2> ...**. If no command name is given the help will be displayed (**/awe**).

## **Help**
Display help for the plugin.

**Usage:** Help [commandName]
* _commandName_ - The name of the command to display detailed informations

**Sample:**

_/awe help jobs_ - Display help for _jobs_ command.

## **Reload**
Reload plugin configuration entries and update groups.

**Permissions used by the command:** 
* AWE.admin.reload

**Usage:** Reload [all|config|groups]
* config - reload AsyncWorldEdit configuration, and message strings
* groups - update he permission groups assigned to logged players (required if you changed _AWE.Groups.x_ permission node)
* all - reloads the configuration and updates the permission groups

**Sample:**

_/awe reload config_ - Reload plugin configuration.

## **Jobs** 
This command displays number of block queued on the player job list, the size of the queue, how fast are the block placed and how long it will take to place all queued blocks. If no parameter is given it displays information for current user.

**Permissions used by the command:** 
* AWE.user.jobs
* AWE.admin.jobs
* AWE.admin.jobs.all

**Usage:** Jobs [u:<userName>|all]
* _u:userName_ - the name of the player.

**Sample:**

_/awe Jobs u:herobrine_ - Display the number of queued blocks for user herobrine.

_/awe Jobs all_ - Display the number of queued blocks for all users.

## **Purge**
Clear the block queue for specified used (or all). If no parameter is used it clears the queue for calling user.

**Permissions used by the command:** 
* AWE.user.purge
* AWE.admin.purge
* AWE.admin.purge.all

**Usage:** Purge [u:<userName>|all]
* _u:userName_ - the name of the player.

**Sample:**

_/awe Purge u:herobrine_ - Clear the block queue for user herobrine.

_/awe Purge all_ - Clear the block queue for all users


## **Cancel**
Cancel a specified job for used. If no user name is used it cancels the job for calling user.

**Permissions used by the command:** 
* AWE.user.cancel
* AWE.admin.cancel

**Usage:** Cancel [u:<userName>] <job id>
* _u:userName_ - the name of the player.

**Sample:**

_/awe Purge u:herobrine_ 1 - Cancel job #1 for user herobrine.


## **Toggle** 
Toggle AsyncWorldEdit operations on or off for calling player (specified player)

**Permissions used by the command:** 
* AWE.user.mode.change
* AWE.user.admin.change

**Usage:** Toggle [u:<userName>] [on|off]
* _u:userName_ - the name of the player.

**Sample:**

_/awe Toggle u:herobrine_ - Change AWE mode for user herobrine

_/awe Toggle on_ - Toggle AWE mode on for the calling player


## **Speed** 
View or change the block placing speed for calling player (specified player)

**Permissions used by the command:** 
* AWE.user.speed.view
* AWE.user.speed.change
* AWE.admin.speed.change

**Usage:** Speed [[u:<userName>] <newSpeed>]
* _u:userName_ - the name of the player.
* _newSpeed_ - new block placing speed (can't exceed the value from permission group), use <= 0 for group default.

**Sample:**

_/awe Speed u:herobrine_ - View block placing speed for user herobrine

_/awe Speed 10_ - Set block placing speed to 10 for calling player


## **Messages** 
Allows to toggle on/off a messaging system for calling player (specified player)

**Permissions used by the command:** 
* AWE.user.messages.change
* AWE.admin.messages.override
* AWE.admin.messages.change

**Usage:** Messages [u:<userName>] <systemName> [on|off]
* _u:userName_ - the name of the player.
* _systemName_ - the messaging system (CHAT, BAR, TALKATIVE)

**Sample:**

_/awe Messages u:herobrine_ BAR off - Turn off the progress bar for user herobrine

# **ReplaceNd** 
Replace blocks in selected area and keep the data

**Permissions used by the command:** 
* worldedit.region.replace

**Usage:** /replacend [<from>] <to>
* _from_ - the from block pattern.
* _format_ - the to block pattern

**Aliases:** _/rend_, _/repnd_

**Sample:**

_/replacend oak_stairs stone_stairs


# **Schematic commands**
AsyncWorldEdit adds two additional schematic commands to WorldEdit. 

## **Schematic info** 
Displays the schematic information

**Permissions used by the command:** 
* awe.excommands.schematic.info

**Usage:** /schematic info <fileName> [<format>]
* _fileName_ - the name of the file to load.
* _format_ - the name of the schematic format

**Aliases:** _info_, _size_

**Sample:**

_/schematic info Spawn.schematic

## **Schematic place** 
Place schematic directly on the map without loading it to the clipboard

**Permissions used by the command:** 
* awe.excommands.schematic.place

**Usage:** /schematic place <fileName> [<format>] [-a] [-f]
* _fileName_ - the name of the file to load.
* _format_ - the name of the schematic format
* _-a_ - do not place the air blocks
* _-f_ - use player facing for orientation

**Sample:**

_/schematic place Spawn.schematic -a

# **Direct chunk commands**
The direct chunk manipulation commands should be in this format: **/chunk <command> <arg1> <arg2> ...**. If no command name is given the list of available commands will be displayed (**/chunk**). 

**Warning:** _//chunk_ and _/chunk_ is a different command.

## **Relight selected chunks**
This command is used to force light recalculation for selected chunks

**Permissions used by the command:** 
* awe.excommands.chunk.relight

**Usage:** /chunk relight

**Sample:**

_/chunk relight


## **Clear selected chunk** 
Removes all entities and blocks from the selected chunks

**Permissions used by the command:** 
* awe.excommands.chunk.clear

**Usage:** /chunk clear

**Sample:**

_/chunk clear

## **Fill selected chunks** 
Set the selected area to blocks

**Permissions used by the command:** 
* awe.excommands.chunk.set

**Usage:** /chunk set <pattern> [-f]
* _pattern_ - the WorldEdit block pattern
* _-f_ - expand the selection to full chunks

**Sample:**

_/chunk set stone,glowstone -f

## **Replace selected chunks** 
Set selected chunks that match the provided mask

**Permissions used by the command:** 
* awe.excommands.chunk.replace

**Usage:** /chunk replace [from] <pattern> [-w]
* _from_ - the Mask definition to use for matching blocks
* _pattern_ - the WorldEdit block pattern
* _-w_ - expand the selected region to entire world

**Sample:**

_/chunk replace dirt stone,glowstone
 
## **Fill selected chunks to current chunk** 
Copies the chunk that the player is currently in to selected chunks

**Permissions used by the command:** 
* awe.excommands.chunk.fill

**Usage:** /chunk fill

## **Clone selected chunks to current chunk** 
Copies the chunk selected chunks to the chunk that the player is currently in

**Permissions used by the command:** 
* awe.excommands.chunk.clone

**Usage:** /chunk clone

## **Copy the selected area to WorldEdit clipboard** 
Copies the selected region to WorldEdit clipboard using direct chunk api

**Permissions used by the command:** 
* awe.excommands.chunk.copy

**Usage:** /chunk copy

## **Paste the WorldEdit clipboard** 
Copies the WorldEdit clipboard to the world using direct chunk api

**Permissions used by the command:** 
* awe.excommands.chunk.paste

**Usage:** /chunk paste [-a] [-l]
_-a_ - Ignore the air blocks
_-l_ - Do not recalculate the block lighting (much faster paste)