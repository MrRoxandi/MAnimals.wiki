# Tag Library

Use these names with [Tags](Tags). Compare the diet of a farm bird with the actual item groups before changing its hunger settings.

## diet.yml

```yaml
# Rations: a species writes `diet: [#grain, #seeds]`, and an item belongs to the ration through the item tags of
# `tags/items.yml` (a bare name) or directly (`provider:id`). `#name` is another ration of this file.

grain:
  - grain

seeds:
  - seeds

meat:
  - meat

fish:
  - fish

nectar:
  - nectar

herbivore:
  - grain
  - seeds

carnivore:
  - meat
  - fish
```

## entities.yml

```yaml
# Entity tags: `near(#predator, r)` and `sense{tag=#predator}` find the types of a tag. `#name` is another tag of
# this file; a type is written `minecraft:wolf` or `wolf`.

predator:
  - minecraft:wolf
  - minecraft:fox
  - minecraft:polar_bear

livestock:
  - minecraft:cow
  - minecraft:sheep
  - minecraft:pig
  - minecraft:chicken
  - minecraft:rabbit

farm_bird:
  - minecraft:chicken
```

## items.yml

```yaml
# Item tags of the content: `#name` is another tag of this file, `provider:id` an item of any installed plugin.
# The rations of `tags/diet.yml` and `holding(#tag)` of a behavior name these tags.

grain:
  - minecraft:wheat
  - minecraft:hay_block

seeds:
  - minecraft:wheat_seeds
  - minecraft:melon_seeds
  - minecraft:pumpkin_seeds
  - minecraft:beetroot_seeds

meat:
  - minecraft:beef
  - minecraft:porkchop
  - minecraft:chicken
  - minecraft:mutton
  - minecraft:rabbit

fish:
  - minecraft:cod
  - minecraft:salmon
  - minecraft:tropical_fish
  - minecraft:pufferfish

nectar:
  - minecraft:honey_bottle
  - minecraft:sweet_berries

# What a person carries to a station or a stall.
tools:
  - minecraft:shears
  - minecraft:bucket
  - minecraft:brush
  - minecraft:lead
```

---

[← Pigeon Profile](Pigeon-Profile) · [Home](Home) · [Presets →](Presets)
