# Changelog

## [Unreleased] — from d65e0c5 to 8cd2d18 (2026-11-29)

### Changed
- The default minimum strength for "also bought" suggestions is raised from 5 to 20, so only products bought together more often are suggested. Sites relying on the old default will see fewer suggestions unless they set `minimum_strength` themselves.
- The fallback used when `minimum_strength` is not numeric now follows the configured default instead of a separate hard-coded value.
- The "Also Bought Products" grid in the CMS now uses the standard product grid configuration as-is; it no longer strips out the archive action and the "add existing" autocompleter.
- Database indexes on the also-bought join table are now set up when the database is built (`dev/build`) rather than via default-records handling.

### Fixed
- The index meant for the "percentage added afterwards" column was registered under a wrong name (`UserAddedAfterwards`); it is now named after the column it covers.

### Removed
- Unused imports of the delete-action grid component.

### Dependencies
- `sunnysideup/ecommerce`: constraint changed from `*` to `5.x-dev` (aligns the module with Silverstripe 5 versions of the Sunnysideup packages).

### ⚠️ Review carefully
- Database: the index set changes (renamed `PercentageAddedAfterwards` index; indexes now created in `augmentDatabase`). Run `dev/build` after deploying and check the old `UserAddedAfterwards` index name, if present, is not left behind.
- Behaviour: the strength threshold jump from 5 to 20 can noticeably reduce the "also bought" products shown on the front end.
- CMS: the also-bought grid may now expose archive and "add existing" actions to editors.
- Dependency: `sunnysideup/ecommerce` is pinned to the `5.x-dev` development branch, which is unstable and not reproducible, and rules out use with other major versions.


To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
