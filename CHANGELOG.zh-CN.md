---
changelogVersion: 1
plugin: "visduo_ais-seedance-video-t1"
version: "1.5.0"
locale: "zh-CN"
---
# Changelog

## [1.5.0]

### Added

- 支持 `doubao-seedance-2-6-261215`（720p、1080p、4k）和 `doubao-seedance-2-6-flash-261215`（720p、1080p），最长 30 秒，支持参考视频输入。
- 新增 2.6 与 2.6 flash 专属计费配置，不包含 480p 价格档位。

### Changed

- 对两款 Seedance 2.6 模型拒绝 `draft` 样片模式和 `draft_task` 引用，2.6 不支持 2.5 的样片工作流。

### Migration

- 使用前请为 `doubao-seedance-2-6-261215` 设置 720p、1080p、4k 价格，为 `doubao-seedance-2-6-flash-261215` 设置 720p、1080p 价格；两款模型都没有 480p 档位。
