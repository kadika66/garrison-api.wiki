# Commands and Permissions

`/garrison`, alias `/gar`. "Looked-at guard" means the guard your crosshair is on.

## Town commands

| Command | Who | Does |
|---|---|---|
| `/garrison types` | anyone | the guard types, with price, upkeep and health |
| `/garrison list [town]` | anyone | a town's garrison: guards, limit, daily upkeep |
| `/garrison buy <type>` | manage | buy a guard; it takes its post where you stand (in your town) |
| `/garrison post` | manage | move the looked-at guard's post to where you stand |
| `/garrison gear` | manage | open the looked-at guard's gear menu (or sneak + right-click it) |
| `/garrison armory` | manage | take back gear from guards the town no longer has |
| `/garrison follow` | order | the looked-at guard, or your town's guards nearby, follow you |
| `/garrison hold` | order | the looked-at guard, or the guards following you, hold where they stand |
| `/garrison return` | order | the looked-at guard, or the guards following you, go back to their posts |
| `/garrison dismiss` | manage | dismiss the looked-at guard |
| `/garrison dismissall` | manage | dismiss the whole garrison (asks to confirm) |
| `/garrison target [list]` | town members | show what your guards attack |
| `/garrison target add\|remove <target>` | manage | targets: `hostile-mobs`, `creepers`, `nation-enemies`, `outlaws`, `player <name>` |
| `/garrison target reset` | manage | back to the server's default targets |

**manage** = the mayor, or a resident with `garrison.town.manage`. **order** = the mayor, or a resident with
`garrison.town.order` or `garrison.town.manage`.

## Training commands

| Command | Who | Does |
|---|---|---|
| `/garrison training` | players | open the training menu |
| `/garrison training info` | players | your points and what you've bought |
| `/garrison training tree <type>` | players | open one type's tree |
| `/garrison training buy <type> <node>` | players | buy a rank of a node |
| `/garrison training reset` | mayor | refund every point, for the reset fee from the town bank |
| `/garrison training handover <mayor>` | former mayor | give your training to your town's new mayor |

## Admin commands

| Command | Does |
|---|---|
| `/garrison reload` | reload `garrison.yml` and `training.yml` (language changes need a restart) |
| `/garrison addons` | list installed addons |
| `/garrison training info <player>` | a player's training |
| `/garrison training points <player> <add\|set> <amount>` | give or set skill points |

Admin commands need `garrison.command.admin` (or `garrison.admin`). The console can always use them.

## Permissions

| Node | Default | |
|---|---|---|
| `garrison.town.manage` | false | buy, post, dismiss, gear menu, armory, set targets. Mayors always can. |
| `garrison.town.order` | false | follow, hold, return. Mayors always can. |
| `garrison.command.admin` | op | the admin commands above |
| `garrison.admin` | op | every admin node |

`garrison.town.manage` and `garrison.town.order` are meant for **town ranks**: add them to a rank in Towny's
`townyperms.yml`, then give residents that rank with `/town rank add`. For example:

```yaml
# townyperms.yml
towns:
  ranks:
    assistant:
      - garrison.town.manage
    sheriff:
      - garrison.town.order
```

Older SiegeWar builds that had garrisons built in used `siegewar.town.garrison.manage`,
`siegewar.town.garrison.order` and `siegewar.command.garrison.admin`. Those still work and grant the new nodes.
