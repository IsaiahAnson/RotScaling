<p align="center">
  <img src="https://raw.githubusercontent.com/IsaiahAnson/RotScaling/main/assets/banner.svg" width="100%" alt="RotScaling, a Grain Rot mod by Mentalize. Enemies get tougher the deeper you go. Host only, Speed and crit capped, UE4SS." />
</p>

<h1 align="center">RotScaling</h1>

<p align="center">
  <strong>Host-only difficulty mod that scales enemy health, damage, speed, and crit with the dungeon level.</strong>
</p>

<p align="center">
  <img alt="Game" src="https://img.shields.io/badge/Game-Grain%20Rot%20(UE%205.7)-0f766e?style=flat-square" />
  <img alt="Framework" src="https://img.shields.io/badge/Framework-UE4SS%20Lua-1e3a5f?style=flat-square" />
  <img alt="Multiplayer" src="https://img.shields.io/badge/Multiplayer-Host%20Only-10b981?style=flat-square" />
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/RotScaling/"><img alt="Thunderstore" src="https://img.shields.io/thunderstore/v/Mentalize/RotScaling?style=flat-square&label=Thunderstore&color=0f766e" /></a>
  <a href="https://github.com/IsaiahAnson/RotScaling/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-All%20Rights%20Reserved-d97706?style=flat-square" /></a>
  <br />
  <img alt="Lua" src="https://img.shields.io/badge/lua-%232C2D72.svg?style=flat-square&logo=lua&logoColor=white" />
  <img alt="Unreal Engine" src="https://img.shields.io/badge/unrealengine-%23313131.svg?style=flat-square&logo=unrealengine&logoColor=white" />
  <img alt="Steam" src="https://img.shields.io/badge/steam-%23000000.svg?style=flat-square&logo=steam&logoColor=white" />
  <a href="https://github.com/IsaiahAnson/RotScaling"><img alt="GitHub" src="https://img.shields.io/badge/github-%23121011.svg?style=flat-square&logo=github&logoColor=white" /></a>
</p>

<p align="center">
  <a href="https://thunderstore.io/c/grain-rot/p/Mentalize/RotScaling/"><img src="https://raw.githubusercontent.com/IsaiahAnson/RotScaling/stats/downloads.svg" width="100%" alt="Download count and latest version on Thunderstore. Get it on Thunderstore." /></a>
</p>

---

**RotScaling** is a difficulty mod for **Grain Rot** (UE 5.7) built on [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS). Grain Rot gets easier the deeper you go — your gear and stats outgrow the curve, and dungeon enemies stop being a threat. RotScaling puts the threat back by scaling every enemy with the dungeon level.

---

## What It Does

Every enemy that spawns is buffed, on top of whatever scaling the game already applies:

| Stat | Scaling |
| --- | --- |
| Max health | +25% at level 1, +12% per level after |
| Damage | +15% at level 1, +8% per level after (all damage types) |
| Move speed | +5% at level 1, +2% per level, capped at +40% |
| Crit chance | +0.5 points per level, capped at +15 |

A level 10 dungeon therefore runs at roughly double enemy health and +87% damage. Speed and crit are capped deliberately: uncapped speed breaks enemy pathing, and runaway crit turns fights into coin flips.

Only enemies are touched. Players, soul vessels, and friendly NPCs are identified from their character preset (`UHeldenCharacterPreset.CharacterType`) and left alone.

---

## Multiplayer

**Host only.** Enemy stats are authoritative on the server and replicate through the stats component, so **only the host needs this installed** — joiners fight the same buffed enemies with no mod of their own. On a client the mod detects it has no authority (no `GameMode` exists client-side) and idles.

---

## Install

Requires a working UE4SS install (experimental build, Aug 2026 or later).

1. Download the release zip.
2. Copy `Mods\RotScaling` into `Grain Rot\Helden\Binaries\Win64\ue4ss\Mods\`.
3. Copy the `UE4SS_Signatures` folder into `Grain Rot\Helden\Binaries\Win64\ue4ss\` (merge with any existing one).
4. Launch. `enabled.txt` loads the mod without editing `mods.txt`.

The AOB signatures are required on UE 5.7 — without them UE4SS fails its pattern scan at boot. A game update may break them.

---

## Tuning

Everything lives in the `CFG` block at the top of `Scripts/main.lua`:

```lua
BASE_HP_PCT         = 25,   -- health at level 1
HP_PCT_PER_LEVEL    = 12,
BASE_DMG_PCT        = 15,   -- damage at level 1
DMG_PCT_PER_LEVEL   = 8,
BASE_SPEED_PCT      = 5,
SPEED_PCT_PER_LEVEL = 2,
SPEED_CAP_PCT       = 40,
CRIT_PTS_PER_LEVEL  = 0.5,
CRIT_CAP_PTS        = 15,
```

The scaling is linear in the dungeon level `L`:

```text
multiplier = 1 + (BASE_PCT + PER_LEVEL_PCT * (L - 1)) / 100
```

Halve the per-level numbers for a gentler curve, or raise them for something genuinely nasty. Set `VERBOSE = true` to log every scaled enemy to `UE4SS.log`.

---

## How It Works

<details>
<summary><strong>Technical notes</strong></summary>

Enemy stats live in `AHeldenCharacter.CharacterStats` (`UHeldenStatsComponent`):

- **`TotalStats.MaxHealth`:** Multiplied while `CurrentHealth` keeps its fraction, so an enemy caught mid-fight is never visibly healed.
- **`TotalStats.TypedDamage[i].Damage.min/max`:** Multiplied per damage entry. Nested struct-in-array writes are the least certain lever, so it fails soft and reports — health and speed still land regardless.
- **`WalkSpeed` / `RunSpeed` / `SprintSpeed` & `CritChance`:** Speeds are multiplied under a hard cap, and `CritChance` takes additive points.

The dungeon level comes from `HeldenGameState.CurrentDungeonRun.DungeonActor.CurrentSeed.Level`, with a scan over all dungeon actors as a fallback for a mod loaded mid-run. That field reads one below the level shown in game, so `+1` is applied.

Intake is event-driven: `NotifyOnNewObject` on `HeldenCharacter` queues spawns, a bounded per-frame drain applies them, and a slow catch-up sweep picks up anything missed. Per-run state is keyed on the run seed, never on actor addresses — the dungeon actor is reused in place between runs.

No timers, no key polling, no hotkeys, and no external processes.

</details>

---

## License

All rights reserved — see [`LICENSE`](https://github.com/IsaiahAnson/RotScaling/blob/main/LICENSE).

- **Permitted:** View the source code, and download, install, and use the released software for your own personal, non-commercial use.
- **Not Permitted:** Copying, modifying, merging, publishing, redistributing, re-uploading, sublicensing, or selling this software or any portion of it (in source or compiled form, including as part of another project, mod pack, or service) without prior written permission from the copyright holder.

For permission requests, contact Isaiah Anson through GitHub (`@IsaiahAnson`).

`Copyright (c) 2026 Isaiah Anson. All rights reserved.`
