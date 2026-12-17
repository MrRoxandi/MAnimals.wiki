# FAQ

## Why did validation pass but spawning still uses the old animal?

Validation does not publish. Preview the pending species, reload and inspect a newly spawned individual. Existing animals have saved genes and history.

## Does a breed require a different model?

No. Compare the yield changes in `chicken` with the model and role overrides in `pigeon` in the [catalog](Species-Catalog).

## Why does an operator succeed where a player fails?

Check `manimals.ownership.bypass`, the player's rights on that animal, any profession gate and [WorldGuard](WorldGuard). Test with a non-operator before changing defaults.

## Why is my old barrel ignored?

Place a fresh station after enabling the plugin. Reloading YAML does not rebuild the station index. Check the [station rules](Stations) and the animal's diet.

## Can I restore an animal by duplicating its saddle?

No. The item references a database token. A confirmed release invalidates copies. See [recovery](Backups).

## Can I drop the Truffles module into plugins?

No. It needs a host and a callback. See [Add-on development](Addon-Development).

## Is Folia supported?

Use Paper. Region-aware scheduling alone does not establish Folia compatibility. See [scheduling](Region-Scheduling).

---

[← Diagnostics](Diagnostics) · [Home](Home) · [Add-on development →](Addon-Development)
