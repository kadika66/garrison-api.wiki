# Orders and Gear

Mayors can do everything on this page. Other residents need a town rank with the right node (see
[Commands and Permissions](Commands-and-Permissions)).

## Buying and posts

`/garrison buy <type>` while standing in your town. The town bank pays, and the guard takes its post where you stand.
A town can keep `base + residents × per-resident` guards, up to `max` (2 + 0.5 per resident, up to 20 by default).
`/garrison list` shows your garrison, its upkeep and its limit.

With nothing to fight, a guard wanders no more than 6 blocks from its post. To move a post, look at the guard and
stand where you want it: `/garrison post`.

`/garrison dismiss` dismisses the guard you look at; `/garrison dismissall` the whole garrison (with a confirmation).
With `dismiss`, all the gear on the guard goes to whoever ran the command (or to the armory if their inventory is full);
with `dismissall`, it all goes to the armory. Any refund is `dismiss-refund-percent` of the price (0 by default).

## Orders

| Command | The guard you look at, or... | Does |
|---|---|---|
| `/garrison follow` | your town's guards within 16 blocks | follow you anywhere, fighting as they go. If they fall behind (you teleported, you're on an airship) they catch up at once. If you die, they fight on where you fell and rejoin you after you respawn. If you log off or stop being a member of the town, they hold where they are. |
| `/garrison hold` | the guards following you; if none are, your town's guards within 16 blocks | stand exactly where they are. They still turn, shoot and strike anything in reach. |
| `/garrison return` | the guards following you; if none are, your town's guards within 16 blocks | go back to their posts |

Limits: 6 followers per player and 10 guards away from their posts per town (`orders` in `garrison.yml`; 0 = no
limit). Guards on orders don't rally to sieges.

## Gear menu

**Gear on guards and in the armory belongs to the town, not to the player who gave it.** Anyone with
`garrison.town.manage` can take any player-given item off any of the town's guards, out of the armory, or by dismissing a
guard. Give that node only to ranks you'd trust with the town's gear.

**Sneak + right-click** one of your town's guards, or look at it and use `/garrison gear`. Types with `gear-slots` have
one.

- Shift-click gear in your inventory to equip it. Whatever it replaces comes back to you.
- Click a slot to take your gear back.
- Issued kit (what the guard came with) can't be taken out. Equipping your own gear replaces it, and the issued piece is
  gone.
- A guard holds one weapon: melee or ranged, never both.
- Gear never wears out.
- Gear with an enchantment above level 5 is refused (`gear.max-enchantment-level`), which keeps admin items off guards.
  `gear.blocked-items` refuses items outright.

Any guard holding a bow or crossbow shoots it, whatever the mob. Power, Flame, Piercing and Quick Charge count. Arrows
guards fire can't be picked up.

## The armory

When a guard dies, deserts or is dismissed with the whole garrison, the gear players gave it goes to the town armory
(depending on the [death mode](Targets-Wars-and-Outlaws#death-modes)). `/garrison armory` opens it to take gear back.
Issued kit never goes to the armory.

## Healing a guard by hand

Right-click one of your town's guards (or an ally's) holding a **steak** to heal it 2.5 hearts. The item and amount are
`heal.item` and `heal.amount`.

## Upkeep

Each Towny new day, every guard's upkeep comes out of the town bank (trained types cost a little more, see
[Training](Training#upkeep)). If the bank can't pay, guards desert, most expensive first, until it can. Set
`desert-if-upkeep-unpaid: false` to keep unpaid guards on for free.
