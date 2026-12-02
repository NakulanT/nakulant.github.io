---
title: 'Lineage: an evolving 2D world with a from-scratch PPO brain per species'
description: 'Three species eat, hunt and breed in a Kotlin world, each run by one shared PPO brain written from scratch that keeps learning while the world runs.'
pubDate: '2026-12-02'
heroImage: '../../assets/lineage-logo.png'
---

Lineage is a small 2D world with three creature species in it. They eat, hunt, breed and die, and nobody controls them. Each species is driven by one reinforcement-learning brain that starts from random weights and keeps training while the world runs. Their bodies evolve too: every baby inherits six genes from its parents, with small random changes.

The same Kotlin simulation runs on a laptop and on an Android phone. The code is at [github.com/NakulanT/lineage](https://github.com/NakulanT/lineage).

## Why I built it

I wanted a world I could leave running and come back to, on an old phone kept on a charger. The first version drove the creatures with hand-written instincts and only evolved their bodies. It worked, but the behaviour was mine, not theirs. So the main goal became reinforcement learning: the creatures should work out what to do from what happens to them.

## What you see

A plain dark map of 128 by 128 cells and three species drawn as small animals:

- **Alpha, the Hammerhorn:** big, slow, amber. The only hunter. It eats meat, and plants when there is nothing to hunt.
- **Beta, the Trunkling:** medium, violet, eats plants.
- **Gamma, the Puffkin:** a small sky-blue ball of fluff, fast and fragile, eats plants.

They differ in numbers, not abilities. Alpha moves at 1.8 cells per second, has 200 health and sees 10 cells in a narrow 70° cone. Gamma moves at 3.3, has 50 health, sees 6 cells in a 190° cone and has litters of 2 to 4.

Each species has circular shelters in its own colour. A creature heals in its own shelter; a stranger can walk in but loses 3% of its max health every step. Plants regrow where they were eaten, and every death leaves meat. A world starts with 5 Alpha, 20 Beta and 100 Gamma. Click a creature to see its sight cone, hearing ring, footprints and stats, including its brain's last choice.

## How a creature works

The brain decides *what* to do. The body knows *how*: walking, eating and biting are ordinary code. That split keeps the learning problem small.

**Senses.** Every 6 steps (0.6 seconds at normal speed), each creature reads 26 numbers between 0 and 1: its own energy, health and age; whether it is an adult, female, a baby, waiting to breed, in its shelter or just hurt; and whether it senses a plant, meat, a predator, prey, a mate, its shelter or its mother, and how close each is. A few more cover things like a nearby foreign shelter.

**Choices.** Nine: explore, eat plant, eat meat, hunt, flee, shelter, mate, follow mother, rest. Choices that make no sense right now are masked out, so a creature can't pick "eat plant" with no ripe plant in range, and only Alpha ever gets "hunt".

**Reward.** Added up between two decisions:

| Event | Reward |
|---|---|
| Alive at a decision | +0.01 |
| Energy change | + change / max energy |
| Health change | + change / max health |
| Each baby born | +2 for the mother, +1 for the father |
| Killed, starved, or died in a foreign shelter | −3 |
| Died of old age | 0 |

Each baby also costs the mother 33% of her max energy, which lands in her energy term, so the +2 has to outweigh it.

## PPO from scratch

Each species has one brain: a policy network (26 → 32 → 32 → 9, tanh) and a value network (26 → 32 → 32 → 1), 4,170 numbers per species. Every creature of a species uses the same weights and every creature's experience trains them, so "Beta learns" means the shared Beta brain gets better.

I wrote the networks, backpropagation, Adam and PPO by hand, about 500 lines of Kotlin with nothing beyond the standard library. The reason is the target: the brain has to train on a phone, all day, in the same process as the world, and networks this small are cheap to run by hand.

```text
every 6 steps, per creature (staggered):

  26 senses + mask of allowed choices
        |
        v
  species brain --- policy: masked softmax, sample 1 of 9
        |       \-- value:  how good is this moment?
        v
  body carries out the choice
        |
        v
  next decision: reward since the last one closes the previous transition
        |
        v
  2,048 finished decisions in this species' buffer?  -- yes -->  PPO update
                                                    (the world keeps running)
```

The settings are standard: GAE with γ = 0.98 and λ = 0.95, 4 passes per batch in groups of 256, Adam step size 0.0003 for the policy and 0.0009 for the value network, clip 0.2, entropy bonus 0.01, gradient norm capped at 0.5.

Textbook PPO steps a fixed set of environments in lockstep. Here the environments are creatures that are born and die at any moment, so most of the code is bookkeeping:

- A decision is finished when the same creature makes its next one (which supplies the reward and next value) or dies.
- Each transition stores the index of that creature's next one, so GAE runs backwards along each life inside one shared, interleaved buffer.
- Pending decisions are matched by array slot and the creature's unique id, so a newborn that reuses a dead creature's slot doesn't inherit its unfinished decision.
- Decisions still open at update time carry over to the next batch.

Two unit tests keep this honest. One checks backpropagation against a numerical gradient. The other gives PPO a task where one choice always pays and checks that it picks it more than 300 times in the last 500. Each update writes average reward, losses, entropy, approximate KL and clip fraction to `training.csv`.

## Evolution and learning together

Two kinds of change run on different clocks. Learning updates a species' brain every 2,048 decisions. Evolution changes bodies one generation at a time.

Each creature carries six genes, where 1.0 is the species average: speed, strength, vision, health, lifespan and fertility. A baby takes each gene from one parent at random, then adds a normal random change with a spread of 0.03, kept between 0.5 and 1.8. Strong bodies cost food:

```text
metabolism = 0.5 + 0.15·speed + 0.10·strength + 0.12·health + 0.08·vision + 0.05·lifespan
```

Selection comes from the world: who starves, who gets eaten, who breeds. A female mates only when she is adult, has at least 60% energy and is past her cooldown, and she accepts a male only if his health and strength gene, plus a little chance, beat her own pickiness. That rule is fixed, not learned.

The two loops meet in a few places:

- The brain is not inherited. A species shares one, so it has to drive whatever mix of bodies the population has right now.
- The brain never sees genes, only their effects. A body with costly genes burns energy faster, and that shows up in its reward.
- Babies are in the reward, and births are where genes get copied, so the reward points the brain at the same thing selection counts.

## Save, resume and history

The world saves itself, brains included, and the next start carries on. On Android it runs in a foreground service, so it keeps going with the screen off. History is append-only CSV: population per species every 600 steps (counts, births, deaths by cause, average genes), events such as kills and extinctions, and life records of notable creatures.

## Running it

You need a JDK 17 or newer. Nothing else: the `gradlew` script downloads Gradle by itself.

```bash
./gradlew :desktop:run          # Mac and Linux
gradlew.bat :desktop:run        # Windows
```

The first run downloads dependencies (a few minutes). The world is saved and the history is written to `~/LineageRuns/live` (on Windows: `C:\Users\<you>\LineageRuns\live`). Closing the window saves the world, and the next start carries on from it. Add `--fresh` to start a new world:

```bash
./gradlew :desktop:run --args="--fresh --seed 5"
```

For the phone you need the Android SDK (Android Studio installs it) and USB debugging on the phone:

```bash
./gradlew :android:installDebug
```

Or open the folder in Android Studio and press Run. The first start asks to stop battery limits for the app and to show a notification; allow both so the world keeps running with the screen off.

To run with no screen, and to run the tests:

```bash
./gradlew :core:run --args="--ticks 60000 --report 5000"
./gradlew :core:test
```

## What I learned

**Small numbers swing the whole world.** In the first version, with fixed instincts, a small change to Beta's plant value decided which plant eater won: Gamma at 1.1 or less, Beta at 1.25.

**Working learning is not a balanced world.** The first 60,000-step learning run, on an earlier setup, did about 3,000 updates and the policies became more decisive. The numbers were still lopsided: Beta grew to about 700, Gamma fell to single digits, and Alpha needed 4 rescues.

**I broke my own rule on purpose.** The plan said nothing appears from nowhere, but an extinct species can't learn. So a rescue rule adds 6 adults when a species hits zero, and every use is logged so it can't hide a collapse.

## What's next

- Check whether the reward is right. It is still an open question.
- Let females learn their choice of mate.
- Pass brains to babies with mutation, so brains evolve as well as bodies.
- Add bigger features one at a time, checking the numbers after each: social memory, roaming males, signals.
- Run it on the real old phone. So far the Android app has run on an emulator.

## Links

- Source code: [github.com/NakulanT/lineage](https://github.com/NakulanT/lineage)
