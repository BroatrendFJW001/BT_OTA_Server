# BT OTA 内容仓（OTA Server）

授精机器人（AIH / AGV）固件与彩屏升级包的发布仓，与代码仓分离：代码仓不放 bin，本仓只放可下载产物。

## 目录结构（分散清单，2026-12-16）

每个目标目录：顶层 `latest.txt`（1 行最新版本号）+ 每版本文件夹一对 `bin/ota.txt`。

```
OTA/
├─ ESP/
│  ├─ AIH/
│  │  ├─ latest.txt              # V2.4.0
│  │  └─ V2.4.0/
│  │     ├─ BT_INO_AIH.ino.bin
│  │     └─ ota.txt              # VERSION / SIZE / SHA256
│  └─ AGV/
│     ├─ latest.txt              # V2.1.0
│     └─ V2.1.0/
│        ├─ BT_INO_AGV.ino.bin
│        └─ ota.txt
└─ TFT/
   └─ DC48270KM043/
      └─ Demo/
         ├─ latest.txt           # V2.1.1
         └─ V2.1.1/
            ├─ ota.bin
            └─ ota.txt
```

- 每版本文件夹的 `ota.txt`：3 行 `VERSION` / `SIZE` / `SHA256`（只描述它旁边那一个 bin）。
- 顶层 `latest.txt`：1 行版本号。固件流程 = 读 `latest.txt` 拿最新版本做闸门 → 读版本文件夹 `ota.txt` 拿 SIZE/SHA256 → 下载同目录 bin。

## 双源（目录树完全一致）

| 源 | 仓库根 | 通道 |
|---|---|---|
| 主源 Gitee | `gitee.com/fanjianwen168/BT_OTA_Server` | `/raw/main/<path>` |
| 备源 Gitea | `120.198.212.18:9003/BT_OTA_Server/BT_OTA_Server` | `/raw/branch/main/<path>` |

设备 OTA 匿名下载（不带鉴权），两仓必须 public。

## 版本文件生成与上传

- 彩屏（TFT）：`BT_ScriptDoc\gen_ota_ver.py`（复制到彩屏工程目录，编译后手动执行）。
- 固件（INO）：`BT_Space_AIH\.workbuddy\tools\gen_ota_manifest.py`（`--app AIH/AGV` / `--tft`）。

详见 `BT_ScriptDoc` 与 `BT_Space_AIH\.workbuddy\tools`。
