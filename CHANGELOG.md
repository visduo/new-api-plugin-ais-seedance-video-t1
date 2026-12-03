---
changelogVersion: 1
plugin: "visduo_ais-seedance-video-t1"
version: "1.4.1"
locale: "en"
translations:
  zh-CN: CHANGELOG.zh-CN.md
---
# Changelog

## [1.4.1]

### Added

- Generate 4k videos with the `doubao-seedance-2-5-260628` model and bill them at the 4k resolution tier.

### Migration

- Set a price for `doubao-seedance-2-5-260628` at `resolution=4k` before using the new resolution; prices for existing resolutions are unchanged.
