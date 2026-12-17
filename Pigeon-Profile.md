# Pigeon Profile

Compare `birds/pigeon` with the pigeon breeds in the [catalog](Species-Catalog) and `dove` in the [behavior library](Behavior-Library). See [Models](Models) for clip and marker rules.

## birds/pigeon.yml

```yaml
contexts:
  ground:
    idle: rest
    walk: strut
    run: strut
    launch: launch
    eat: peck
    sleep: roost
  air:
    idle: flap
    move: flap
    ascend: climb
    descend: glide
    glide: glide
speeds: { ground.walk: 1.8 }
idle_variants: [preen]
transitions:
  default: { blend: 3t }
  '* -> ground.launch': { interrupt: true, blend: 1t }
  air -> ground: { animation: land, duration: 8t, blend_in: 2t, blend_out: 3t }
layers:
  head_turn:
    clip: scan
    priority: 2
    enabled_in: [ground.idle, ground.walk]
    bones: [head]
markers:
  launch:
    4t: { event: liftoff, sound: minecraft:entity.parrot.fly }
  peck:
    6t: { event: contact }
```

---

[← Behavior Library](Behavior-Library) · [Home](Home) · [Tag Library →](Tag-Library)
