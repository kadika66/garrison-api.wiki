# Guard Types

`/garrison types` lists the types a town can buy, with price, upkeep and health.

| Type | id | Mob | Cost | Upkeep/day | Health | Notes |
|---|---|---|---|---|---|---|
| Weapon Specialist | `specialist` | Zombie | 500 | 10 | 30 | Armour plus one weapon: a sword, axe, mace, trident or spear to fight up close, or a bow or crossbow to shoot. Comes with chainmail and an iron sword. |
| Healer | `healer` | Husk | 700 | 14 | 26 | Heals the most hurt friend within 8 blocks: 2 hearts every 3 seconds. Doesn't fight by default. Wears armour. |
| Guard Dog | `guard_dog` | Wolf | 600 | 10 | 30 | Fast, hits hard (6 damage). Wears wolf armour dyed in the town's map colour. |
| Titan | `titan` | Iron Golem | 1500 | 25 | 120 | A tank. No gear. |

Every guard:
- never burns in daylight, never turns into another mob, and never drops loot or XP;
- can't be tamed, bred, fed, leashed or renamed;
- shows the town and type above its head (`name-format`), plus a star for each kill milestone
  ([Training](Training#stars)).

## The Healer

Heals guards of its own and allied towns, and members of its town, nation and allies, whoever is most hurt. It
searches 8 blocks out horizontally and 4 up and down (`healer.radius`). A friend it healed can't be healed again by any
healer for 4 seconds, so stacking healers doesn't make anyone unkillable. Players are healed too (`heal-players`).
Set `healer.fights: true` to let healers fight as well; the Battle Cleric training node does this for one town.

**Going to help (1.0.1+):** when nobody in reach needs healing but a friend within 20 blocks does
(`healer.respond-radius`), the healer walks over, friends in a fight first, heals them and goes back to its post. It
never goes further from its post than guards chase (32 blocks), and doesn't wander while following or holding. Players
only count while they're in a fight. Set `respond-radius: 0` to keep healers in place; the Wider Reach training node
raises it.

## Making your own type

Add an entry under `types:` in `garrison.yml`. Any key you leave out uses the built-in fallback, never another type's
value.

```yaml
types:
  archer:
    display: 'Archer'
    entity: SKELETON
    behaviour: fighter
    cost: 650
    upkeep: 12
    health: 24
    damage: 0
    speed-multiplier: 1.0
    gear-slots: [HEAD, CHEST, LEGS, FEET, RANGED]
    issued:
      HEAD: CHAINMAIL_HELMET
      RANGED: BOW
```

| Key | What it does | Fallback |
|---|---|---|
| `display` | the name players see | the id |
| `entity` | any mob: ZOMBIE, HUSK, SKELETON, WOLF, IRON_GOLEM... | ZOMBIE |
| `behaviour` | `fighter` (fights with what it holds; shoots if it holds a bow or crossbow) or `healer`. Addons add more. | fighter |
| `cost` | paid from the town bank when bought | 500 |
| `upkeep` | paid every Towny new day | 0 |
| `health` | max health, up to 1024 | 20 |
| `damage` | base attack damage; 0 = the mob's normal damage. A held weapon adds its own. | 0 |
| `speed-multiplier` | 1.0 = the mob's normal speed | 1.0 |
| `gear-slots` | gives the type a gear menu: HEAD, CHEST, LEGS, FEET, MELEE, RANGED, BODY (animal armour) | none |
| `issued` | the kit a new guard comes with, per gear slot (only one of MELEE/RANGED) | none |
| `dye-armor` | dye issued leather and wolf armour in the town's map colour | false |
| `equipment` | fixed items for types without gear-slots: `HAND:IRON_AXE` style (HAND, OFF_HAND, HEAD, CHEST, LEGS, FEET) | none |
| `enabled` | false hides the type from `types` and `buy` | true |

Zombies, husks and skeletons show armour; witches, illagers and villagers don't. Some resource packs repaint dyed
leather by colour, so test `dye-armor` with yours.

Each type can also have a training tree in `training.yml` (see [Training](Training)). A type without one simply has
nothing to train.

## Addon types

Addons add new behaviours. Free example: the Elementalist addon, a guard that wields fire, water, earth or air
([download](https://github.com/kadika66/Elementalist-Garrison-addon/releases/latest),
[source](https://github.com/kadika66/Elementalist-Garrison-addon)). Only ranks with `garrison.town.manage` can change
its element. From Elementalist 1.1.0 (with Garrison 1.0.1) it brings its own skill tree: three paths per element, see
its README.
Install the addon, then add a type with `behaviour: elementalist` (a ready-made one is commented out at the bottom of
the default `garrison.yml`). If a type names a behaviour that isn't installed, it falls back to `fighter` and the
console says so.
