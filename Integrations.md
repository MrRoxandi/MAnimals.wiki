# Integrations

BetterModel is required. The remaining server dependencies are optional. Restart after changing plugin JARs. Validate again with the same plugins that will be installed in production.

| Plugin | What to verify | Details |
|---|---|---|
| BetterModel | Stage filenames, animation clips, seat and accessory bones, client pack | [Models](Models) |
| CraftEngine | Resolve a custom item in a tag, then test the actual held item | [Tags](Tags) |
| CustomCrops | Put a ripe planting inside the target radius and check the behavior result | [Crops](Crops) |
| RoseLoot | Compare loot on a controlled death with the configured provider | [Death](Death) |
| MarriageMaster | Compare owner and spouse access using non-operator accounts | [Ownership](Ownership) |
| WorldGuard | Compare the same action inside and outside a flagged region | [WorldGuard](WorldGuard) |
| PlaceholderAPI | Resolve a player placeholder with a valid player context | [Localization](Localization) |
| MiniPlaceholders | Test the corresponding MiniMessage tag in a supported renderer | [Localization](Localization) |
| RealisticSeasons | Compare season-dependent conditions and need decay | [Seasons](Seasons) |

An optional dependency can still be essential to a specific pack. Read `/ma pack info <id>` and `/ma validate` before assuming that every referenced item, action or condition can resolve.

---

[← Permissions](Permissions) · [Home](Home) · [WorldGuard →](WorldGuard)
