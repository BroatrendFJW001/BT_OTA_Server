# BT OTA 内容仓（OTA Server）

授精机器人（AIH / AGV）固件与彩屏升级包的**发布仓**，与代码仓分离：代码仓不放 bin，本仓只放可下载产物。

## 通道选型（2026-12-13 实测结论）

| 通道 | 实测结果 | 结论 |
|---|---|---|
| `raw/main/<path>` | 302 → `raw.giteeusercontent.com?signature=` → 200，但 **`Transfer-Encoding: chunked`、HEAD/GET/Range 均无 `Content-Length`** | ❌ 固件取不到尺寸、算不出进度、裸流带 chunk 帧 → **不作下载源** |
| `releases/download/<tag>/<file>` | 302 → `attach_files/…/download` → 302 → `foruda.gitee.com/…?token=` → **200 + `Content-Length` + `application/octet-stream`**，sha256 与源文件一致 | ✅ **主通道**，固件零改码可用 |

**结论：OTA 主源一律走 Release 附件，tag 即版本。**

## 发布流程

1. 编译产出 `BT_INO_AIH.ino.bin` / `BT_INO_AGV.ino.bin`（**文件名不改**）
2. 建 release（tag = 版本号小写，如 `v2.1.2`）+ 上传附件
3. 匿名回验：`200` + `Content-Length` 等于文件字节数 + sha256 与本地一致

固件端对应常量（`BT_INO_AIH_AGV_Public.h`）：

```cpp
k_ota_primary_base_url_aih_mcu = "https://gitee.com/fanjianwen168/bt_-ota_-server/releases/download";
k_ota_target_version_aih_mcu   = "v2.1.2";   // ← 必须与 release tag 完全一致
```

拼出：`https://gitee.com/fanjianwen168/bt_-ota_-server/releases/download/v2.1.2/BT_INO_AIH.ino.bin`

## 目录（raw 侧，仅归档，不作下载源）

```
OTA/ESP/AIH/V<版本>/BT_INO_AIH.ino.bin   AIH 主控 MCU
OTA/ESP/AGV/V<版本>/BT_INO_AGV.ino.bin   AGV 行走 MCU
OTA/TFT/AIH/V<版本>/ota.bin              彩屏（文件名必须是 ota.bin）
```

- 版本目录**只增不改**：发新版建新目录，旧目录保留（回滚靠改回旧 tag）。
- 目录名带 `V` 前缀、三段版本号，与 `FirmwareVersion.h` 的 `MAJOR.MINOR.PATCH` 对应。
- 文件名固定（`BT_INO_AIH.ino.bin`、`BT_INO_AGV.ino.bin`、`ota.bin`），**改名即固件端取不到**。
- 每个版本目录内 `README.md` 记录：版本号、编译时间、SHA256、变更摘要。

## 访问要求

本仓必须 **public**：设备端 HTTPClient 不带任何鉴权，私有仓一律 403。
