# RotScaling

RotScaling is a UE4SS Lua mod for Grain Rot (UE 5.7) by Mentalize. It scales every enemy's health, damage,
speed and crit with the dungeon level, on top of the game's own scaling. Only the host needs it. `README.md`
is the promise to users; the header of `Mods/RotScaling/Scripts/main.lua` records the game fields and traps.

## Parts

- `Mods/RotScaling/Scripts/main.lua`: the whole mod. Tuning lives in the `CFG` block at the top.
- `Mods/RotScaling/enabled.txt` loads the mod. `UE4SS_Signatures/`: the UE 5.7 AOB signatures UE4SS needs.
- `tools/make_downloads_card.py` and `.github/workflows/downloads-card.yml`: the README downloads card.

## Commands

- Draw the card offline: `python tools/make_downloads_card.py --out card.svg --downloads 1234 --version 1.0.0`
- There are no tests. A change is checked in game, with the result in `UE4SS.log`.

## Rules for every change

1. **Enemies only.** Scale a character only when its preset `CharacterType` is 4 (Enemy). Players (1), soul
   vessels (2) and friendly NPCs (3) are never touched.
2. **Host only.** Scaling runs only where a `GameModeBase` exists. On a client the mod idles and never writes
   stats.
3. **Never scale twice.** Each enemy is scaled once per run (the `S.done` registry, keyed on full name and
   reset when the run seed changes). Anything that can re-apply a multiplier is a bug.
4. **Health keeps its fraction.** `CurrentHealth` keeps the same share of the new `MaxHealth`, so an enemy
   caught mid-fight is never visibly healed.
5. **Caps and defaults are promises.** The README table and the `CFG` defaults agree (25% + 12%/level health,
   15% + 8%/level damage, speed capped at +40%, crit capped at +15 points). Speed and crit stay capped.
6. **Level is the one shown in game.** `CurrentSeed.Level` reads one below it, so `+1` is applied, and only
   when a run was found.
7. **Known crash shapes stay out.** No `LoopAsync` or `ExecuteWithDelay` timers, no key APIs or hotkeys, no
   `K2_Set*Location`, no per-frame `FindAllOf` loops. Work rides the lazily registered anim-update hook inside
   `pcall` under the error cap, and time-based work is gated on `os.clock()`, not frame counts.
8. **Per-run state keys on the run seed,** never on actor addresses. The dungeon actor is reused between runs.
9. **Quiet by default.** `VERBOSE` stays `false`. The load line, authority, run changes, give-ups, errors and
   a failed damage write always log.

## Working rules

- Never commit to `main`. One topic per branch and pull request.
- Bump the version in the header comment and the `loaded v...` log line together.
- Don't edit `UE4SS_Signatures/` in a feature change. No personal values in code, logs or commit text.

## Reviewing a pull request

- Check the change against the rules above first, then look for bugs.
- Say which rule a finding breaks and name the file and line.
- Flag a change to scaling numbers that is not also made in the README table.
- Skip style and naming, and problems that were there before the pull request.
