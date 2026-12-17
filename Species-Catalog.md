# Species Catalog

Compare the nine bundled species. Russian display names are translated here; keys and model IDs are preserved. Resolve `extends` in [Templates](Templates) and behavior references in the [library](Behavior-Library).

## chicken.yml

```yaml
name: '<white>Chicken'
extends: [farm_bird]
model: { stages: { baby: { model: chicken, scale: 0.6, duration: 2gd }, adult: { model: chicken } } }
reproduction:
  type: eggs
  cooldown: 1gd
  incubation: { days: 3, needs_warmth: true }
breeds:
  leghorn: { name: Leghorn, genes: { yield: { mean: 1.2 } } }
  orpington: { name: Orpington }
  silkie: { name: Silkie, genes: { yield: { mean: 0.7 } } }
```

## cow.yml

```yaml
name: '<white>Cow'
extends: [ungulate]
body: { type: COW }
model: { stages: { adult: { model: cow } } }
genes:
  size: { min: 0.9, max: 1.1, mutation: 0.03 }
  yield: { min: 0.5, max: 1.5, mutation: 0.05, sd: 0.1 }
breeds:
  holstein: { name: Holstein, genes: { yield: { mean: 1.3 } } }
  jersey: { name: Jersey, genes: { yield: { mean: 1.1 } } }
products:
  milk: { item: minecraft:milk_bucket, tool: minecraft:bucket, cooldown: 1gd, consume_tool: true }
```

## dog.yml

```yaml
name: '<white>Dog'
body:
  type: WOLF
  movement: ground
  remove_goals: [non_tame_random, nearest_attackable, water_avoiding_random_stroll, breed, tempt]
behavior: { extends: [worker] }
taming: [breaking]
needs:
  hunger: { decay: 3/h, diet: ['#meat'], favorite: minecraft:beef }
```

## drake.yml

```yaml
extends: [flyer]
name: Drake
body: { type: carrier, hitbox: { width: 3.0, height: 2.5 } }
model:
  stages:
    egg: { item: minecraft:dragon_egg, incubation: { days: 7, heat: lava_nearby } }
    hatchling: { model: drake_baby, scale: 0.3, duration: 10d, rideable: false }
    juvenile: { model: drake, scale: 0.6, duration: 20d, rideable: false }
    adult: { model: drake, scale: 1.0, rideable: true }
riding:
  seats: [seat#rider, seat#passenger]
skins: { available: [emerald, obsidian, frost], owner_bound: true }
cosmetic_slots: { saddle: {}, armor: {}, head: {}, decor: {} }
taming: [imprinting]
worldguard: { require_flag: manimals-fly }
```

## duck.yml

```yaml
name: '<white>Duck'
extends: [farm_bird]
model: { stages: { adult: { model: duck } } }
# Until a duck egg of a content pack exists, a duck lays the egg of the game; swimming comes with P5-01.
breeds:
  pekin: { name: Pekin, genes: { yield: { mean: 1.1 } } }
  mallard: { name: Mallard }
```

## goat.yml

```yaml
name: '<white>Goat'
extends: [ungulate]
body: { type: GOAT }
model: { stages: { adult: { model: goat } } }
genes:
  size: { min: 0.9, max: 1.1, mutation: 0.03 }
  yield: { min: 0.5, max: 1.5, mutation: 0.05, sd: 0.1 }
breeds:
  alpine: { name: Alpine, genes: { yield: { mean: 1.2 } } }
  nubian: { name: Nubian }
products:
  milk: { item: minecraft:milk_bucket, tool: minecraft:bucket, cooldown: 1gd, consume_tool: true }
```

## horse.yml

```yaml
name: '<white>Horse'
extends: [ungulate]
body: { type: HORSE }
model: { stages: { baby: { model: horse, scale: 0.6, duration: 2gd }, adult: { model: horse } } }
reproduction: { type: live, gestation: 5gd, cooldown: { female: 3gd, male: 0 } }
cosmetic_slots: { bags: {} }
taming: [breaking]
```

## pigeon.yml

```yaml
name: Pigeon
body: { type: carrier, movement: flying, hitbox: { width: 0.45, height: 0.65 } }
model:
  profile: birds/pigeon
  stages:
    adult: { model: pigeon_rock }
behavior: { extends: [dove] }
needs:
  hunger: { decay: 3/h, diet: ['#grain'] }
breeds:
  rock:
    name: Rock dove
    variants:
      blue: { weight: 8 }
      silver: { weight: 2, textures: pigeon_silver }
  fantail:
    name: Fantail
    model:
      stages:
        adult: { model: pigeon_fantail }
    roles: { ground.idle: display }
    variants:
      pearl: { weight: 4 }
      pied: { weight: 1, textures: pigeon_pied }
```

## sheep.yml

```yaml
name: '<white>Sheep'
extends: [ungulate]
body: { type: SHEEP }
model: { stages: { adult: { model: sheep } } }
genes:
  size: { min: 0.9, max: 1.1, mutation: 0.03 }
  yield: { min: 0.5, max: 1.5, mutation: 0.05, sd: 0.1 }
breeds:
  merino: { name: Merino, genes: { yield: { mean: 1.3 } } }
  suffolk: { name: Suffolk }
# A shorn sheep gives wool again after the cooldown: the wool grows back.
products:
  wool: { item: minecraft:white_wool, amount: 1..3, tool: minecraft:shears, cooldown: 3gd }
taming: [breaking]
```

---

[← Truffles](Truffles) · [Home](Home) · [Templates →](Templates)
