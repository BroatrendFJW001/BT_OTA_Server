# BT OTA 内容仓（OTA Server）

授精机器人（AIH / AGV）固件与彩屏升级包的**发布仓**，与代码仓分离：代码仓不放 bin，本仓只放可下载产物。

## 目录约定

```
OTA/ESP/AIH/V<主.次.修订>/BT_INO_AIH.ino.bin   AIH 主控 MCU
OTA/ESP/AGV/V<主.次.修订>/BT_INO_AGV.ino.bin   AGV 行走 MCU
OTA/TFT/AIH/V<版本>/ota.bin                    彩屏（文件名必须是 ota.bin）
```

- 版本目录**只升不降、只增不改**：发布新版本时新建 `V<新版本>/`，旧目录保留（回滚靠改回旧 URL）。
- 目录名带 `V` 前缀，三段版本号，与固件 `FirmwareVersion.h` 的 `MAJOR.MINOR.PATCH` 一一对应。
- 文件名固定（`BT_INO_AIH.ino.bin`、`BT_INO_AGV.ino.bin`、`ota.bin`），**改名即固件端取不到**。
- 每个版本目录内 `README.md` 记录：版本号、编译日期、源码 commit、Flash/RAM 占用、变更摘要。

## 固件侧拼接规则

`BT_INO_AIH_AGV_Public::BuildOtaPrimaryUrl()`：

```
<base_url> + "/" + "V<target_version>" + "/" + "<file_name>"
```

base_url 例：`https://gitee.com/fanjianwen168/bt_-ota_-server/raw/main/OTA/ESP/AIH`

## 访问要求

本仓必须 **public**：设备端 HTTPClient 不带任何鉴权，私有仓一律 403。
