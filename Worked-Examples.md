# Worked Examples

Authoring samples, not additional bundled species. Read [Packs](Packs) before using the manifest. Check external assets and referenced templates; do not overwrite live definitions with the same ID.

## cosmetics/bow.yml

```yaml
items:
  craftengine:decor:bow_red: { variant: red }
  craftengine:decor:bow_blue: { variant: blue }
slot: bows
render:
  default: { mode: attach, model: cosmetics/bow, size_from_bone: true }
variants:
  red: { texture: bow_red }
  blue: { texture: bow_blue }
animations: { run: bow_flutter }
```

## cosmetics/cart_harness.yml

```yaml
items: [craftengine:stable:cart_harness]
slot: harness
render:
  templates:
    ungulate:
      mode: composite
      pieces:
        - { mode: part, part: harness/collar }
        - { mode: attach, model: cosmetics/reins, bone: cos#head }
enables: [harness]
```

## cosmetics/saddle_leather.yml

```yaml
items: [minecraft:saddle, craftengine:stable:leather_saddle]
slot: saddle
render:
  templates:
    ungulate: { mode: part, part: saddle/leather }
  species:
    camel: { mode: part, part: saddle/camel }
    drake:
      mode: attach
      model: cosmetics/drake_saddle
      bone: cos#saddle
      fit: { offset: [0, 0.12, -0.3], rotation: [0, 0, 0], scale: 1.0 }
  default: ~
variants:
  color: { from: item_dye, tint: [strap, seat] }
hides: [mane_back]
enables: [riding]
requires: { stage: adult }
```

## curves.yml

```yaml
# Curves for curve(name, x): points [x, y] with x growing, linear in between, flat outside.
lay_by_hunger:
  - [0.0, 1.0]
  - [0.5, 0.8]
  - [1.0, 0.0]
```

## packs/dragons/pack.yml

```yaml
id: dragons
version: 1.2.0
authors: [Roxandi]
requires:
  manimals: ">=0.1"
  craftengine: "*"
  packs: { fantasy_base: ">=1.0" }
assets:
  bettermodel: models/
  craftengine: items/
priority: 10
```

## species/bee.yml

```yaml
id: bee
body: { type: BEE, movement: hover }
simulation: colony
colony:
  home: craftengine:farm:beehive
  queen: true
  max_workers: 6
  forage_radius: 24
products:
  honey: { item: craftengine:farm:honeycomb, from: home, every: 1d, scales_with: flowers_nearby }
```

## species/chicken.yml

```yaml
id: chicken
name: '<white>Chicken'
body: { type: CHICKEN, movement: ground }
model:
  stages:
    egg:   { item: craftengine:farm:chicken_egg }
    baby:  { model: chick, scale: 0.6, duration: 2d }
    adult: { model: chicken, duration: 40d }
    old:   { model: chicken_old }
  animations: { peck: eat, flap: jump, nest: lay_egg }
breeds: [leghorn, orpington, silkie]
genes:
  size:      { min: 0.85, max: 1.15, mutation: 0.03 }
  yield:     { min: 0.5,  max: 1.5,  mutation: 0.05 }
  lifespan:  { min: 30d,  max: 60d }
  color:     { alleles: [W, B, s], dominance: W > B > s }
personality: { bravery: 0.2, sociability: 0.9, docility: 0.7 }
needs:
  hunger: { decay: 4/h, diet: ['#grain', '#seeds'] }
  thirst: { decay: 3/h }
  comfort: { crowding: 6/4b, light: true }
reproduction:
  type: eggs
  clutch: 1
  incubation: { days: 3, needs_warmth: true }
  cooldown: 1d
products:
  egg:     { item: craftengine:farm:egg, every: 1d, station: nest }
  feather: { item: minecraft:feather, chance: 0.1, every: 12h }
taming: [feeding]
drops:
  diseased_mult: 0.5
  entries:
    - { item: minecraft:chicken, amount: 1..1, causes: [player, predator] }
    - { item: minecraft:feather, amount: 1..3, chance: 0.6 }
death_loot: roseloot:chicken
```

