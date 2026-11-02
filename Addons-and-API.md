# Addons and API

Garrison has a public API (`garrison-api`, MIT licensed) for adding guard behaviours, menu buttons, trainable abilities
and war systems.

**Two version numbers:** the Maven artifact (`1.0.1`, below) follows Garrison's release; the **API version**
(from `Garrison#getApiVersion()`) says which calls exist. Garrison 1.0.0 ships API 1.5.0; Garrison 1.0.1 ships API
1.6.0, which adds `registerTrainingTree`. Addons check the API version and skip what an older Garrison lacks. Additions raise the API's minor
number; anything an addon relies on is only removed or changed in a new major version.

Source: [github.com/kadika66/garrison-api](https://github.com/kadika66/garrison-api). Add it through
[JitPack](https://jitpack.io), always as `provided` (the Garrison plugin carries these classes at runtime):

```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>

<dependency>
  <groupId>com.github.kadika66</groupId>
  <artifactId>garrison-api</artifactId>
  <version>1.0.1</version>
  <scope>provided</scope>
</dependency>
```

## Two ways to build an addon

| | Plugin | Addons-folder jar |
|---|---|---|
| Goes in | `plugins/` | `plugins/Garrison/addons/` |
| Describes itself with | `plugin.yml` with `depend: [Garrison]` | `garrison-addon.yml` |
| Entry point | `JavaPlugin.onEnable` | `GarrisonAddon.onEnable(AddonContext)` |
| Can use other plugins' code | yes | no (only Paper, Towny, Garrison's API, SiegeWar/Contested Ruins) |
| Shows in | `/plugins` | `/garrison addons` |

Use a plugin for hooks into other plugins; use the addons folder for guard types and anything self-contained.
Folder addons load once when Garrison enables (not on reload) and are disabled before it shuts down. They run with the
same power as any plugin: install only addons you trust.

### Addons-folder jar

```yaml
# garrison-addon.yml, at the root of the jar
name: MyAddon
version: 1.0.0
author: You
main: com.example.myaddon.MyAddon
depend: []          # plugins that must be enabled, or the addon is skipped
```
```java
public final class MyAddon implements GarrisonAddon {
    @Override
    public void onEnable(AddonContext context) {
        context.getGarrison().registerBehaviour(context.getPlugin(), "lantern", new LanternBehaviour());
    }
}
```

### Plugin

Depend on `garrison-api` (above) and add
`depend: [Garrison]` or `softdepend` to your plugin.yml.

```java
Garrison garrison = GarrisonAPI.get();
garrison.registerBehaviour(this, "lantern", new LanternBehaviour());
garrison.registerWarProvider(this, new MyRaids());   // guards rally to and fight in your wars
Guard guard = garrison.getGuard(entity);             // is this mob a guard? whose?
```

Registrations are dropped automatically when your plugin is disabled. Call the API from the server thread only.

## A new kind of guard

A behaviour plus a type in `garrison.yml`:

```yaml
types:
  lantern_bearer:
    entity: HUSK
    behaviour: lantern
    gear-slots: [HEAD, CHEST, LEGS, FEET]
```

`GuardBehaviour`:

| Method | |
|---|---|
| `onLoad` | add mob goals; runs each time the guard loads |
| `tick` | once a second |
| `fights` | false for support guards |
| `onRemove` | clean up |
| `getMenuButtons` | extra `MenuButton`s on the guard's gear menu (bottom row) |

## Useful calls

| Call | |
|---|---|
| `Guard.getData` / `setData` | keep small strings on a guard across restarts and respawns (key like `myaddon:thing`) |
| `Garrison.damage(guard, target, amount)` | hurt an enemy as the guard, so ability damage follows the same friendly-fire, kill-credit, XP and outlaw rules as a sword |
| `Garrison.isEnemy` / `isFriendly` | friend or foe, for a guard |
| `Garrison.hasUnlock(guard, "myaddon:trait")` | has this guard's town trained that unlock? |
| `Garrison.getTrained(guard, "myaddon:setting", base)` | a number or true/false setting after the town's training |
| `Garrison.getApiVersion()` | check before using newer calls |

## Training for addon guards

An addon can bring a default skill tree for its behaviour (API 1.6.0, Garrison 1.0.1+):

```java
YamlConfiguration tree = YamlConfiguration.loadConfiguration(new InputStreamReader(context.getResource("training-tree.yml")));
garrison.registerTrainingTree(plugin, "lantern", tree);   // nodes in training.yml's format
```

Every guard type using that behaviour with no tree of its own in `training.yml` gets it; a server owner's tree always
wins (they copy yours there to change it). Unlocks and settings named with your addon's prefix (`myaddon:...`) are
yours: read them with `hasUnlock` and `getTrained` where you use the value. A tree with six tiers shows in the menu as
two groups of three columns, handy for side-by-side choices.

## Example: Elementalist

The free Elementalist addon (a guard that wields fire, water, earth or air) is a full addon built only on this API:
behaviour, a menu button to change element, abilities that deal damage through `Garrison.damage`, and data saved on the
guard. Its source is MIT licensed: [Elementalist-Garrison-addon](https://github.com/kadika66/Elementalist-Garrison-addon).
