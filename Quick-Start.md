# Quick start

Use a test pen in a loaded area. Bring grain, a barrel and a water cauldron. Have the `chicken` model available for the visual check.

```text
/ma validate chicken
/ma preview chicken
/ma spawn chicken leghorn
```

The first two commands read pending files. Spawn uses **live** content. If you have edited a file, check the preview and run `/ma reload` before spawning. A queued spawn is not confirmation: point at the animal within ten blocks and run `/ma inspect`.

## Follow one decision

1. Place the barrel and water cauldron after enabling the plugin. Put food matching `#grain` or `#seeds` in the barrel. Compare [tag definitions](Tag-Library) if the bird ignores it.
2. Use `/ma debug tag` while targeting it. Look for its region paths and scores. A full animal need not choose food. Compare `/ma behavior graph chicken` with [farm bird behavior](Behavior-Library).
3. Shift-right-click with an empty hand to open the [card](Card). Inspect the needs, then offer a suitable item by hand. Check [feeding rules](Feeding) before assuming a missing station.
4. Toggle `/ma debug tag` again. To observe eggs, configure a [nest](Stations) or check the ground. Egg production and [fertile eggs](Reproduction) are different systems.

From the console use `/ma spawn chicken --at world,10,70,10` with a safe position in your loaded world. Use the actual entity UUID for inspection, not a player's `/animals` list number.

---

[← Installation](Installation) · [Home](Home) · [Your first species →](First-Species)
