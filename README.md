# Robotrek: New Bot Types v1.1

Three selectable classes for **Robotrek (USA)**, with distinct weapon specialties, permanent advantages and penalties, and class labels throughout the native menus.

**[Download v1.1](https://github.com/RetchERez/Robotrek-New-Bot-Types/releases/download/v1.1/Robotrek_New_Bot_Types_v1.1.zip)** | [Plain-text guide](README.txt) | [Release notes](RELEASE_NOTES.md) | [RetroGameTalk BBCode](docs/RetroGameTalk_BBCode.txt)

## Classes

| Class | Melee | Gun/laser | Bomb | Permanent strength | Penalty |
|---|---:|---:|---:|---|---|
| **INFILTRATOR** (blue) | 1.35x | 0.65x | 0.65x | +1 movement tile | Takes 20% more enemy attack damage |
| **HUNTER** (green) | 0.75x | 1.40x | 0.75x | Ranged burst damage | Gun recovery takes 20% longer |
| **JUGGERNAUT** (red) | 1.00x | 0.65x | 1.25x | Takes 20% less enemy attack damage | -1 movement tile |

Weapon rates affect ordinary attacks and RUN programs. Mixed programs use the effective contributions of their actual weapon families; the modifier is applied once. Hunter receives one timing penalty per gun-containing program, including full-gauge actions. Native Charge upgrades still work, the program limit stays at 12, and recovery can differ by one frame after rounding.

Damage-received traits affect direct enemy attacks after native defense. Healing, poison/status damage and self-cost effects retain normal behavior. Native misses, criticals and the 999 damage cap remain.

Starting floors remain **21/5/2/8/4**, **21/8/4/4/3**, and **24/6/7/2/1** for Energy/Power/Guard/Speed/Charge. Each totals 40. You can grow and redistribute points above these permanent minimums.

You can own one of each class. Owned purchase choices are greyed out and cannot be confirmed, but their previews remain available. Native purchase prices are **2,000 / 3,000 / 4,000 GP**.

## Screenshots

| Selection | Roster | Battle |
|---|---|---|
| ![Selection](docs/screenshots/01-class-selection.png) | ![Roster](docs/screenshots/02-three-class-roster.png) | ![Battle](docs/screenshots/06-opening-battle.png) |

| INFILTRATOR | HUNTER | JUGGERNAUT |
|---|---|---|
| ![INFILTRATOR](docs/screenshots/03-infiltrator-status.png) | ![HUNTER](docs/screenshots/04-hunter-status.png) | ![JUGGERNAUT](docs/screenshots/05-juggernaut-status.png) |

| Program | Dual swords | Dual guns |
|---|---|---|
| ![Program](docs/screenshots/07-program-class-label.png) | ![Dual swords](docs/screenshots/08-infiltrator-dual-swords.png) | ![Dual guns](docs/screenshots/09-hunter-dual-guns.png) |

| Allocation | Hunter preview | Juggernaut preview |
|---|---|---|
| ![Allocation](docs/screenshots/10-juggernaut-allocation.png) | ![Hunter preview](docs/screenshots/11-hunter-preview.png) | ![Juggernaut preview](docs/screenshots/12-juggernaut-preview.png) |

Native emulator captures; original graphics and editable default colors. The dual-weapon examples use prepared transfers of already-owned gear.

## Equipment and programs

**INFILTRATOR**: Two swords for offense, or a right-arm sword and left-arm shield for protection; keep boots equipped. RR or RRR with a right-arm sword; RL with two swords when the recipe fits.

**HUNTER**: Two guns for offense, or a right-arm gun and left-arm shield; invest in Charge to shorten recovery. RR or LL with the corresponding gun; RL with dual guns; costly lasers may need a shorter recipe.

**JUGGERNAUT**: Back bomb, right-arm melee weapon, left-arm shield and boots; improve Charge alongside durability. X for a bomb; RX when the melee part can reach; XX can exceed the native 12-unit limit.

**R = right arm, L = left arm, X = back weapon**. Opening gear gives each robot one sword, gun, bomb and pair of boots; dual setups require spares or transfers. At the R&D machine choose Program, select the robot, choose Skill, enter a recipe and name it. Select it from RUN in battle; move right for the second list column.

Keep short programs available, check range and equipment costs, and raise Energy/Guard as well as offense. Expensive lasers may need shorter recipes; two bombs can exceed the native 12-unit limit.

## Install or upgrade

- Extract [the v1.1 ZIP](https://github.com/RetchERez/Robotrek-New-Bot-Types/releases/download/v1.1/Robotrek_New_Bot_Types_v1.1.zip)
- Supply a clean, unheadered Robotrek (USA) ROM of exactly 1,572,864 bytes
- Apply the BPS to the clean game, including when upgrading from v1.0
- Save the patched game separately and open it in your emulator
- Back up your battery save and copy it to the new ROM save name/location to continue

The ZIP contains exactly the BPS patch and README.txt. No game ROM is included. Japanese Slap Stick translation patches need a separate port.

Typed v1.0 battery saves use the same class format and keep allocated stats, programs, names and equipment. Use battery saves rather than old savestates. Untyped robots remain UNKNOWN with native behavior. Earlier R42-R44 private builds need the [optional conversion instructions](docs/save-conversion.txt).

## Testing and limits

v1.1 checks cover native normal and pure/mixed RUN damage, direct enemy damage and healing/status exemptions, Hunter recovery including full12 and Charge boundaries, native purchases/owned-choice blocking, class menus, battery Save and cold Continue with all program slots and names Early and middle-game role battles and prepared late-game attack/recovery checkpoints were used. Late test strategies also produced losses on both v1.0 and v1.1; these checks do not establish full late-game balance Independent rebuild, patch application, checksums and release contents are verified. Recovery timing can differ by one frame after rounding. A continuous full playthrough and every possible weapon, program, stat allocation and encounter remain untested.

## File verification

Clean ROM SHA256: `1e2ded7b1e350449b7a99b7ec414525e4b9b086c416deeee5eb3e48e032c46bd`

Patched ROM SHA256: `01d6d6bf3aa6b767c6f2ae47e83a3932694eb450333221be3dd4dd68aef572cf`

BPS SHA256: `ad46b5f285d314d7a494bddcf301771b6cfc8ec347b8a2845e1c5844a82b4ccf`

---

Unofficial fan project. Ownership, reuse and warranty: [legal notice](LEGAL.md)
