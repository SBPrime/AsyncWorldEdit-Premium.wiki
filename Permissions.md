The permissions contains information about all permission nodes used by AsyncWorldEdit. It is divided in to three groups: _admin_, _user_, _extended commands_. The first one is used for managing the plugin (configuration, jobs etc.), the second one is used to allow access to block drawing functions. The last section contains permissions for commands added to WorldEdit.

[Back to main page](https://github.com/SBPrime/AsyncWorldEdit-Premium/wiki)

# User permissions 
* **AWE.user.jobs** - this node allows the use of **Jobs** command
* **AWE.user.purge** - this node allows the use of **Purge** command
* **AWE.user.cancel** - this node allows the use of **Cancel** command
* **AWE.user.speed.view** - this node allow the use to view his block placing speed
* **AWE.user.speed.change** - this node allow the use to change his block placing speed
* **AWE.user.messages.change** - this node allow the use to turn on/off one of the messaging systems for himself
* **AWE.Groups.GroupName** - assigns the user to group _GroupName_. If a player has multiple group permission nodes the last one defined in the configuration file is used. If no group permission node is assigned the default group is used


# Admin permissions
Those permission nodes should by given only to administrators.

## Management
* **AWE.admin.reload** - grants the use of **Reload** command
* **AWE.admin.version** - informs the user on login if the plugin is updated or not
* **AWE.admin.queue-bypass** - bypass the maximum queue limit

## Drawing jobs management
* **AWE.admin.jobs** - this node allows the use of **Jobs** command on another user
* **AWE.admin.jobs.all** - this node allows the use of **Jobs** command on all users
* **AWE.admin.cancel** - this node allows the use of **Cancel** command on another user
* **AWE.admin.purge** - this node allows the use of **Purge** command on another user
* **AWE.admin.purge.all** - this node allows the use of **Purge** command on all users

## AWE mode
* **AWE.user.mode.change** - Allow the user to toggle AWE on or off for himself
* **AWE.admin.mode.change** - Allow the user to toggle AWE on or off for other players

## Block placing speed
* **AWE.admin.speed.view** - this node allow to view his block placing speed for specific user
* **AWE.admin.speed.change** - this node allow to change his block placing speed for specific user

## Messaging system
* **AWE.admin.messages.change** - this node allow the use to turn on/off one of the messaging systems for specific user
* **AWE.admin.messages.override** - this node allow the use to turn on a messaging system even if its off in the config.

# Extended commands
## Shematic
* **awe.excommands.schematic.info** - Allows the usage of _/schematic info_ command
* **awe.excommands.schematic.place** - Allows the usage of _/schematic place_ command

## Chunks
* **awe.excommands.chunk.clear** - Allows the usage of _/chunk clear_ command
* **awe.excommands.chunk.clone** - Allows the usage of _/chunk clone_ command
* **awe.excommands.chunk.copy** - Allows the usage of _/chunk copy_ command
* **awe.excommands.chunk.fill** - Allows the usage of _/chunk fill_ command
* **awe.excommands.chunk.paste** - Allows the usage of _/chunk paste_ command
* **awe.excommands.chunk.set** - Allows the usage of _/chunk set_ command