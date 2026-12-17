# Your first species

Create `species/farm/hen.yml` under the plugin folder. This small example borrows the bundled farm bird's body, diet, egg product and five behavior templates. It reuses the `chicken` model; install that asset first.

```yaml
config-version: 2
name: Meadow hen
extends: [farm_bird]
params: { egg_item: minecraft:egg, egg_every: 2gd }
model:
  stages:
    adult: { model: chicken }
breeds:
  meadow:
    name: Meadow
    genes: { yield: { mean: 1.2 } }
```

```text
/ma validate farm/hen
/ma preview farm/hen
/ma reload
/ma spawn farm/hen meadow
/ma inspect --source genes.yield
```

Expect a ground bird with an adult stage. The breed shifts the mean, not the exact value of each individual's gene. `2gd` changes the product interval, not incubation. Compare [farm_bird](Templates) with [chicken](Species-Catalog) before adding a baby stage and reproduction.

## A safe editing loop

Run `/ma schema export` and associate the species schema with your file. Use `/ma docs export` for the names registered on this server. Change one parameter at a time, validate, then preview. A `=` in preview means the ID already exists, not that every value is identical. If a change fails, inspect the first file and line in the diagnostics before reloading. Keep the definition available while animals of that species exist.

---

[← Quick start](Quick-Start) · [Home](Home) · [config.yml →](Configuration)
