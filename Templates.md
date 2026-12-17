# Templates

These are shared settings, not spawn IDs. Start with [your first species](First-Species) to see how parameters become product settings.

## farm_bird.yml

```yaml
# A farm bird: a small body on the ground that grazes, follows its flock, runs from a threat, lays an egg in a nest,
# takes a dust bath and roosts at night. A species sets its egg with `params`.
abstract: true
params: { egg_item: minecraft:egg, egg_every: 1gd }
body: { type: CHICKEN, movement: ground }
tags: ['#herd']
personality: { bravery: 0.2, sociability: 0.9, docility: 0.7 }
needs:
  hunger: { decay: 4/h, diet: ['#grain', '#seeds'], favorite: minecraft:melon_seeds }
  thirst: { decay: 3/h }
  energy: { decay: 3/h }
genes:
  size: { min: 0.85, max: 1.15, mutation: 0.03 }
  yield: { min: 0.5, max: 1.5, mutation: 0.05, sd: 0.1 }
products:
  egg: { item: '${egg_item}', every: '${egg_every}', station: nest }
behavior: { extends: [base/animal, herd, prey, grazer, farm_bird] }
```

## flyer.yml

```yaml
abstract: true
body: { movement: flying }
behavior: { extends: [roam, pet, mount, flyer] }
riding:
  controllers: { air: flying, ground: ground, water: swimming }
  flight: { max_height: 220, stamina_drain: 2/s, glide: true, dive: true }
```

## predator.yml

```yaml
abstract: true
body: { movement: ground }
needs:
  hunger: { decay: 3/h }
behavior: { extends: [predator] }
```

## swimmer.yml

```yaml
abstract: true
body: { movement: water }
behavior: { extends: [roam, pet, mount, swimmer] }
riding:
  controllers: { water: swimming, ground: ground }
```

## ungulate.yml

```yaml
# A hoofed grazer on the ground: it grazes in a herd and runs from a threat.
abstract: true
body: { movement: ground }
tags: ['#herd']
personality: { bravery: 0.4, sociability: 0.8, docility: 0.6 }
needs:
  hunger: { decay: 3/h, diet: ['#herbivore'], favorite: minecraft:hay_block }
  thirst: { decay: 3/h }
  energy: { decay: 3/h }
behavior: { extends: [base/animal, herd, prey, grazer, pet, mount] }
```

---

[← Species Catalog](Species-Catalog) · [Home](Home) · [Behavior Library →](Behavior-Library)
