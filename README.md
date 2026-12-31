# UnderTheSea
11,037 Leagues Under the Sea loop.

`git checkout donCannoli-burns/UnderTheSea`

## Hard requirements

- **KoLmafia r29464 or newer.**
- **Ascend into a Softcore 11,037 run.** Hardcore is not supported.
- **Aftercore mode** will prompt which boss you want to fight.
- **`autoSatisfyWithNPCs = true`** in mafia's preferences.
- **`autoSatisfyWithCoinmasters = true`** in mafia's preferences.
- **A Monodent of the Sea.**
- **The Eternity Codpiece** with loaded unblemished pearls.
- **A Congressional Medal of Insanity**
- **3 Familiars** Grouper Groupie, Glover, Foul Ball

This fork temporarily sets `autoBuyPriceLimit` to `uts_autoBuyPriceLimit` during the loop and postloop. Set `uts_autoBuyPriceLimit` high enough to cover the pull costs. This is mostly a problem for Fishy, as it comes from Aldebaran sardines, Centauri fish wine, etc. If we can't generate enough Fishy before starting the run, UTS will break and show you the prices and pulls it wants.

## Options

| Command | What it does |
|---|---|
| `UnderTheSea` | Runs the full loop. |
| `UnderTheSea sim` | Prints which IOTMs, skills, familiars and pulls you have without running the script. |
| `UnderTheSea postloop` | Runs only the postloop steps. |
| `UnderTheSea -keepfam` | Locks in the current familiar, making this a 100% familiar run. Some basic checks are done to make sure the familiar doesn't attack, else we can't defeat Yog-Urt. |
| `UnderTheSea sea-start` | **Optional handoff workflow.** Run the bundled `sea_start.ash` to inspect character state and either run the unfinished sea loop or, after King liberation and interaction unlock, run the postloop. This is never invoked by a plain `UnderTheSea`. |
| `UnderTheSea sea-start status` | Print the sea-start state, inventory and codpiece report without running the workflow, changing preferences or waiting. |
| `UnderTheSea sea-start restore` | Recover `uts_postloopCommand` after a hard interruption when a restore is pending. |
| `UnderTheSea sea-start codpiece spell` | Explicitly equip the legacy `spell.txt` Codpiece preset. |
| `UnderTheSea sea-start codpiece-save <name>` | Capture mounted Codpiece gems to a NEW named save without overwriting. |

Set these preferences in KoLmafia’s CLI.

