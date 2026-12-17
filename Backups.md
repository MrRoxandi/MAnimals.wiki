# Backups, upgrades and recovery

## Before changing a server

1. Record plugin versions, pack order, database settings and one known animal's owner, position and genes. Note any animals held in items.
2. Stop the server cleanly. Save the worlds and player inventories together with the MAnimals directory, models, content packs and database. For external SQL take a consistent database backup; copying the plugin folder does not include that database.
3. Restore the set to an isolated test server with its own database. Check that the copy cannot connect to production. Keep the old binaries available.
4. Start the copy and check startup migrations, `/ma pack list`, `/ma validate` and `/ma preview`. Compare `/animals` with the recorded owner and inspect a loaded animal. Test one stored saddle on the copy, restart and verify that the animal appears once.

## Which recovery path?

| Incident | Response |
|---|---|
| Bad YAML edit | Restore just the edited file, validate and reload. A failed compilation keeps the previous live revision. |
| Automatic config migration | Compare the original in `.backup/` with the migrated file. An older version may migrate again on reload. |
| SQL endpoint change | Stop, transfer data using the database's tools, update `db` and restart. Changing the endpoint alone does not copy animals. |
| Interrupted item release | Restore connectivity and the original world, then retry with the item. See [Storage](Storage). |
| Full rollback | Stop writes. Restore matching worlds, inventories, database, content and binaries as a set. Avoid mixing a newer token table with older inventories. |

The flush interval limits how often loaded data is saved; it is not a backup policy. See [configuration](Configuration) and [scheduling](Region-Scheduling).

---

[← Seasons](Seasons) · [Home](Home) · [Performance and scheduling →](Region-Scheduling)
