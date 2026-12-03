---
changelogVersion: 1
plugin: "visduo_ais-seedance-video-t1"
version: "1.4.1"
locale: "zh-CN"
---
# Changelog

## [1.4.1]

### Added

- `doubao-seedance-2-5-260628` 模型支持生成 4k 视频，并按 4k 分辨率档位计费。

### Migration

- 使用 4k 前，请为 `doubao-seedance-2-5-260628` 的 `resolution=4k` 设置价格；其他分辨率的价格保持不变。
