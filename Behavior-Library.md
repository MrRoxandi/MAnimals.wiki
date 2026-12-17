# Behavior Library

Read [Behavior](Behavior) for syntax. Follow `extends` before copying a state; inherited regions and shared parameters matter. Paths are relative to `behaviors/`.

## base/animal.yml

```yaml
# The shared automaton of every animal: the regions mood, activity and posture.
# Feelings are raised by `triggers` with the `emotion` mechanic; the mood region follows the leading one.
id: base/animal
abstract: true
regions:
  activity:
    initial: idle
    states:
      idle:
        animation: idle
      seek_food:
        animation: walk
        goal: eat{r=8}
        after: 10s -> ^idle
      seek_water:
        animation: walk
        goal: use_station{type=water, r=16}
        after: 20s -> ^idle
        transitions:
          - on: goal_done -> ^idle
          - on: goal_failed -> ^idle
      sleep:
        animation: sleep
        after: 2m..4m -> ^idle
      wander:
        animation: walk
        goal: wander
        after: 5s..15s -> ^idle
      flee:
        animation: run
        after: 8s -> ^idle
  mood:
    initial: calm
    states:
      calm: {}
      alert: {}
      fear: {}
      panic: {}
      excitement: {}
  posture:
    initial: stand
    states:
      stand: {}
      lie: {}
    transitions:
      - when: activity in ["rest", "sleep"] -> lie
      - when: '!(activity in ["rest", "sleep"]) -> stand'
triggers:
  - on: damaged
    if: '!ridden'
    do:
      - emotion{type=fear, add=0.6}
  - on: sense{tag=#predator, r=10}
    do:
      - emotion{type=alert, add=0.4}
  - on: sound{type=thunder}
    if: bravery < 0.3
    do:
      - emotion{type=fear, add=0.5}
  - on: petted
    do:
      - emotion{type=excitement, add=0.5}
  # the favourite food is a joy of its own.
  - on: fed{favorite=true}
    do:
      - emotion{type=excitement, add=0.5}
```

## dove.yml

```yaml
id: dove
abstract: true
extends: [roam]
regions:
  activity:
    interrupts:
      - on: damaged -> ^launch
        priority: 80
      - on: sense{tag=#predator, r=10} -> ^launch
        priority: 75
    states:
      seek_food:
        animation: walk
        goal: eat{r=8, bite=ground.eat, contact=6}
        transitions:
          - on: goal_done -> ^idle
          - on: goal_failed -> ^idle
      launch:
        animation: launch
        goal: stop
        transitions:
          - on: marker{name=liftoff} -> ^flee
        after: 10t -> ^flee
      flee:
        on_enter:
          - jump{power=0.55}
        goal: flee{r=12, speed=1.6, height=3}
        after: 3s -> ^idle
```

## farm_bird.yml

```yaml
# What a farm bird does beyond grazing: it takes a dust bath on bare ground, sits in a nest and roosts in a coop at
# night; without a nest or a coop the step is given up and the bird goes on (the cooldown keeps it from trying again
# at once). A bird that lays an egg flaps and clucks. Sitting also warms nearby fertile eggs of the same species.
id: farm_bird
abstract: true
params:
  dust_base: 0.28
  dust_on: [dirt, coarse_dirt, sand, podzol]
  dust_time: 10s..20s
  dust_cooldown: 5m
  brood_base: 0.26
  brood_time: 40s..80s
  brood_cooldown: 5m
  roost_base: 1.1
  roost_time: 2m..4m
regions:
  activity:
    states:
      idle:
        choose:
          options+:
            - dust_bath: ${dust_base} ?!night & block_below in ${dust_on}
            - brood: ${brood_base} ?!night
            - roost: ${roost_base} ?night & need(energy) > 0.6
      dust_bath:
        animation: lie_idle
        cooldown: ${dust_cooldown}
        on_enter:
          - particles{p=cloud, count=6}
        after: ${dust_time} -> ^idle
      brood:
        cooldown: ${brood_cooldown}
        initial: to_nest
        states:
          to_nest:
            animation: walk
            goal: use_station{type=nest, r=16}
            transitions:
              - on: goal_done -> sit
              - on: goal_failed -> ^idle
            after: 20s -> ^idle
          sit:
            animation: sit
            after: ${brood_time} -> ^idle
      roost:
        initial: to_roost
        states:
          to_roost:
            animation: walk
            goal: use_station{type=coop, r=16}
            transitions:
              - on: goal_done -> perch
              - on: goal_failed -> ^sleep
            after: 30s -> ^sleep
          perch:
            animation: sleep
            after: ${roost_time} -> ^idle
    interrupts:
      - on: signal:panic -> ^flee
        priority: 100
triggers:
  - on: product{product=egg}
    do:
      - animation{name=lay_egg}
      - sound{s=entity.chicken.egg}
```

