[Back to main page](https://github.com/SBPrime/AsyncWorldEdit-Premium/wiki)

# Server side lag
Your server might lag (when using AWE) mainly because of:

1. Too high _blocks_ value in renderer
1. Too high _time_ value in renderer
1. Too low _interval_ value in interval
1. Too high _max-time_ value in dispatcher
1. Connection too slow
1. Not enough RAM
1. Too slow CPU (Physics freeze)
1. Block loggers
1. Block access controller

## Too high _blocks_ value
Each time AWE performs an block placing operation it places a certain amount of blocks (_blocks_ for each permission group). If this value is to large the server spends too much time at placing blocks (sending to clients, saving to disks etc.). To eliminate lag caused by too many blocks changed in a package you should lower the _blocks_ values.

For a low end server you should not go over the 1000 to 2000 for each group (2000 to 4000 in total). For a high end server you could go up to 50000 in total.

## Too high _time_ value
Each time AWE performs an block placing operation it keeps placing the blocks until the allowed time is spent (_time_ for each permission group). If this value is too large the server spends too much time at placing blocks (sending to clients, saving to disks etc.). To eliminate lag caused by to high block placing time you should lower the _time_ values.

## Too low _interval_ value
Even if you have a low number of block being processed in each AWE package it still might cause your server to lag. Sometimes its best to leave the _blocks_ and _blocks-vip_ values on a higher value and increase the _interval_ value. This value is used to determine how often AWE places blocks on the map. If your server lags because of the map changing to often you should increase the _interval_ value.

For a low end server an optimal value is larger then 30 (placing blocks each 1.5s).

## Too high _max-time_ value in dispatcher
Each time AsyncWorldEdit needs to read data from the map it tries to do it in async mode. Sometimes it is not possible, in those situations AsyncWorldEdit queues those operations on the dispatcher. The dispatcher is a high priority thread therefore if there are multiple safe operations queued and you set up the allowed time to a high value you might experience lag.

I would not recommend changing of the _max-time_ value. 

## Connection too slow
Each time a chunk changes the server needs to send it to all the players. If you do large world edits that affect multiple chunks you could max out your Internet connection. To fix this issue you could increase the _interval_ value. You also could lower the number of blocks changed each interval (_blocks_).

## Not enough RAM
If your server (the physical machine) is running low on RAM the server might and probably will lag when doing large WorldEdits! In general this is caused because when the RAM on the physical machine starts to run out the OS starts using the swap space on your hard drive. This allows it to allocate more RAM then the physical machine actually has but increases the time it takes to read/write the memory. 

You could also run out of server allocated memory this almost always ends with a crash :)

There are few thing you can do:
1. Get more RAM!
1. Remove plugins from your server
1. Lower the number of allowed players
1. Lower the _queue-limit-hard_, _queue-limit-soft_ and _queue-max-size_ in AWE config
1. Disable physics freeze

## Physics freeze
Physics freeze is an feature that allows you to make your WorldEdit operations more clean. It is mostly useful when editing falling blocks (sand, gravel) or liquids (lava, water). Physics freeze stops the blocks physics until all adjacent blocks are placed. This feature requires additional amounts of memory and cpu power. If your server is lagging because of low memory or high cpu usage and you don't mind making a mess when editing liquids you should disable this (_physicsFreez_ in config). Although this feature is not mandatory I recommend that you don't disable it. If the cause of lag is low memory you should consider lowering the queue _limit-hard_, _limit-soft_ and _queue-max-size_. Or simply try to get more free memory on the server.

## Block loggers
The block logging is handled through my other plugin [BlocksHub](https://github.com/SBPrime/BlocksHub/wiki/). Through it all block place events are forwarded to block logger plugins. All block logger plugins need to store the block place/destroy data on the disk and this can take time. If you are making large edits and you have set a high _blocks_ value and low _interval_ value the block logger plugin might receive large amounts of data thet it needs to store. When enabling block logging you can check who placed a block using WorldEdit but at a price of increasing the time it takes to place a single block. This is not an issue when you edit small amount's of blocks but can increase significantly the time it takes AWE to place the blocks package. 

If you are lagging because of the block logger feature you might consider disabling it if you don't need to know who did a WorldEdit operation (WorldEdit available only for staff, players can use WorldEdit only on there plots etc.). But if you require to know who did a certain WorldEdit operation and this lags your server you should consider lowering the _blocks_ value or/and increasing the _interval_ value. In general increasing the _interval_ value is a better option if your server lags because of disk access issues.

## Block access controllers
The block access control is handled through my other plugin [BlocksHub](http://dev.bukkit.org/bukkit-plugins/blockshub/). Through it all block place events are forwarded to block access control plugins. Although I did not notice server lag caused by this feature your configuration might by different. If you are doing large edits that consist of milions of blocks and your CPU is almost maxed out this might cause your server to lag. If this is the case you should disable block access control in the config file (_checkAccess_). 

If your server does not require block access control (WorldEdit is not available to all players) or you are using world edit only on PlotMe worlds (plot me handles block access much differently and it work right out of the box without the block access control enabled) you don't need to enable this function. Although if you are running an open creative world that has safe zones you should consider using this option.

# Client side lag
Although your server may not experience TPS drop your players might experience client side lag. Those lags are caused by chunk updates being sent to the client. Chunk updates can cause the client to lag or even crash because of high bandwidth usage or high CPU usage. You can try reducing the client side lag by increasing the _interval_ value in the config file. The higher this value gets the less often AWE edits the world therefore the chunks get updated less. You could also play with the _blocks_ value.

# Quick tips:
1. Try lowering the _blocks_ value
1. Try increasing the _inteval_ value
1. Do not allow queue size bypass in perms!
1. Lower the maximum amount of blocks the players are allowed to place (queue _limit-hard_ and _limit-soft_)
1. Disable block loggers (_logBlocks_)
1. Disable block access control (_checkAccess_)
1. Try to get more free memory on the server (either by disabling features or by adding more RAM)
1. Get a faster CPU
1. Get a faster disk (SSD or RAID)