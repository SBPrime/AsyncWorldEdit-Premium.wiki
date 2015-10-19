[Back to main page](https://github.com/SBPrime/AsyncWorldEdit-Premium/wiki)

## AsyncWorldEdit 3.x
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