## flyer.yml

```yaml
id: flyer
abstract: true
regions:
  activity:
    states:
      follow_owner:
        animation: fly
        goal: follow{target=owner}
      go_home:
        animation: fly
        goal: move_to{target=home}
```

## grazer.yml

```yaml
# Grazers eat the grass around them, walk, rest and chew the cud. A mouthful turns the grass into the ground under it
# and feeds by its quality; the bases of the choices are close on purpose, so an idle animal grazes, walks, rests and
# follows its herd in turn.
id: grazer
extends: [base/animal]
params:
  graze_on: [grass_block]
  graze_to: dirt
  graze_base: 0.3
  graze_time: 20s..40s
  chew_time: 20s..40s
  wander_base: 0.15
  rest_base: 0.25
  # Below graze and wander: a herd member stands still while it follows, so a high base keeps it there for good.
  follow_base: 0.2
regions:
  activity:
    states:
      idle:
        animation: idle
        choose:
          inertia: 0.15
          noise: 0.05
          options:
            - graze: ${graze_base} + need(hunger) * 1.2 ?block_below in ${graze_on}
            - seek_food: need(hunger) ?!(block_below in ${graze_on})
            - seek_water: need(thirst) * 1.3
            - rest: ${rest_base} + state_time / 60s ?mood=calm
            - sleep: 1.0 ?night & need(energy) > 0.6 & sheltered
            - wander: ${wander_base} + 0.2 * curiosity
            - follow: ${follow_base} * sociability ?near(#herd, 16)
      graze:
        goal: graze{blocks=${graze_on}, to=${graze_to}}
        animation: graze
        after: ${graze_time} -> ^idle
        transitions:
          - on: goal_failed -> seek_food
      flee:
        after: 8s -> ^rest
      rest:
        posture: lie
        enter_anim: lie_down
        exit_anim: stand_up
        # No history: every rest starts with chewing and grows from its own state_time.
        initial: chew
        states:
          chew:
            animation: chew
            after: ${chew_time} -> doze
          doze:
            animation: lie_idle
            max_time: 3m
        transitions:
          - after: 2m..4m -> ^idle
    interrupts:
      - on: signal:panic -> ^flee
        priority: 100
      - when: mood=alert -> ^idle ?activity in ['rest', 'sleep']
```

## herd.yml

```yaml
# A herd member follows the elected adult and reacts to a shared threat.
id: herd
abstract: true
params: { flee_speed: 1.6 }
regions:
  activity:
    states:
      flee:
        goal: flee{speed=${flee_speed}}
      follow:
        animation: walk
        goal: follow{target=leader}
        after: 30s..60s -> ^idle
        transitions:
          - on: goal_failed -> ^idle
      defend:
        animation: run
        goal: hunt{target=threat, speed=1.6, r=32}
        after: 8s -> ^idle
        transitions:
          - on: goal_done -> ^idle
          - on: goal_failed -> ^idle
    interrupts:
      - on: danger{defend=true} -> ^defend
        priority: 95
      - on: danger -> ^flee
        priority: 90
      - on: signal{name=danger, defend=true} -> ^defend
        priority: 95
      - on: signal:danger -> ^flee
        priority: 90
```

## mount.yml

