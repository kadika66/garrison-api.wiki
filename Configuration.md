# Configuration

Two files in `plugins/Garrison/`, both commented line by line:

- `garrison.yml`: guards, orders, gear, combat, deaths, outlaws, SiegeWar, guard types
- `training.yml`: XP, points, reset fee, stars, traits, skill trees (see [Training](Training))

Apply changes with `/garrison reload`. A setting you delete uses the default inside the jar. Messages use Towny's
translation system: put your own wording in `plugins/Garrison/lang/global.yml` (it overrides every language) and
restart. Only English ships.

## garrison.yml at a glance

| Section | Key settings (defaults) |
|---|---|
| top level | `enabled` (true), `allow-buy-during-siege` (false), `dismiss-refund-percent` (0), `desert-if-upkeep-unpaid` (true), `name-format` (`'&7[&a{town}&7] &f{type}'`), `default-armor-colour` (`A06540`), `protect-from-friendly-players` (true) |
| `limit` | guards per town: `base` (2) + `per-resident` (0.5), up to `max` (20). A town that shrinks below its limit keeps the guards it has but can't buy more. |
| `heal` | hand-healing a guard: `item` (COOKED_BEEF), `amount` (5) |
| `gear` | `melee-items`, `ranged-items`, `body-items` (patterns like `*_SWORD`), `blocked-items`, `max-enchantment-level` (5), `menu-range` (6) |
| `death` | `mode` (armory); `economy-reward`: `respawn-minutes` (10), `bounty` (100), `bounty-percent-of-cost` (0), `killer-cooldown-minutes` (10), `only-inside-town` (true), `daily-cap-per-town` (0) |
| `outlaw` | `on-guard-kill` (true), `duration-hours` (72) |
| `ranged` | `range` (16), `spread` (0.4); `bow` and `crossbow`: `interval-ticks` (30 / 45), `speed` (1.6 / 2.4), `damage` (2.0) |
| `healer` | `radius` (8), `respond-radius` (20, from 1.0.1), `amount` (4), `interval-seconds` (3), `per-target-cooldown-seconds` (4), `heal-players` (true), `heal-players-in-battle` (true), `fights` (false) |
| `behaviour` | `aggro-range` (16), `chase-range` (32), `post-radius` (6), `default-targets` (hostile-mobs, outlaws), `retaliation-seconds` (30), `move-speed` (1.0), `teleport-when-stuck-seconds` (15) |
| `orders` | `radius` (16), `max-followers-per-player` (6), `max-on-orders-per-town` (10), `follow-distance` (3), `follow-teleport-distance` (16) |
| `siege` | SiegeWar only: `rally` (true), `only-during-battle-session` (true), `rally-radius` (10), `max-rally-distance` (250), `aggro-range` (24), `join-nation-sieges` (false), `fight-soldiers-only-during-battle-session` (true) |
| `types` | the guard types: see [Guard Types](Guard-Types) |

`name-format` placeholders: `{town}`, `{type}`, and `{stars}` (kill stars; without it they go at the end).

## training.yml at a glance

| Section | Key settings (defaults) |
|---|---|
| `points` | `xp-per-point` (100), `max-points` (40) |
| `xp` | `hostile-mob` (2), `corruption-mob` (10), `elite-mob` (8), `enemy-player` (25), `enemy-player-cooldown-minutes` (60), `healer-per-heart` (1), `upkeep-paid` (5), `daily-cap-per-town` (400), `excluded-spawn-reasons` |
| top level | `reset-fee` (1000), `upkeep-percent-per-point` (2) |
| `stars` | `enabled` (true), `symbol` (★), `colour` (&6), `kills` (5, 15, 35, 70, 120) |
| `traits` | the numbers behind the ten traits |
| `tier-requirements` | points spent in a tree to open each tier: 1→0, 2→3, 3→6, 4→10 |
| `trees` | one tree per guard type |

## Data files

`garrison_data.yml` (guards), `armory.yml`, `targets.yml`, `outlaws.yml` and `training_data.yml` are saved by Garrison. Don't edit them while the server
is running. If one is damaged (for example a bad hand edit), Garrison copies it to `<name>.broken-<date>`, warns in the
console, starts that file empty and **won't save over it until the next restart**, so nothing is lost. Fix or restore
the file and restart.

## What happens to towns

- **Town deleted:** its guards disband and its armory is wiped. Players aren't warned, so tell your staff.
- **Town falls into ruin** (Contested Ruins): it loses its garrison, and can't buy guards while ruined.
- **Bank can't pay upkeep** (including towns in Towny's debt or bankrupt state): guards desert at the new day, most
  expensive first, until the bank can pay. Set `desert-if-upkeep-unpaid: false` to keep them for free.
