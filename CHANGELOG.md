---
changelogVersion: 1
plugin: "visduo_ais-seedance-video-t1"
version: "1.5.0"
locale: "en"
translations:
  zh-CN: CHANGELOG.zh-CN.md
---
# Changelog

## [1.5.0]

### Added

- Support `doubao-seedance-2-6-261215` (720p, 1080p, 4k) and `doubao-seedance-2-6-flash-261215` (720p, 1080p), both with a 30-second maximum duration and reference video input.
- Add dedicated 2.6 and 2.6 flash usage profiles without a 480p price tier.

### Changed

- Reject `draft` mode and `draft_task` references for both Seedance 2.6 models, which do not support the 2.5 draft workflow.

### Migration

- Set prices for `doubao-seedance-2-6-261215` at 720p, 1080p and 4k, and for `doubao-seedance-2-6-flash-261215` at 720p and 1080p before use; neither model has a 480p tier.