```yaml
# What a ridden animal does: the activity goes to `ridden` when a rider sits down (the `mount` event of the riding
# module) and back to idle when the rider leaves. Wild animals never get these events.
id: mount
abstract: true
regions:
  activity:
    states:
      ridden:
        animation: ride_idle
        blocks: [rest, graze]
        transitions:
          - when: mood=panic -> ^buck
      buck:
        blocks: [rest, graze]
        on_enter:
          - throw_rider{chance=50%}
        transitions:
          - when: '!(mood=panic) -> ^ridden'
    transitions:
      - on: mount -> ridden
      - on: dismount -> ^idle
```

## pet.yml

```yaml
# What an owned animal does for its owner: it follows, stays, sits, goes home and guards on a command (`command{name}`
# of /animals command, which the trust of the animal allows), and it is glad when its owner comes online or pets it.
# A wild animal never gets these events, so the template changes nothing for it.
id: pet
abstract: true
params: { follow_speed: 1.2 }
regions:
  activity:
    states:
      follow_owner:
        animation: walk
        goal: follow{target=owner, speed=${follow_speed}}
      stay:
        animation: idle
        goal: stop
      sit:
        animation: sit
        goal: stop
      go_home:
        animation: walk
        goal: move_to{target=home}
        transitions:
          - on: goal_done -> stay
          - on: goal_failed -> ^idle
      guard:
        animation: idle
        goal: stop
    interrupts:
      - on: command{name=follow} -> ^follow_owner
        priority: 80
      - on: command{name=stay} -> ^stay
        priority: 80
      - on: command{name=sit} -> ^sit
        priority: 80
      - on: command{name=home} -> ^go_home
        priority: 80
      - on: command{name=guard} -> ^guard
        priority: 80
  mood:
    transitions:
      - on: owner_join -> excitement
```

## predator.yml

```yaml
id: predator
abstract: true
extends: [roam]
params: { hunt_radius: 16, dash_speed: 1.8 }
regions:
  activity:
    states:
      idle:
        transitions:
          - when: need(hunger) > 0.5 & near(#prey, ${hunt_radius}) -> stalk
      stalk:
        animation: walk
        goal: follow{target=prey, distance=4, r=${hunt_radius}}
        after: 2s -> dash
        transitions:
          - on: goal_failed -> ^idle
      dash:
        animation: run
        goal: hunt{speed=${dash_speed}, r=${hunt_radius}}
        after: 8s -> ^idle
        transitions:
          - on: goal_done -> ^idle
          - on: goal_failed -> ^idle
```

## prey.yml

```yaml
# Prey runs from whoever hurts it. The fear comes from the triggers of base/animal.
id: prey
abstract: true
regions:
  activity:
    interrupts:
      - on: damaged -> ^flee
        priority: 80
```

## roam.yml

```yaml
id: roam
abstract: true
extends: [base/animal]
regions:
  activity:
    states:
      idle:
        animation: idle
        choose:
          options:
            - seek_food: need(hunger)
            - seek_water: need(thirst)
            - sleep: 1.0 ?night & need(energy) > 0.6
            - wander: 0.15 + 0.2 * curiosity
            - flee: 2.0 ?mood=fear
```

## sick.yml

```yaml
id: sick
abstract: true
regions:
  activity:
    states:
      sick:
        initial: limp
        states:
          limp:
            animation: limp
            after: 10s -> lie
          lie:
            animation: lie_idle
            after: 30s -> limp
        transitions:
          - on: signal:cured -> idle
    interrupts:
      - on: signal:sick -> ^sick
        priority: 50
```

## swimmer.yml

```yaml
id: swimmer
abstract: true
regions:
  activity:
    states:
      follow_owner:
        animation: swim
        goal: follow{target=owner}
      go_home:
        animation: swim
        goal: move_to{target=home}
```

## worker.yml

```yaml
id: worker
abstract: true
extends: [roam, pet]
regions:
  activity:
    states:
      follow_owner:
        after: 1t -> ^gather
      gather:
        animation: walk
        goal: follow{target=owner, speed=${follow_speed}}
      guard:
        after: 1t -> ^watch
      watch:
        animation: idle
        goal: stop
```

---

[← Templates](Templates) · [Home](Home) · [Pigeon Profile →](Pigeon-Profile)