| Preference | What it does |
|---|---|
| `set uts_autoBuyPriceLimit = 250000` | Sets the per-item limit in Meat for the loop and postloop. The default is **100,000**. Use a positive whole number. The script restores your usual limit on exit. `sim` leaves both settings alone. |
| `set uts_godRunGuard = true` | At 17 or fewer turns with the dreadscroll 7 clue unknown, eats a sushi if you hold worktea, otherwise aborts. |
| `set uts_postloopCommand = <command>` | CLI command to run after the loop, such as a farming script. |
| `set uts_usePilsners = true` | Drinks your astral pilsners after the run. Alternatively, you can use `garbo_usePilsners`, if you are using garbo. |
| `set uts_postLoopRunOutEagleBanish = true` | Walks pearl zones until the Patriotic Screech recharges (up to 40 fights), then re-aims it at smut orcs, since a construct banish breaks ⭐garbo⭐. |
| `set uts_postLoopFarmPearls = true` | Farms pearls with [pearlo](https://github.com/xn/pearlo), drinking any available astral pilsners first. |
| `set uts_postLoopCloverFishy = true` | Gets 20 more turns of Fishy from a Lucky! adventure when it runs out postloop. |
| `set uts_postLoopPrepCodpiece = true` | Loads The Eternity Codpiece with five unblemished pearls for your next ascension, buying any you're short of if `autoSatisfyWithMall` and `uts_autoBuyPriceLimit` allow. |
| `set uts_pearloArgs = <args>` | Extra arguments for the `pearlo` call, such as `airmode=gear`. See `pearlo help`. |
| `set uts_acornOutpost = true` | **Experimental.** Uses the legendary acorndion in the Mer-kin Outpost to add sea cows and, when it can, banish the burglar and raider. |
| `set uts_saveSeadentWave = true` | Saves your Summon a Wave skill (1/day) if you wanted to use it later. Costs extra turns. |
| `set uts_spadeLasso = true` | Trains the lasso with the Archaeologist's Spade even if you own a pay phone. Without a phone the spade is used anyway. |

The postloop steps run in this order: pilsners, codpiece, screech, pearl farm, codpiece top-up, `uts_postloopCommand`. Most of them empty Hagnk's before running.

## Optional sea-start handoff

Run the bundled `scripts/sea_start.ash` with `UnderTheSea sea-start` or `call sea_start.ash`. The regular loop and postloop skip this handoff. Use `-keepfam` only on the regular loop or postloop.

```text
git update
verify sea_start.ash
verify UnderTheSea
UnderTheSea sea-start status
```

On an unfinished run with more than two adventures available, sea-start refreshes state, runs KoLmafia breakfast and starts `UnderTheSea`. If the King is liberated and interactions are unlocked, it instead calls `UnderTheSea postloop`. When a full run has already done its postloop, sea-start does **not** call postloop again. On completion, it attempts aftercore setup (meatcar, Shorter-Order Cook/blue plate, MCD and HP/MP recovery); if an autumn-aton is in inventory, it calls optional `fallbot.ash`. It temporarily replaces `uts_postloopCommand` with `ashq import <don_custom_functions.ash>; augmentBreakfast();` and restores the prior value in a `finally` block. **`don_custom_functions.ash` and its dependencies must be installed and compile for the postloop handoff.**

If a hard interruption leaves the pending-restore marker, inspect the report and use `UnderTheSea sea-start restore` before attempting another run. The real run also sets `choiceAdventure1564 = 1` and waits five seconds after refreshing; `status` and `restore` skip those actions.

## High shiny, low shiny

The script sorts your account into a resource tier and routes accordingly:

- **Low shiny:** you do not own any of these:
  - 2002 Mr. Store Catalog
  - cursed monkey's paw
  - august scepter

  In this case the script assumes pulls are more valuable and farms drops it would otherwise pull or wish for, and leans harder on the Congressional Medal of Insanity.
- **High shiny:** an Asdon Martin workshed plus `garbo_valueOfFreeFight > valueOfAdventure`.

  Your free fights are worth more to aftercore meat farming than to the run, so the script conserves free kills, copies and maps for after the loop instead of spending them in-run, taking a slightly longer run for more profitable days.
- **Neither (mid shiny):** every daily resource gets spent on making the run as short as possible.

## Things to prepare BEFORE ascending

- Load up the codpiece with unblemished pearls
- Be in a clan with a stocked photobooth (BAFH, etc). If you have a VIP key, it will look for the sheriff props
- Have all of the underwater maps done
- Have a damp old wallet (not required but saves a turn)
- Have black crayon golem and unholy diver in the combat lover's locket (optional: the summon ladder uses fax, locket, mimic egg or genie, whichever is available otherwise)
- Familiars: Grouper Groupie, Glover, Foul Ball
- For a competitive turn count: push the noncombat A Mer-kin Graffiti out of the noncombat queue

## Important IOTMs

| IOTM | Why it matters |
|---|---|
| closed-circuit pay phone | With Monodent, shadow-rift fights allow free sea lasso training. |
| Archaeologist's Spade | With Monodent and no pay phone, you can lasso train for free in the Skeleton Store. |
| CyberRealm keycode | Free Mom quest. |
| cursed monkey's paw | Free sea lassos and sea cowbells for the seahorse taming instead of farming them. |
| Book of Facts | Just the Facts wishes and Monster Habitats copy chains cut the adventures needed to find Mom in The Caliginous Abyss. |
| patriotic eagle (hatchling) | Patriotic Screech in combination with CyberRealm. |

Useful but relatively strict on item requirement Ploop alternative for this script: https://github.com/UtoTurtMcGurt/LoopTheSea

If you are having the issue of it getting caught on the initial NC, there is nothing that can be done right now. You have to hit it manually or add ``visit_url("main.php"); run_choice(1);`` to the end of your preascension script.


Useful skills and iotms and stuff: https://docs.google.com/spreadsheets/d/1bAZj17ZUb9cd4V1Nnda8--SiTlJvGQZWJvYz5CUA8G4/edit?usp=sharing

## Items to add support for

- Folder Holder

## Absorbed codMaster integration (2026-10-29)

The `main` branch now declares `don_custom_functions` (and its `don-ash-lib` dependency) for the shared `don_codmaster_lib.ash` gem API. `UnderTheSea sea-start status` displays the saved `data/cod_master/saves/spell.txt` configuration without equipping or rewriting it. `UnderTheSea sea-start codpiece spell` equips that preset only on explicit request. `UnderTheSea sea-start codpiece-save name` captures mounted gems to a new file and refuses to overwrite existing files; use `codMaster snapshot spell` for a confirmed overwrite. Default sea-start, normal Sea gameplay, and postloop pearl-loading logic are unchanged.

Do not install old standalone `codMaster` beside the absorbed `don_custom_functions` script: they provide the same executable filename. Back up `data/cod_master/saves/`, resolve the conflicting old checkout after verification, and preserve all personal presets. No player saves are committed to Git.