## species/drake.yml

```yaml
id: drake
body: { type: carrier, hitbox: { width: 3.0, height: 2.5 }, movement: flying }
model:
  stages:
    egg:      { item: craftengine:dragons:drake_egg, incubation: { days: 7, heat: lava_nearby } }
    hatchling: { model: drake_baby, scale: 0.3, duration: 10d }
    juvenile: { model: drake, scale: 0.6, duration: 20d, rideable: false }
    adult:    { model: drake, scale: 1.0 }
riding:
  controllers: { air: flying, ground: ground, water: swimming }
  seats: [seat#rider, seat#passenger]
  flight: { max_height: 220, stamina_drain: 2/s, glide: true, dive: true }
skins: { available: [emerald, obsidian, frost], owner_bound: true }
cosmetic_slots: { saddle: {}, armor: {}, head: {}, decor: {} }
taming: [imprinting]
abilities:
  fire_breath: { key: F, from_bone: fx#mouth, cost: 40, cooldown: 15s }
worldguard: { require_flag: manimals-fly }
```

## species/duck.yml

```yaml
extends: farm_bird
params: { egg_item: craftengine:farm:duck_egg }
model: { stages: { baby: { model: duckling, duration: 2d }, adult: { model: duck } } }
behavior: { add_templates: [swimmer] }
```

## species/horse.yml

```yaml
id: horse
body: { type: HORSE, movement: ground }
extends: [ungulate]
modules: [manimals:needs, manimals:genetics, manimals:riding, manimals:rp_trade, manimals:racing]
genes:
  speed:   { min: 0.18, max: 0.34, mutation: 0.01 }
  jump:    { min: 0.4,  max: 1.0 }
  stamina: { min: 60,   max: 140 }
  draft:   { min: 0.5,  max: 1.5 }
reproduction: { type: live, gestation: 5d, cooldown: { female: 3d, male: 0 } }
hybrids: { donkey: mule }
riding:
  controllers: { ground: ground, harness: harness, leash: leash }
  input: { gallop: SPRINT, ability_1: SWAP_HANDS }
  gaits: { walk: 0.4, trot: 0.7, gallop: 1.0 }
  requires: saddle
behavior:
  extends: [grazer, herd, prey, mount, worker]
  params:
    flee_speed: 1.9
    graze_on: [grass_block, tall_grass, craftengine:farm:hay_bale]
  override:
    activity.idle.choose.options.graze: need(hunger)
  add:
    activity.states.rear:
      animation: rear
      on_enter:
        - sound{s=entity.horse.angry} @self
        - throw_rider{chance=0.5}
      after: 1.5s -> ^flee
    mood.transitions:
      - on: sense{tag=#predator, r=10} -> alert
      - on: thunder -> panic ?bravery < 0.3
    activity.interrupts:
      - on: damaged{by=player} -> rear ?mood in [fear, anger] & !ridden

  emotions: { owner_return: excitement }
  idle_variants: [snort, paw_ground, tail_swish]
traits:
  frost_hooves: { chance: 0.02, active: false }
  dash:         { chance: 0.05, active: true, cost: 30, cooldown: 20s }
skins:
  default: by_breed
  available: [bay, black, dapple_grey, palomino, pinto]
  rare: { cremello: { gene: color=cc } }
cosmetic_slots:
  saddle:  { order: 2 }
  blanket: { order: 1 }
  armor:   {}
  bridle:  {}
  cape:    {}
  head:    { bone: cos#head@large }
  neck:    {}
  bags:    {}
  harness: {}
  bows:    { bones: [cos#ear_l, cos#ear_r, cos#tail, cos#mane], max: 3 }
  decor:   {}
max_attached: 5
taming: [breaking, feeding]
```

---

[← Menus](Menus) · [Home](Home) · [Home →](Home)
