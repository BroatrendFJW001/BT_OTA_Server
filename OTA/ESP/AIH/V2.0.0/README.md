# AIH MCU 2.0.0（链路验证用）

- 文件：`BT_INO_AIH.ino.bin`
- 大小：1,584,912 B
- SHA256：`a92995437881133ec7a20c305d4ff081364e614c478e1ef7f8f2e5b705fa9952`
- 编译时间：2026-12-10 22:25
- 版本来源：编译快照 `build/sketch/FirmwareVersion.h` → MAJOR=2 MINOR=0 PATCH=0

## 用途与限制

**只用于验证 Gitee 下载链路可达性**（HTTP 200 / Content-Length / Content-Type）。

⚠ 该 bin **不含本轮 OTA 版本治理改动**：无 HTTPS 主源、无整数三元组闸门、无 NVS 版本持久化。
用它做 OTA 升级，升级后固件仍是旧的闸门逻辑（`toFloat` + `<=`），会把 `V1.9 → V1.10` 误判为降级。

固件端当前编译常量指向 `V2.1.2/`，因此设备**不会**从本目录取包；本目录仅为链路验证与历史归档。
