# MAnimals

MAnimals gives each animal a persistent identity, needs, genes and a behavior of its own. Paper handles the body, BetterModel draws it, and YAML connects the two. A chicken can look for grain, rest in a coop and leave eggs in a nest. A pigeon can change its idle pose with its breed and switch animation as it takes flight.

**First public release planned: 0.1.0.** This guide describes the development build. API 1.0.0 is a candidate. Use Paper; Folia support is unverified.

## Where to start

| I want to… | Start here | Then try |
|---|---|---|
| See my first animal | [Installation](Installation) | [Spawn and inspect a chicken](Quick-Start) |
| Make a breed or species | [First species](First-Species) | [Compare bundled definitions](Species-Catalog) |
| Set up a working farm | [Farm](Farm) | [Stations](Stations) and [product quality](Products) |
| Raise a healthy bloodline | [Health](Health) | [Genetics](Genetics) and [breeding](Reproduction) |
| Give players pets | [Trust](Taming) | [Access](Ownership), [orders](Pet-Commands) and [storage](Storage) |
| Run a roleplay stable | [Riding](Riding) | [Professions](Workers) and [passports](Roleplay) |
| Animate a custom animal | [Models](Models) | [Pigeon profile](Pigeon-Profile) and [behavior](Behavior) |
| Delegate administration | [Permissions](Permissions) | [Commands](Commands) and [diagnostics](Diagnostics) |
| Connect another plugin | [Integrations](Integrations) | [Add-on development](Addon-Development) |

## How the pieces fit

Templates supply shared settings. A species chooses a body, stages, behaviors and optional breeds. The selected breed and individual genes make two animals of the same species different. An animal's current state is separate from the files defining its species: reloading a definition is not a way to restore an earlier animal.

Examples use paths relative to `plugins/MAnimals/` unless a different root is given. Reference pages show bundled content, not a list of files you must install manually.

## All guides

**MAnimals**

- [Home](Home)
- [Installation](Installation)
- [Quick start](Quick-Start)
- [Your first species](First-Species)

**Content**

- [config.yml](Configuration)
- [Content packs](Packs)
- [Species and breeds](Species)
- [Curves](Curves)
- [Item and entity tags, and the item providers](Tags)
- [Needs and realism presets](Needs)
- [Localization and placeholders](Localization)

**Behavior and visuals**

- [Behavior](Behavior)
- [Models](Models)
- [Cosmetics](Cosmetics)
- [Skins](Skins)
- [Animal card and nameplate](Card)

**Life on the farm**

- [The farm](Farm)
- [Feeding](Feeding)
- [Stations](Stations)
- [Products](Products)
- [Animal health](Health)
- [Genetics and traits](Genetics)
- [Breeding and incubation](Reproduction)
- [Death and drops](Death)

**Players and animals**

- [Taming and trust](Taming)
- [Owners, access and limits](Ownership)
- [Commands to a tame animal](Pet-Commands)
- [Keeping an animal in an item](Storage)
- [Riding](Riding)
- [Professions, pack animals and working dogs](Workers)
- [Animal memory, gestures and scars](Roleplay)

**Operating**

- [Commands](Commands)
- [Permissions](Permissions)
- [Integrations](Integrations)
- [WorldGuard](WorldGuard)
- [Crops: the CustomCrops bridge](Crops)
- [Seasons](Seasons)
- [Backups, upgrades and recovery](Backups)
- [Performance and scheduling](Region-Scheduling)
- [Diagnostics](Diagnostics)
- [FAQ](FAQ)

**Development**

- [Add-on development](Addon-Development)
- [API services](API-Services)
- [API events](API-Events)
- [Truffles](Truffles)

**Reference**

- [Species Catalog](Species-Catalog)
- [Templates](Templates)
- [Behavior Library](Behavior-Library)
- [Pigeon Profile](Pigeon-Profile)
- [Tag Library](Tag-Library)
- [Presets](Presets)
- [Menus](Menus)
- [Worked Examples](Worked-Examples)

---

[← Worked Examples](Worked-Examples) · [Home](Home) · [Installation →](Installation)
