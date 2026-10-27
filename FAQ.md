# FAQ

Stuck on something not covered here? Ask in the [plugin support channel on Discord](https://discord.gg/ACMTFTz7Sq).

**Does it need SiegeWar?**
No. Only Towny is required. SiegeWar adds rallying to sieges; without it guards defend their town and follow orders as
normal.

**Does it work without an economy?**
Yes. Guards are then free: no price, upkeep, bounties, refunds or training reset fee. The buy prompt and a console line
say so. To charge for guards, install an economy plugin with Vault and turn on Towny's economy.

**Who can buy and command guards?**
Mayors always can. Give other residents a town rank with `garrison.town.manage` (buy, post, gear, dismiss, targets) or
`garrison.town.order` (follow, hold, return) in Towny's `townyperms.yml`. See
[Commands and Permissions](Commands-and-Permissions).

**I dismissed a guard and got nothing back.**
`dismiss-refund-percent` is 0 by default, on purpose. Set it to what suits your server (for example 20).

**A guard or its gear disappeared.**
See the checklist in the [Staff cheat sheet](Commands-and-Permissions#staff-cheat-sheet). In short: did it die (death mode `armory` puts its gear in `/garrison armory`)? Did the town fail to pay upkeep
(guards desert, most expensive first)? Was it dismissed, or its gear taken by someone with the manage rank (gear belongs to the town)? `/garrison list` shows the town's guards, including fallen ones
waiting to return in `economy-reward` mode.

**Can players farm guards for money or XP?**
Bounties are capped per killer and per town, only paid inside the town, and never to the town's friends. Training XP
ignores spawner, egg, breeding and command mobs, counts each enemy player once an hour per town, and has a daily cap per
town. Guards never drop loot or XP.

**Can guards be stolen or used against the town?**
No. They can't be tamed, bred, fed, leashed or renamed, and their issued kit can't be taken out of the gear menu.

**Will guards work with my anti-cheat?**
Garrison stops the item use that follows right-clicking a guard, which tested clean with GrimAC (no NoSlow flags when
opening a guard's menu holding a bow).

**My resource pack makes guard armour look wrong.**
Some packs repaint dyed leather by colour. The default types use chainmail for this reason. Keep `dye-armor: false` on
types that wear leather.

**A type with `behaviour: something` is fighting like a normal guard.**
The addon that provides that behaviour isn't installed or didn't load. The console says so at startup; check
`/garrison addons`.

**Does it support Folia?**
No.

**Which versions are supported?**
Tested on Paper and Purpur 1.21.1 to 1.21.11, 26.2 and 26.3, with Towny 0.102.0.10 and newer. See [Installation](Installation).

**I edited a data file and now Garrison warns about it.**
Garrison set the damaged file aside as `<name>.broken-<date>` and won't save over it until restart, so nothing is lost.
Fix the file (or restore the `.broken` copy) and restart. See [Configuration](Configuration#data-files).
