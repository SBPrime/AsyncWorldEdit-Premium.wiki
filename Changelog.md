[Back to main page](https://github.com/SBPrime/AsyncWorldEdit-Premium/wiki)

## In repo (next release)


## AsyncWorldEdit 3.x
* 3.3.12
 * Fixed plugin reload
 * Added undo size per permission group
 * Updated the injected classes to latest WorldEdit version
* 3.3.11
 * Added support for MC1.10r1 API
 * Added direct chunk commands to API
 * Disable DirectChunk commands if the native API is not known
 * Fixed fast action detecting if chunk is loaded
 * Further refactoring of inner code to support more platforms
* 3.3.10
 * Fixed detection if safe operation can be executed on async thread (should fix concurrent chunk modification in spigot 1.9.4)
 * Better conversion from chunk->position position->chunk
 * Fixed handling entities without UUIDs (mostly from schematics) in DirectChunk API
 * Fixed handling of block ID higher then 127 in DirectChunkAPI Spigot 1.9r1 and 1.9r2 adapters
 * New API without Bukkit API references
 * Rewrite of the inner works of the plugin to support different platforms
* 3.3.9
 * Added support for Spigot 1.9r2 native API (1.9.4)
* 3.3.8
 * Fixed area pickax
 * Fixed configuration system ignoring removed nodes
 * Added support for "worldedit.anyblock" permission
* 3.3.7
 * Rewrite of undo disk storage
 * Fixed typo in debug message
 * Fixed AsyncWorldEdit plugins loading
 * Changed how undo files clean is working
 * Added force remove player session on logout in config
 * Added support for WorldEdit tools
 * Added support block limit in AsyncWorldEdit permission groups(*)
 * Added support disallowed blocks in AsyncWorldEdit permission groups(*)
* 3.3.6 - Undo speedup
 * New undo disk storage save
 * New undo disk storage load
* 3.3.5
 * Fixed undo disk storage not loading undo data
 * Fixed undo disk storage ignoring not saved data
 * Fixed undo wait on low memory error
 * Added undo loading message
 * Added disk undo storage clean on logout
 * Added WorldEdit block bag ignoring setBlock status (fixes bug with BlocksHub protection)
 * Added injector version detection
* 3.3.4
 * Fixed Cauldron injector detection
 * Fied regen undo data storage
* 3.3.3 - MC1.9R3 API
 * Changed how native API is supported (external libs)
 * Added support for MC1.9R3 API
 * Fixed inventory mode
* 3.3.2
 * Fixed disk undo not releasing streams from stream manager
 * Fixed total free memory calculation (use free and the amount that it can grow)
* 3.3.1
 * Fixed injector not loading when AWE is installed for the first time
 * Added stream manager to fix "to many open files" error
* 3.3.0
 * Automatic injector installer
 * Automatic bridge plugin installer (you need to enable them)
 * Memory monitoring for undo
 * Undo low memory rules
 * Undo toggle command
 * Undo disk storage
 * Version checker moved to async thread
 * Fixed physics freeze
 * Fixed chunk copy not respecting YAW/PITCH
 * Fixed chunk edit causing chest corruption
 * Code cleanup
* 3.2.3
 * Added support for WorldEdit snapshot 3409
 * Added support to disable async for brushes
 * Added support for async smooth command
 * Added minimum number of blocks to start displaying the progress bar
 * players can toggle on/off the progress bar, chat progress messages and the AWE messages
 * slightly changed the API (If you are not using the IPlayerEntry you should be ok).
 * players can slow down their block placing speed
 * new "replace & keep data command"
 * Additional filters in class scanner
 * Optimization of physics watch
 * Autoupdate no longer spams chat when AWE is updated
 * Fixed some NBT handling
* 3.2.2
 * Fixed speed calculation (NaN)
 * Fixed bukkit scheduler memory leak
 * Fixed changeset injector
 * Fixed multiple UNDO/REDO
 * Fixed player entry restore on relogin
 * Added force GC run when server is low on memory
 * Added disable undo option
 * Use global counters instead of per group counters in groups
 * Moved purge and cancel to async 
* 3.2.1
 * Fixed server timeout when adding tasks from main thread
 * Added same message display cooldown
* 3.2.0 - "API & fixes"
 * Added final version of API
 * Added hard/soft limit for free memory
 * Added hard/soft limit for block on the global queue
 * Removed the undo job limit
* 3.1.1 - "Light and Memory"
 * Fixed chunk relight command
 * Added server running out of memory detection
* 3.1.0 - Masks and BlocksHub
 * Optimization of memory usage by ChunkAPI
 * Fixed Direct Chunk API entity handling (rear warning on the console)
 * Fixed rear bug when chunk does not get set using DirectChunk API
 * Minor changes to Direct Chunk API
 * Added direct world files parsing (currently only anvil)
 * Added direct chunk replace command
 * Added mask support for direct chunk api
 * Added BlocksHub support for direct chunk api (logging and access control)
 * Added basic DirectChunk WorldEdit Extent
* 3.0.4 - Dispatcher fix
 * New algorithm for safe operation detection
 * Fixed position to chunk calculation
 * Added global queue bypass disable option
 * Added disable all perms for OPs override
 * Native API refactoring
* 3.0.3 - Fixed chunk update
 * Fixed empty chunk flush
 * Fixed nether and end chunk data handling
 * Added chunk relight command
* 3.0.2 - Fixed blocks hub integration
 * Fixed handling of fake players on access control
 * Fixed handling of fake players on log block
 * Fixed handling of fake players on progress display
 * Fixed handling of offline players on access control
 * Fixed handling of offline players on log block
 * Fixed handling of offline players on progress display
 * Updated configuration
* 3.0.1
 * Restored version checker
 * Version checker now uses Spigot API
* 3.0.0 - The initial release of the premium version of the plugin
 * Direct chunk API
 * Additional schematic commands
 * Better memory management
 * Legacy error fixes
 * Automatic configuration update
 * Changes how AWE handles queue limit