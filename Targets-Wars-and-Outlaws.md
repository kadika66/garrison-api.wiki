# Targets, Wars and Outlaws

## Targets

Guards look for enemies within 16 blocks and give up the chase 32 blocks from their post. Each town chooses what they
attack:

| Target | |
|---|---|
| `hostile-mobs` | zombies, skeletons and other hostile mobs (on by default) |
| `creepers` | off by default, because they explode on the town |
| `nation-enemies` | members of nations your nation has declared enemies, even with no war on |
| `outlaws` | your town's outlaws (`/town outlaw`), even if they're allies (on by default) |
| a player | `/garrison target add player <name>` (not one of your residents) |

```
/garrison target                       show your town's targets
/garrison target add creepers
/garrison target remove outlaws
/garrison target add player Steve
/garrison target reset                 back to the server's defaults
```

Whatever a town sets, its guards always fight:
- anyone who attacks one of its guards or residents, for 30 seconds (`retaliation-seconds`). Members, nation and allies
  excepted;
- the other side of its sieges, and the guards of enemy nations.

Members of the town, its nation and allied nations can't hurt its guards (`protect-from-friendly-players`).

## SiegeWar

With SiegeWar installed, when a town is besieged its guards leave their posts, gather within 10 blocks of the siege
banner and fight the attackers. By default only during battle sessions; between sessions they go back to their posts.

- Guards further than 250 blocks from the banner, in unloaded chunks, or on orders (following, holding) stay put.
- Guards fight the other side's soldiers of any active siege their town or nation is part of, wherever they meet.
- `siege.join-nation-sieges: true` also sends guards to sieges of other towns in the nation.

All the settings are under `siege:` in `garrison.yml`. Other war plugins can plug in through the
[API](Addons-and-API).

## Death modes

`death.mode` in `garrison.yml`:

| Mode | When a guard is killed |
|---|---|
| `drop` | the gear players gave it drops where it fell, for whoever killed it |
| `armory` (default) | that gear goes to the town armory |
| `economy-reward` | nothing drops. The guard returns to its post after 10 minutes, gear and all, and the town bank pays a bounty to the player who killed it. If the bank can't pay, the guard deserts and its gear goes to the armory. |

In every mode, issued kit never drops, and guards never drop loot or XP.

### Bounties (economy-reward)

The bounty is `bounty` (100) plus `bounty-percent-of-cost` percent of the guard's price. To stop farming:
- a player is paid for one town's guards at most once every 10 minutes;
- only guards killed inside their own town pay (a guard following someone could be lured out);
- `daily-cap-per-town` caps what one town pays a day (0 = no cap);
- kills by mobs, the world, or the town's own members, nation or allies are never paid. Those guards still come back,
  free.

## Outlaws

Killing a town's guard with no war reason makes the killer an **outlaw** of that town for 72 hours
(`outlaw.duration-hours`; fractions work, minimum 1 minute). Both sides are told. A second kill extends it.

- War reasons never outlaw: belonging to a town or nation the guard's town is enemies with, or fighting on the other
  side of one of its sieges.
- With the town's `outlaws` target on, its guards attack outlaws on sight, and Towny's jail rules apply.
- Only outlaws Garrison added expire. Outlaws a town added by hand are never touched.
- Towny's `allow_outlaws_to_enter_town: false` teleports outlaws out of towns, so guards rarely catch them.

Turn it off with `outlaw.on-guard-kill: false`.
