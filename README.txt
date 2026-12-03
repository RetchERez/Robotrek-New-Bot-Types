Robotrek: New Bot Types v1.1

Three selectable robot classes with stronger weapon specialties and
permanent combat traits, using the original Robotrek sprites and artwork

Download: https://github.com/RetchERez/Robotrek-New-Bot-Types/releases/tag/v1.1

WHAT CHANGED IN v1.1

- Stronger weapon specialties that also affect RUN programs
- Infiltrator permanently takes 20% more enemy attack damage
- Juggernaut permanently takes 20% less enemy attack damage
- Hunter gun recovery takes 20% longer, including full-gauge programs
- Purchase previews show the new weapon rates, damage traits and movement
- Existing typed v1.0 battery saves retain their classes and allocated stats

CHOOSE YOUR ROBOT

                    SWORD/MELEE    GUN/LASER    BOMB
INFILTRATOR             1.35x        0.65x      0.65x
HUNTER                  0.75x        1.40x      0.75x
JUGGERNAUT              1.00x        0.65x      1.25x

Rates multiply damage calculated by the original game. Enemy defenses,
misses, criticals and the native 999 damage cap still apply

INFILTRATOR - Blue
- Mobile melee specialist with one extra tile of battle movement
- Swords hit hard; guns and bombs are weaker backup options
- Takes 20% more damage from direct enemy attacks throughout the game
- Guard and Energy upgrades remain useful, but do not remove this penalty
- Try two swords for offense or a right-arm sword and left-arm shield

HUNTER - Green
- Ranged specialist with stronger guns and lasers
- Normal battle movement; melee and bombs are weaker backup options
- Gun attacks take 20% longer to recover than the same native action
- The delay applies once to a gun-containing RUN, including a full gauge
- Charge upgrades still shorten recovery; non-gun actions keep native timing
- Try two guns for offense or a right-arm gun and left-arm shield

JUGGERNAUT - Red
- Durable bomb specialist with ordinary melee as a useful backup
- Takes 20% less damage from direct enemy attacks throughout the game
- Moves one fewer tile in battle; guns are weaker backup options
- Try a back bomb, right-arm sword, left-arm shield and boots
- Invest in Charge as well as Energy and Guard

Damage received traits affect direct enemy attacks after normal defense
They do not change healing, poison/status damage or self-cost effects
Hunter's recovery delay changes time, not the native 12-unit program limit
Small rounding differences are possible because the game uses whole numbers

Starting minimums    Energy  Power  Guard  Speed  Charge
INFILTRATOR             21      5      2      8       4
HUNTER                  21      8      4      4       3
JUGGERNAUT              24      6      7      2       1

Each class starts with 40 total points. These are permanent minimums
Develop and redistribute points above them as your robots grow

You can own one of each class. Owned choices are greyed out: you can
highlight them to inspect their preview, but confirmation does nothing
Original purchase prices remain 2,000 / 3,000 / 4,000 GP for successive bots

Class names appear in status, roster, equipment, Program/Skill and
stat-allocation/body-color screens. The purchase preview shows damage
rates and movement. TAKES 1.20X / TAKES 0.80X mean enemy attack damage
GUN WAIT 1.2X means longer gun recovery. MOVE +1 / -1 mean tiles

EQUIPMENT AND PROGRAM GUIDE

Opening gear is one Sword1, Shot1, Bomb1 and Boots1 per robot
Dual swords or dual guns require a spare weapon or an equipment transfer
Use equipment available in your current chapter rather than waiting for
a particular late-game item

R = right arm, L = left arm, X = back weapon
These letters select equipment slots, not fixed weapon families
With two swords, RL uses melee; with two guns, RL uses guns

INFILTRATOR
- Try RR or RRR with a right-arm sword when recovery costs fit
- Try RL when both arms hold swords
- Keep a shield available when incoming damage is too dangerous
- Use movement to reach the right target and avoid unnecessary exposure

HUNTER
- Try RR or LL with a gun in the corresponding arm
- Try RL with two guns; costly lasers may need a shorter recipe
- Keep a short attack available so every choice is not a long recovery
- Range is valuable, but position carefully before committing to a burst

JUGGERNAUT
- Try X for a single-bomb program
- Try RX when the melee part can reach the target
- Keep boots equipped and plan around the shorter movement range
- Do not rely on XX when two bombs cost 16: the native gauge holds 12

At the R&D machine, choose Program, select a robot and choose Skill
Enter the commands, confirm and name the program. In battle, use RUN
The RUN list has two columns; move right to reach the second column
The program screen must accept the recipe with your actual equipment

Weapon rates apply to normal and programmed attacks. Mixed RUN programs
blend the effective contributions of their actual equipped weapon families
The class modifier is applied once, rather than multiplied per command
Hunter's delay applies once when a completed program contains a gun
Support/status effects retain their native behavior

INSTALLATION

- Extract Robotrek_New_Bot_Types_v1.1.zip
- Supply a clean, unheadered Robotrek (USA) ROM of 1,572,864 bytes
- Apply Robotrek_New_Bot_Types_v1.1.bps using a BPS-compatible patcher
- Apply the patch to the clean game, including when upgrading from v1.0
- Save the patched ROM separately and open it in your emulator
- Start a new game to choose your robots normally, or transfer a battery save

The ZIP contains only the BPS patch and README.txt. No game ROM is included
This patch targets Robotrek (USA); Japanese Slap Stick translations require
a separate compatibility port

UPGRADING AND EXISTING SAVES

Back up your save first. Typed v1.0 battery saves use the same format
Copy the battery save to the new ROM's save name/location as required by
your emulator, then use Continue. Existing classes gain the v1.1 combat
traits without changing allocated stats, equipment, names or programs
Use a battery save rather than an old savestate to transfer progress

Existing untyped vanilla robots display UNKNOWN and retain native behavior
Older private R42-R44 Dark Signal saves need the separate conversion tool
in the GitHub repository. They must not be loaded expecting automatic
class transfer. Conversion resets already-damaged third-robot skills 3-6
and their names; lost data cannot be reconstructed

TESTING AND LIMITS

v1.1 checks cover native normal and pure/mixed RUN damage, direct enemy
damage and healing/status exemptions, Hunter recovery including full12
and Charge boundaries, native purchases/owned-choice blocking, class
menus, battery Save and cold Continue with all program slots and names
Early and middle-game role battles and prepared late-game attack/recovery
checkpoints were used. Late test strategies also produced losses on both
v1.0 and v1.1; these checks do not establish full late-game balance
Independent rebuild, patch application, checksums and release contents
are verified. Recovery timing can differ by one frame after rounding

Representative tests do not replace a continuous full playthrough
Every possible weapon, program, allocation and encounter is not covered
Report problems with your ROM version, emulator, equipment, program and
a battery save when possible

VERIFY YOUR FILES

Clean ROM SHA256
1e2ded7b1e350449b7a99b7ec414525e4b9b086c416deeee5eb3e48e032c46bd

Patched ROM SHA256
01d6d6bf3aa6b767c6f2ae47e83a3932694eb450333221be3dd4dd68aef572cf

BPS patch SHA256
ad46b5f285d314d7a494bddcf301771b6cfc8ec347b8a2845e1c5844a82b4ccf

The native ROM title is NEW BOT TYPES V1.1
