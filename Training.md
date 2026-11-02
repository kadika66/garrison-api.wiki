# Training

Each guard type has a skill tree. What a town's mayor buys applies to every guard of that type in the town.

## Who owns training

- **Training belongs to a player, not a town.** The mayor's trees apply to their town's guards.
- **One pool of points per player,** spendable in any tree.
- **A new mayor:** the town's guards switch to the new mayor's training. The old mayor keeps theirs. To pass training
  on, the old mayor uses `/garrison training handover <new mayor>`. It only works if the new mayor has no training of
  their own yet.
- **Sieges lock it:** while the town is under siege, its guards keep the training they have. A change waits until the
  siege ends.

**What this means in practice:**
- Only the mayor earns points, and only the mayor's training affects the town's guards. Other residents can open the menu
  but will see 0 points; anything a non-mayor buys only counts if they become a mayor later.
- A mayor who leaves for another town takes all their training with them, and the old town's guards lose it at once.
- With the default 400 XP daily cap, a town earns at most 4 points a Towny day, so the 40-point maximum takes at least
  10 days.

### Changing mayor without losing training

Order matters:
1. Make the new mayor mayor first (`/town set mayor <name>`). The guards drop to the new mayor's own training, untrained
   if they have none.
2. **Straight away**, the old mayor runs `/garrison training handover <new mayor>`.

The handover only works while the new mayor hasn't bought any training of their own. From 1.0.1, any points or XP
they earned in the meantime are simply added to what's handed over. (In 1.0.0, even a little XP blocked it: from the
moment they became mayor, any guard kill, heal or upkeep payment counted.) Running handover *before*
stepping down fails too ("You can only hand your training to the mayor of your own town"). If it's blocked, an admin can give
the new mayor points with `/garrison training points <player> add <n>` so they can re-buy the nodes.

## Opening it

`/garrison training` opens the menu: pick a type's tree, click a node to buy a rank. There are commands too:

```
/garrison training info                  your points and what you've bought
/garrison training tree <type>           open one type's tree
/garrison training buy <type> <node>
/garrison training reset                 refund every point, for the reset fee
/garrison training handover <mayor>
```

## Earning points

XP goes to the town's mayor. 100 XP is one point; a player can hold at most 40 points, enough to max about two trees and
dabble in a third.

| Source | XP |
|---|---|
| Hostile mob killed inside the town's claims | 2 |
| Elite mob (EliteMobs, if installed), anywhere | 8 |
| Corruption mob (Contested Ruins, if installed), anywhere | 10 |
| Enemy player (enemy town or nation, siege opponent, outlaw of the town) | 25 |
| Healer: each heart actually restored to a friend in combat | 1 |
| Upkeep paid in full at the new day | 5 |

A kill counts if one of the town's guards hit the victim in the 15 seconds before it died, whoever landed the final blow.

**Anti-farm rules:**
- Mobs from spawners, trial spawners, spawn eggs, breeding, commands, buckets and similar never give XP
  (`excluded-spawn-reasons`).
- The same player is worth XP to the same town once an hour.
- Healing only counts on a patient hurt in the last 10 seconds.
- A town earns at most 400 XP a Towny day (`daily-cap-per-town`).

Admins: `/garrison training points <player> <add|set> <amount>`.

## Trees

Tiers open once you've spent enough points in that tree: tier 2 at 3 points, tier 3 at 6, tier 4 at 10. Nodes marked
"or" are a choice: buying one locks the other until a reset.

**Weapon Specialist**
| Tier | Node | Ranks | Cost | Per rank |
|---|---|---|---|---|
| 1 | Toughness | 3 | 1 | +2 max health |
| 1 | Weapon Drill | 3 | 1 | +0.5 attack damage |
| 2 | Swift Step | 2 | 1 | +5% speed |
| 2 | Discipline | 2 | 1 | +0.1 knockback resistance |
| 3 | Duelist *or* Marksman | 2 | 2 | Duelist: +10% damage, and **Bloodlust**. Marksman: +2 range, tighter aim, and **Piercing**. |
| 4 | Veteran's Resolve | 1 | 3 | +20% max health, and **Field Dressing** |

**Healer**
| Tier | Node | Ranks | Cost | Per rank |
|---|---|---|---|---|
| 1 | Steady Hands | 3 | 1 | +1 health per heal |
| 1 | Robust | 2 | 1 | +2 max health |
| 2 | Wider Reach | 2 | 1 | +2 blocks heal radius, +4 blocks it'll walk to help (1.0.1+) |
| 2 | Quick Remedy | 2 | 1 | 10% shorter time between heals |
| 3 | Field Medic *or* Battle Cleric | 1 | 3 | Field Medic: **Cleanse**, and the same patient can be healed 25% sooner. Battle Cleric: fights as well as heals, +2 attack damage. |
| 4 | Mass Mend | 1 | 3 | **Mass Mend** |

