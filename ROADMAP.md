# Dead Men Development Roadmap

The collection-wide development plan is maintained in
[GrimWorld Framework](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md).

The authoritative live task tracker is the
[GrimWorld Development Board](https://github.com/users/HarrowKrodarius/projects/2).

## Phase 01 - Restoration (complete)

Task: GW-007.

Completed within the documented technical scope:

- Original runtime baseline investigation.
- Dependency and metadata standardization, including the
  previously missing GrimWorld Framework and Vanilla Expanded
  Framework dependencies.
- Removal of references to the discontinued Abhumans
  integration from the faction.
- Shared texture loading through Common.
- Text and ignore rules.
- Native independent module version metadata.
- Automated startup runtime acceptance.
- Gameplay and save/reload testing in a full mod list.

## Compatibility Notes

The collection-wide compatibility checks before the release are
complete, with documented limitations; see
[README.md](README.md) and the central roadmap. Topics noted
during the restoration of Dead Men:

- Gameplay without Combat Extended.
- Combat Extended starting ammunition for The Last Line
  scenario, whose Combat Extended patch currently targets
  Hammer of the Imperium's scenarios instead.
- Combat Extended spare ammunition for Death Korps pawn kinds
  other than the engineer, together with Hammer of the Imperium.
- Other applicable official DLC functionality.

## Phase 02 - Initial Workshop Release (complete)

Version 1.0.0 was released on 2026-12-22:
[Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3860694933),
part of the [GrimWorld Unofficial collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3860700249).

The original Workshop publication identifier must not be reused.

## Post-Release Development

Potential future work includes:

- Using preserved unused artwork where it fits.
- Further compatibility improvements.

The order of new work across the collection is in the
[central roadmap](https://github.com/HarrowKrodarius/GrimWorld-Framework/blob/main/ROADMAP.md#current-order-of-work).

All future development remains subject to the central roadmap,
technical feasibility and applicable permissions.
