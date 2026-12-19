# GrimWorld 40,000 - Dead Men [Unofficial Continuation]

For the most up-to-date information regarding migration progress, planned features, compatibility fixes, known issues and upcoming development, please consult the [GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2). The development board is the primary source for current development status across the GrimWorld collection.

![GrimWorld Dead Men](About/Preview.png)

![RimWorld](https://img.shields.io/badge/RimWorld-1.7-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Status](https://img.shields.io/badge/Status-Active_Development-green)
![Continuation](https://img.shields.io/badge/Continuation-Unofficial-yellow)
![License](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey)

## About

Dead Men brings the Death Korps of Krieg to the Astra Militarum
of Hammer of the Imperium: a Krieg faction, its soldiers and
their equipment, and a scenario of its own.

"Grab your shovels, its Krieg-in' time!"

This independently maintained unofficial continuation by
Harrow Krodarius preserves and restores the work of the
Original GrimWorld Team for RimWorld 1.7.

## Content

- The Death Korps NPC faction, with its own raid, guard and
  settlement groups.
- Pawn kinds: conscripts, troopers, sergeants, grenadiers,
  engineers, officers and commissars.
- Apparel: Death Korps uniform, guard, grenadier, engineer,
  officer and commissar helmets, grenadier and engineer armour,
  officer cuirass and coats, commissar coat and uniform, and
  Death Korps and engineer webbing.
- Weapons: Lucius no.98 lasgun, Lucius MK IIIa lascarbine,
  Lucius Hellgun type XIV, Lucius MK 22c shotgun, grenade
  launcher MK VI and the trench shovel.
- The Last Line scenario, with its own player faction: two
  Krieg guardsmen alone on a hostile world.

Research projects, workbenches and the weapon, apparel and
pawn kind bases come from Hammer of the Imperium.

The migration preserves the existing content and does not
introduce new gameplay balance changes.

## Development Status

| Property | Status |
| --- | --- |
| Supported RimWorld version | 1.7 |
| Module version | 1.0.0 release candidate |
| Module type | Content-only active distribution |
| Local compilation | Not required |
| Repository organization | Complete |
| Technical migration validation | Passed within documented scope |
| Development integration | Technical validation and remote staging integration complete; release permissions remain under maintainer responsibility |
| Workshop release | Pending collection release readiness |

Historical RimWorld 1.6 files remain preserved but are not
actively maintained or newly validated.

## Requirements

| Dependency | Requirement |
| --- | --- |
| RimWorld 1.7 | Required |
| Vanilla Expanded Framework | Required |
| GrimWorld Framework | Required |
| Core Imperialis | Required |
| Hammer of the Imperium | Required |
| Harmony | Required through Framework |
| Combat Extended | Optional compatibility |

All four mod requirements are explicitly declared as module
dependencies.

Module release versions are informational and independently
maintained. No exact or minimum GrimWorld dependency version
restrictions are enforced by this module.

Package ID: `Grimworld.DeadMen`

## Installation

Install the maintained GrimWorld repositories inside the
RimWorld Mods directory.

Recommended foundational load order:

1. Harmony.
2. RimWorld and installed official expansions.
3. Vanilla Expanded Framework.
4. GrimWorld Framework.
5. Core Imperialis.
6. Hammer of the Imperium.
7. Dead Men.

Use compatible development or release revisions of the collection.

Do not enable the original and continuation versions of the
same module simultaneously, as they retain the same package ID.

Back up existing saves before changing installed mod versions.

### Steam Workshop

The original Workshop publication identifier has been removed
from the continuation's active metadata.

No new continuation Workshop publication is announced here.

The initial collection-wide release belongs to Phase 02 and
remains subject to collection acceptance and applicable
redistribution permissions.

## RimWorld 1.7 Migration

### Abhumans References

The Death Korps faction contained optional Ratling and Ogryn
xenotype weights and Ogryn and Ratling pawn entries that only
applied when the external Abhumans mod was active. That mod
supports RimWorld 1.5 at most and is incompatible with the
current Vanilla Expanded Framework, and Hammer of the Imperium
already retired its Abhumans integration for 1.7.

These eleven entries were removed from the 1.7 faction. All
other faction weights are unchanged, and the historical 1.6
files keep them.

### Repository Standardization

- Declared the GrimWorld Framework dependency, which the
  original metadata did not list.
- Declared the Vanilla Expanded Framework dependency, whose
  scenario class the module already used.
- Established explicit Framework, Core and Hammer dependencies
  pointing at the maintained repositories.
- Removed the stale load-after entry and commented-out
  dependency for the retired CVN framework.
- Preserved the original module package ID.
- Added native independent module version metadata.
- Removed the original Workshop publication identifier.
- Relocated 207 shared textures to Common/Textures, loaded
  through a new loadFolders.xml for 1.6 and 1.7.
- Added UTF-8/LF text rules and a standard .gitignore.

All relocated assets remain byte-identical. Texture paths
and definition identifiers remain unchanged.

## Repository Structure

    Dead-Men/
    |-- 1.6/
    |-- 1.7/
    |   `-- Defs/
    |       |-- Faction/
    |       |-- ScenarioDef/
    |       `-- ThingDefs_Misc/
    |-- About/
    |-- Common/
    |   `-- Textures/
    |-- loadFolders.xml
    |-- BUILDING.md
    |-- LICENSE
    |-- NOTICE.md
    |-- README.md
    `-- ROADMAP.md

## Validation

### Original Runtime Baseline

The original module passed startup acceptance with no error
markers.

Run ID: `180aa76d14b4464c8b89adfbee5c04f8` (33 passed, 0 failed).

### Automated Runtime Acceptance

Using the same profile (Harmony, RimWorld and official
expansions, Vanilla Expanded Framework, Vanilla Expanded
Security, Vehicle Framework, GrimWorld Framework, Core
Imperialis, Hammer of the Imperium and Dead Men):

| Validation | Result |
| --- | --- |
| Runtime checks | 37/37 |
| Detected error markers | 0 |
| Native process exit code | 0 |
| Fresh native game log | Collected |
| Protected distributions | Unchanged |
| Original saves and configuration | Unchanged |

Run ID: `f4785719bc36429ba8dffdbaa6f0a42f`.

### Manual Gameplay and Save Acceptance

An 11-item gameplay and save/reload checklist was completed in
the maintainer's full 365-mod list, including Combat Extended.

| Test scope | Result |
| --- | --- |
| Research and crafting | Passed |
| Death Korps faction and raids | Passed |
| Krieg apparel on several body types | Passed |
| Weapons and the engineer's Combat Extended loadout | Passed |
| The Last Line scenario | Passed, without Combat Extended starting ammunition |
| Save and reload | Passed |

The native Player.log from the session contained no errors
naming Dead Men definitions.

Manual gameplay observations are tester-reported. Technical
acceptance applies only to the tested distributions, profiles
and scenarios.

## Known Limitations

The following areas remain outside the completed migration scope:

- Gameplay without Combat Extended.
- Under Combat Extended, The Last Line starts without lasgun
  ammunition: Combat Extended's own Dead Men patch adds the
  ammunition to Hammer of the Imperium's scenarios instead
  (tracked for a later compatibility task).
- In The Last Line, the colonists arrive wearing the scenario
  gear but carry weapons from their pawn kind; the scenario
  weapons arrive as separate items.
- Unused original textures are preserved but not loaded by any
  definition.
- Broader third-party mod compatibility.
- Historical save compatibility outside the tested colony.
- Final collection-wide redistribution and release review.

## Development

Dead Men's active distribution is content-only.

No local C# compilation is required. See [BUILDING.md](BUILDING.md)
for development and validation procedures.

The shared technical functionality belongs in GrimWorld Framework.
Shared Imperial resources and definitions belong in Core Imperialis.
Astra Militarum bases, research and workbenches belong in Hammer
of the Imperium.

Dead Men owns its Death Korps faction, pawn kinds, apparel,
weapons and scenario.

See [ROADMAP.md](ROADMAP.md) for the module development scope.

## Credits and Licensing

Full credit for the original content belongs to the Original
GrimWorld Team and its respective contributors.

Original contributor names are preserved in [NOTICE.md](NOTICE.md).

The Original GrimWorld Team publishes its modules under Creative
Commons Attribution-NonCommercial-ShareAlike 4.0 International.

Material covered by that license remains subject to its terms.
Continuation adaptations of that material use the same license
to the extent that the maintainer holds the necessary rights.

See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).

This does not establish blanket permission for third-party
assets, historical assemblies or underlying intellectual property.

## AI-Assisted Development

AI-assisted tools are used during development, including code analysis, troubleshooting, implementation assistance, documentation and testing.

All changes remain subject to maintainer review and appropriate validation. The maintainer remains responsible for development decisions and published releases.

AI assistance does not alter the ownership or attribution of original contributions.

## Project Links

- [Original Dead Men repository](https://github.com/GrimWorld-40-000/Dead-Men)
- [Original Workshop publication](https://steamcommunity.com/sharedfiles/filedetails/?id=3550734583)
- [Dead Men continuation](https://github.com/HarrowKrodarius/Dead-Men)
- [Migration task GW-007](https://github.com/HarrowKrodarius/Dead-Men/issues/1)
- [GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework)
- [Core Imperialis](https://github.com/HarrowKrodarius/Core-Imperialis)
- [Hammer of the Imperium](https://github.com/HarrowKrodarius/Hammer-of-the-Imperium)
- [Development Board](https://github.com/users/HarrowKrodarius/projects/2)
- [Collection roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/ROADMAP.md)
- [Collection compatibility](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/staging/COMPATIBILITY.md)

## Disclaimer

This non-commercial community continuation is unofficial
and is not affiliated with, sponsored by or endorsed by the
Original GrimWorld Team, Ludeon Studios or Games Workshop.

Warhammer 40,000 and associated intellectual property belong
to their respective rights holders.

Public distribution remains subject to applicable permissions.

---

**Preserve. Restore. Modernize. Expand.**

*Unofficially continued by Harrow Krodarius.*
