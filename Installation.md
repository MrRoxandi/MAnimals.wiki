# Installation

Use Java 25 and a compatible Paper build. The plugin targets Paper 1.21.4+ and 26.x; test your exact server, BetterModel and bridge versions together. The plugin descriptor does not opt into Folia.

1. Start with a stopped staging server and a backup. Install BetterModel 3.8.0 or newer and a matching **assembled** MAnimals plugin JAR in `plugins/`. API and module JARs are not server plugins. This guide assumes you already have a build; no public download is assumed.
2. Provide the `.bbmodel` files for the species you intend to use under `plugins/BetterModel/models/`. A YAML model ID does not supply the artwork. For a source example use the four `pigeon_*.bbmodel` files in `docs/models/`.
3. Install any [optional dependencies](Integrations) needed by your content before starting. Check the console for dependency or library loading failures before editing YAML.
4. Rebuild BetterModel's pack using `/bettermodel reload`, deliver it to clients and accept it on the test client. Confirm that MAnimals enabled and `/ma validate` works as an operator.
5. Try `/ma spawn pigeon rock` with those assets. Compare `/ma spawn pigeon fantail`. If the body exists but looks wrong, compare the stage model, pack version and [profile](Pigeon-Profile).

## What belongs where

| Location | Purpose |
|---|---|
| `config.yml` | Optional server settings. SQLite is the default; choose the database before creating persistent animals. |
| `species/`, `templates/`, `behaviors/`, `animations/` | Definitions, shared settings, decisions and visual profiles |
| `tags/`, `cosmetics/`, `packs/` | Shared groups, equipment and packaged content |
| `lang/`, `menus/` | Text and inventory layouts |
| `.schema/`, `docs/dsl.md` | Generated editor and registry references; regenerate after changes to installed modules |
| `.backup/` | Originals saved by migrations; not a world or database backup |

Run [Quick start](Quick-Start) before opening the server to players.

---

[← Home](Home) · [Home](Home) · [Quick start →](Quick-Start)
