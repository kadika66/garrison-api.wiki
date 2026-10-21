# Installation

## Requirements

| | |
|---|---|
| Server | Paper or Purpur. Tested on Paper 1.21.11 and Purpur 26.3. Java 21 or newer. |
| Required | Towny 0.102.0.10 or newer (tested on 0.103.2.0) |
| Economy | Optional. Prices, upkeep, bounties, refunds and the training reset fee need Towny's economy (Vault and an economy plugin). Without one, guards are free. |
| Optional | SiegeWar (guards rally to sieges), Contested Ruins (corruption mobs give training XP), EliteMobs (elites give training XP) |
| Not supported | Folia |

## Installing

1. Put `Garrison.jar` in `plugins/`.
2. Start the server. Garrison creates `plugins/Garrison/` with `garrison.yml`, `training.yml`, the `lang/` folder and an
   empty `addons/` folder.
3. Check the console. You should see `Garrisons enabled: 4 guard types, 0 guards.` If the server has no economy,
   a line a few seconds later says guards are free.
4. In game, as a mayor standing in your town: `/garrison types`, then `/garrison buy specialist`.

Addons go in `plugins/Garrison/addons/` (not `plugins/`) and load at startup. `/garrison addons` lists them.

## Before opening to players

A few defaults are left for each server to decide. Look at these first:

- **Dismiss refund** (`dismiss-refund-percent` in `garrison.yml`, default `0`): how much of a guard's price goes back to
  the town bank when it's dismissed. At 0 a dismissal is a straight loss; 20 to 50 is gentler. A refund is always less
  than the price, so it can't be farmed.
- **Prices and upkeep** (each type's `cost` and `upkeep`): the defaults (500 to 1500 to buy, 10 to 25 a day) suit a
  modest economy. Scale them to what your towns earn.
- **Training reset fee** (`reset-fee` in `training.yml`, default 1000).
- **Death mode** (`death.mode`, default `armory`): see [Targets, Wars and Outlaws](Targets-Wars-and-Outlaws#death-modes).
- **Town ranks:** mayors can do everything. To let other residents manage or order guards, give a town rank the
  `garrison.town.manage` or `garrison.town.order` node in Towny's `townyperms.yml`. See
  [Commands and Permissions](Commands-and-Permissions).

Apply changes with `/garrison reload`. Settings you delete fall back to the defaults inside the jar.

## Updating

Replace the jar and restart. Your config files are never overwritten: new settings use their defaults until you add
them. Each release's notes list new settings.