**Guard Dog**
| Tier | Node | Ranks | Cost | Per rank |
|---|---|---|---|---|
| 1 | Thick Coat | 3 | 1 | +3 max health |
| 1 | Sharp Teeth | 2 | 1 | +1 attack damage |
| 2 | Fleet | 2 | 1 | +8% speed |
| 2 | Lunge | 1 | 2 | **Lunge** |
| 3 | Hamstring *or* Pack Instinct | 1 | 3 | **Hamstring** or **Pack Instinct** |
| 4 | Alpha | 1 | 3 | +25% max health, +0.3 knockback resistance |

**Titan**
| Tier | Node | Ranks | Cost | Per rank |
|---|---|---|---|---|
| 1 | Iron Plating | 3 | 1 | +10 max health |
| 1 | Heavy Fists | 2 | 1 | +2 attack damage |
| 2 | Rooted | 2 | 1 | +0.25 knockback resistance |
| 2 | Bulwark | 2 | 1 | +2 armour |
| 3 | Earthshaker *or* Warden | 1 | 3 | **Earthshaker** or **Warden** |
| 4 | Juggernaut | 1 | 3 | +20% max health, +10% attack damage |

## Traits

| Trait | Does |
|---|---|
| Bloodlust | after a kill, Strength I for 5 seconds |
| Piercing | arrows go through one extra target |
| Field Dressing | heals 1 health every 3 seconds while it has no target and hasn't been hurt for 5 seconds |
| Cleanse | each heal also removes Poison, Wither and Slowness |
| Mass Mend | every 3rd heal also heals friends within 4 blocks of the patient for half |
| Lunge | leaps at targets 3 to 8 blocks away (every 4 seconds at most) |
| Hamstring | bites give Slowness I for 2 seconds |
| Pack Instinct | +10% damage for each other guard dog of the town within 8 blocks, up to +30% |
| Earthshaker | in a fight, every 10 seconds slams the ground, knocking enemies within 4 blocks up |
| Warden | the town's guards within 6 blocks take 10% less damage |

The numbers are under `traits:` in `training.yml`.

## Upkeep

Each point spent in a type's tree raises that type's upkeep by 2% (`upkeep-percent-per-point`). A Weapon Specialist
with 10 points in its tree costs 12 a day instead of 10. The buy prompt and `/garrison list` show the trained price; `/garrison types` shows the base price.

## Reset

`/garrison training reset` (or the menu's reset button) refunds every point in every tree, for 1000 from the town bank
(`reset-fee`). Only the mayor can reset, and not while the town is under siege or the bank can't pay.

## Stars

Guards earn a star after their name at 5, 15, 35, 70 and 120 kills of their own (enemy players and hostile mobs, not
mobs from the excluded spawn reasons). Stars reset when the guard dies. Put `{stars}` in `name-format` to place them;
otherwise they go at the end of the name. Change or turn them off under `stars:` in `training.yml`.

## Making your own trees

Every tree is in `training.yml`, and `/garrison reload` picks up changes. Changing a node's cost re-prices what players
already bought; removing a node refunds it. The console warns about mistakes: tiers that can never open, choices that
point at missing nodes, trees that can't be finished, mistyped trait names.

```yaml
trees:
  specialist:
    toughness:
      name: 'Toughness'
      tier: 1
      ranks: 3
      cost: 1
      effects:
        - { stat: max_health, add: 2 }
```

| Effect | |
|---|---|
| `stat` | a mob attribute (`max_health`, `attack_damage`, `movement_speed`, `knockback_resistance`, `armor`), with `add` (flat) or `multiply` (+0.1 = +10%), per rank |
| `setting` | one of these garrison.yml settings, for this town's guards of this type: `ranged.range`, `ranged.spread`, `ranged.bow.damage`, `ranged.crossbow.damage`, `ranged.bow.interval-ticks`, `ranged.crossbow.interval-ticks`, `healer.radius`, `healer.respond-radius` (1.0.1+), `healer.amount`, `healer.interval-seconds`, `healer.per-target-cooldown-seconds`, `healer.heal-players`, `healer.heal-players-in-battle`, `healer.fights` |
| `unlock` | a trait: `specialist:bloodlust`, `specialist:piercing`, `garrison:field-dressing`, `healer:cleanse`, `healer:mass-mend`, `guard_dog:lunge`, `guard_dog:hamstring`, `guard_dog:pack`, `titan:slam`, `titan:ward`, or an addon's |

Other node keys: `description` (shown in the menu), `excludes: [other-node]` (a choice).
