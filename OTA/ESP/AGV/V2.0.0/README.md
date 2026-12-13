# AGV MCU 2.0.0（链路验证用）

- 文件：`BT_INO_AGV.ino.bin`
- 大小：1,286,560 B
- SHA256：`9aae2e5331c961fc4724c8e20570cc8a601e34c71eb1aa3ed71f369ced65ba89`
- 编译时间：2026-12-08 20:13
- 版本来源：编译快照 `build/sketch/FirmwareVersion.h` → MAJOR=2 MINOR=0 PATCH=0

## 用途与限制

**只用于验证 Gitee 下载链路可达性**（HTTP 200 / Content-Length / Content-Type）。

⚠ 该 bin **不含本轮 OTA 版本治理改动**，且 AGV 闸门尚未前置到 `gb_system_is_ot_aing_flag=true` 之前。

固件端当前编译常量指向 `V2.0.4/`，因此设备**不会**从本目录取包；本目录仅为链路验证与历史归档。
