1. All database scripts should be incremental. Database should be fully created on the new (secondary) node or on the new contributor's machine.
2. On the startup all scripts that wasn't executed on this machine will be executed.
3. On the startup [Sync Enums](https://github.com/rockmanck/lifebook/wiki/Sync-Enums)