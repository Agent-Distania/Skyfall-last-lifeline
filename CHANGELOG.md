# Changelog

All notable changes to **SKYFALL: LAST LIFELINE** are documented here.

## [v1.1] - Initial repaired release

### Added
- Northglass wreck location shown on the minimap.
- Improved save-data recovery and validation.

### Changed
- Save values and equipment are normalized when loading, helping recover from malformed save data.
- Off-screen scenery is culled to improve performance.

### Fixed
- Enemy projectiles no longer damage other enemies.
- Primary weapon splash damage corrected.
- Clusterburst Pod now splits into five projectiles.
- Arc Harpoon chain effect corrected.
- Rail Lance piercing and area damage corrected.
- Respawn callbacks are cleared and deduplicated during transitions.

### Known issues
- Thermal Spear does not yet have its lingering impact effect.
- Pulse Bomb does not yet travel in an arc.
- Gunship handling, weapons, touch controls, balance, visuals, and mobile performance still need hands-on playtesting.
