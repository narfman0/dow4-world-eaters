# World Eaters for Dawn of War IV

A faction pack for [DoW4 Factions](https://github.com/narfman0/dow4-factions): **World Eaters** as its own entry in the
skirmish lobby, playing on the Space Marines rules. Single-player skirmish only.

**Status:** experimental. It loads, shows its own models, and its AI won its check match; nobody has played it by hand yet.

<!-- base -->
<!-- /base -->

## Commanders

| Commander | Rules of | |
|---|---|---|
| Angron | `unit_spm_primarch_lion` | The Red Angel, Daemon Primarch of Khorne (Primarch rules). |
| Lord of Khorne | `unit_spm_termcptuniq_default` | Axe and fury at the head of the warband (Terminator Captain rules). |
| Daemon Prince of Khorne | `unit_spm_chflibruniq_default` | Raised by slaughter (Chief Librarian rules). |
| Blood Apostle | `unit_spm_chaplainuniq_default` | Preaches the red creed (Chaplain rules). |
| Skull Hunter | `unit_spm_phoboscptuniq_default` | Takes the heads that matter (Phobos Captain rules). |

## Units

| World Eaters | Space Marines unit it is a twin of |
|---|---|
| Jakhals | `unit_spm_infiltrat*` |
| World Eaters Legionaries | `unit_spm_intercessor*` |
| Burners | `unit_spm_infernus*` |
| Khorne Berzerkers | `unit_spm_asintercessor*` |
| Raptors | `unit_spm_asintjumppack*` |
| Possessed | `unit_spm_bladeguard*` |
| Autocannon Havocs | `unit_spm_eliminator*` |
| Havocs | `unit_spm_eradic*` |
| Red Butchers | `unit_spm_terminator*` |
| Bloodcrushers | `unit_spm_outrider*` |
| Khorne Dreadnought | `unit_spm_dreadnoughtrdm*` |
| Blood Slaughterer | `unit_spm_invictor*` |
| Chaos Predator | `unit_spm_gladiator_reaper*` |
| Chaos Vindicator | `unit_spm_gladiator_valiant*` |
| Chaos Land Raider | `unit_spm_repulsorexec*` |
| Angron | `unit_spm_primarch*` |
| Lord of Khorne | `unit_spm_termcptuniq*` |
| Daemon Prince of Khorne | `unit_spm_chflibruniq*` |
| Blood Apostle | `unit_spm_chaplainuniq*` |
| Skull Hunter | `unit_spm_phoboscptuniq*` |

## Buildings

| World Eaters | Space Marines building it is a twin of |
|---|---|
| Desecrated Stronghold | `bdg_spm_hq*` |
| Chaos Temple | `bdg_spm_production1*` |
| Machine Pit | `bdg_spm_production2*` |
| Daemon Pit | `bdg_spm_production3*` |
| Sacrificial Circle | `bdg_spm_researchcenter*` |
| Warp Gate | `bdg_spm_redeployment*` |
| Dreadclaw | `bdg_spm_droppod*` |
| Listening Post | `bdg_spm_listeningpost*` |
| Plasma Generator | `bdg_spm_powergenerator*` |
| Power Node | `bdg_spm_powernode*` |
| Heavy Bolter Turret | `bdg_spm_turretsmall*` |
| Hellfire Tower | `bdg_spm_turretlarge*` |

## Install

1. Install the DoW4 Factions plugin (see its README).
2. Copy this repository's `pack/` folder to `BepInEx/plugins/DoW4Factions/packs/wea/`.
3. Pick **World Eaters** in the skirmish lobby's faction list.

## What is in this repository

Data tables only: identifiers, donor links, names and numbers (`pack/*.json`), MIT licence. No models,
pictures or audio are included or distributed. `mapping.json` and `voices.json` describe which model and
voice set go with which unit; the files themselves are built locally with the DoW4 Factions tools from art
you already have and stay on your machine.

Unofficial fan project. Warhammer 40,000 and Dawn of War are trademarks of Games Workshop; Dawn of War IV
is by KING Art Games.

## Screenshots

<!-- shots -->
<!-- /shots -->

## State on 2026-12-28

- **Models:** 37 of 37 photographed in the last tour.
- **Skirmish AI:** check match **won** (this faction on VeryHard with two stock allies against three VeryEasy opponents, one map).
- **Resource:** **Blood Tithe**: Khorne cares not from whence the blood flows: every death counts, their own as well.
- **Buildings** are the Chaos Space Marines' in this legion's colours.

Not tested: playing it by hand, the HUD colour, voices by ear, animations judged in motion, stratagem and ability names on screen, other maps, matches between two Chaos factions.
