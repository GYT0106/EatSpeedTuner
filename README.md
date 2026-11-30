# Eat Speed Tuner

**Change how long eating and drinking takes with a single multiplier.**

![Minecraft](https://img.shields.io/badge/Minecraft-1.21.1-green)
![NeoForge](https://img.shields.io/badge/NeoForge-21.1%2B-orange)
![Side](https://img.shields.io/badge/Side-Client%20%2B%20Server-blue)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

## Quick start

1. Install **NeoForge 21.1+** for **Minecraft 1.21.1** (Java 21).
2. Drop `eatspeedtuner-1.0.0.jar` into `mods`.
3. Open the settings and type a number:

   **Mods → Eat Speed Tuner → Config**, or `/eatspeedtuner 0.5`

## The multiplier

```
new duration = original duration / multiplier
```

| Multiplier | Effect | Steak | Dried Kelp |
|:---:|---|---|---|
| `1.0` | vanilla (default) | 1.6 s | 0.8 s |
| `0.5` | **half the time** | 0.8 s | 0.4 s |
| `0.25` | quarter of the time | 0.4 s | 0.2 s |
| `2.0` | twice the time | 3.2 s | 1.6 s |

Range: `0.01` – `100.0`. A value of `0.5` always means exactly "half as long",
whatever the item.

## Which items

Items with the **EAT** or **DRINK** animation are scaled — every vanilla and modded food
and drink, plus potions, milk buckets and honey bottles.

Bows, crossbows, tridents, shields, spyglasses and brushes are **not** affected.

## Multiplayer

- The host's value is broadcast to everyone the moment it changes — no restart, no rejoin.
- Only the host, the singleplayer owner, or an operator (permission level 2) can change it.
- Players without the mod can still join; the server skips the sync for them.

## Commands

```
/eatspeedtuner          show the current multiplier
/eatspeedtuner 0.5      set it to 0.5
/eatspeedtuner 1        back to vanilla
```

## Config file

`config/eatspeedtuner-common.toml`

```toml
eat_time_multiplier = 1.0
```

Editing the file and running `/reload` works too, and the change is broadcast to players.

## Compatibility

- **Minecraft** 1.21.1 · **NeoForge** 21.1+ · **Java** 21
- **Side:** client and server (one universal jar)
- **Dependencies:** none
- **Mixin-free** — hooks `LivingEntityUseItemEvent.Start` only, so it never conflicts
  with other mods' bytecode patches.

Mods that also change food durations stack **multiplicatively** with this one.
Mods that add new foods are scaled automatically.
"Anything Eat" style mods are fully compatible — this mod applies its scaling last.

## Localisation

The interface, command feedback and keybind names are translated into **14 languages**:
English, 简体中文, 繁體中文, 日本語, 한국어, Русский, Українська, Deutsch, Español,
Français, Português (Brasil), Italiano, Polski, Türkçe.

The mod-list description is English only, because NeoForge reads that from its own
language files rather than from the mod.

## Note on timings

Most foods take **1.6 s** (32 ticks), including steak, bread, apple, berries, carrot,
cookie and melon slice. **Dried Kelp** is the fast one at **0.8 s** (16 ticks).

Sweet berries are also 1.6 s — the common belief that they are faster is a misconception.

## License

MIT — free to include in modpacks, no permission needed.
