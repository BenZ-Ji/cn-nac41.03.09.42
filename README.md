## ✨✨✨感谢93法系技术工作室和不愿署名的B姓网友大力协助。✨✨✨

# NAC Unchained · 国行适配版

![Firmware](https://img.shields.io/badge/Firmware-41.03.09.42-blue)
![Platform](https://img.shields.io/badge/Platform-NAC%20Wave%204-green)
![Region](https://img.shields.io/badge/Region-CN-red)
![CarPlay](https://img.shields.io/badge/CarPlay-Wireless-brightgreen)

基于 [Omelnyk55/nac_unchained](https://github.com/Omelnyk55/nac_unchained) 项目进行修改与适配，专为标致、雪铁龙 **NAC Wave 4 国行车机**打造。

针对国行固件 `41.03.09.42`，目前仅完成原项目中 **02、05、06** 三个功能模块的适配，并整合为一键部署包。

> [!IMPORTANT]
> 本版已移除 **Android Auto** 支持，手机互联仅支持 **Apple CarPlay**。

在此感谢原作者 [@Omelnyk55](https://github.com/Omelnyk55) 的开源贡献！

## ✨ 功能介绍

| 模块 | 功能 | 适配状态 |
| :---: | --- | :---: |
| **02** | 无线 Apple CarPlay（不支持 Android Auto） | ✅ 已适配 |
| **05** | 提升系统帧率与触控响应速度 | ✅ 已适配 |
| **06** | 液晶仪表显示 CarPlay 导航地图 | ✅ 已适配 |

### 02 · 无线 CarPlay

- **[cnnac4-v1.3-carplay](https://github.com/liyujie880817-svg/cn-nac41.03.09.42/releases/tag/cnnac4-v1.3-carplay)** 修复了使用无线 CarPlay 时，接到来电会导致 CarPlay 连接中断的问题。
- 支持无线连接 Apple CarPlay
- 修复无线 CarPlay 声音问题
- 针对国行 `libiap.so` 进行适配

### 05 · 系统流畅度优化

- 提升系统刷新率至 49Hz
- 优化触控响应速度
- 改善车机操作流畅度

### 06 · 仪表导航地图

- 支持液晶仪表显示 CarPlay 导航地图
- 提供 Visteon 和 CIROCCO 两种仪表配置
- 支持 Visteon 480 全高地图显示
- 断开 CarPlay 后自动恢复原厂高德地图
- **仪表显示 ETA（预计到达时间）**
- **支持自定义 CarPlay 地图画面裁剪区域**

### 🆕 ETA 显示配置（v1.3-eta）

从 `v1.3-eta` 起，导航时可在仪表盘上查看预计到达时间（ETA）。

如果 ETA 显示不全或被仪表遮挡，可调整 CarPlay 地图画面的裁剪范围。修改前请先备份配置文件。

在已部署的车机上打开以下文件：

```text
/opt/nac-unchained/features/06-aa-cluster-map/config
```

找到以 `CARPLAY_PICTURE=` 开头的行，按实际显示效果调整参数。参考配置如下：

```ini
CARPLAY_PICTURE="sx=160 sy=0 sw=520 sh=480"
```

| 参数 | 参考值 | 含义 |
| --- | ---: | --- |
| `sx` | 160 | 裁剪区域的水平起始坐标 |
| `sy` | 0 | 裁剪区域的垂直起始坐标 |
| `sw` | 520 | 裁剪区域的宽度 |
| `sh` | 480 | 裁剪区域的高度 |

> [!IMPORTANT]
> 这些参数会影响整个 CarPlay 地图画面，无法单独移动 ETA 文字。调整后请检查地图和导航信息是否显示完整。

## 📋 适用范围

| 项目 | 要求 |
| --- | --- |
| 车机型号 | NAC Wave 4 |
| 固件版本 | `41.03.09.42` |
| 固件区域 | 国行（CN） |
| 仪表类型 | Visteon / CIROCCO |
| 操作权限 | 已取得目标车机的 Root Shell 访问权限 |

> [!WARNING]
> 本项目仅针对国行 `41.03.09.42` 固件进行适配，其他固件版本未经验证，请勿直接部署。

## 📦 下载

[cnnac4-v1.3-carplay](https://github.com/liyujie880817-svg/cn-nac41.03.09.42/releases/tag/cnnac4-v1.3-carplay) 提供两种格式，任选其一下载。

- [nac_cn_02_05_06_v1.3_export_phone.tar.gz](https://github.com/liyujie880817-svg/cn-nac41.03.09.42/releases/download/cnnac4-v1.3-carplay/nac_cn_02_05_06_v1.3_export_phone.tar.gz)
- [nac_cn_02_05_06_v1.3_export_phone.zip](https://github.com/liyujie880817-svg/cn-nac41.03.09.42/releases/download/cnnac4-v1.3-carplay/nac_cn_02_05_06_v1.3_export_phone.zip)

## 🚀 安装教程

> [!IMPORTANT]
> **安装前提**：请先自行取得目标车机的 Root Shell 访问权限，确认可以在车机上以 root 身份执行命令后，再开始部署。
>
> 参考项目：[ludwig-v/open-my-nac](https://github.com/ludwig-v/open-my-nac)

### 第一步：上传并解压

**TAR.GZ 格式**

将 `nac_cn_02_05_06_v1.3_export_phone.tar.gz` 上传至目标车机的 `/var/temp/` 目录。

在车机终端执行以下命令：

```sh
mkdir -p /var/temp/nac_cn_export
tar -xzf /var/temp/nac_cn_02_05_06_v1.3_export_phone.tar.gz -C /var/temp/nac_cn_export
```

**ZIP 格式**

在电脑上解压后，将 `nac_cn_02_05_06_v1.3_export_phone/` 文件夹内的全部内容上传至车机的 `/var/temp/nac_cn_export/` 目录。请确认部署脚本的路径为 `/var/temp/nac_cn_export/deploy_02_05_06_cn.sh`。

### 第二步：配置仪表型号

> [!IMPORTANT]
> 部署前请务必确认车辆的仪表型号。当前部署包默认使用 **Visteon 480 全高配置**。如果使用 CIROCCO 仪表，需要先修改配置文件。

配置文件路径：

```text
/var/temp/nac_cn_export/rootfs_mirror/opt/nac-unchained/features/06-aa-cluster-map/config
```

根据实际仪表型号，修改 `FULL_HEIGHT` 和 `SRC_FULL` 两项参数。

#### 雪铁龙 · Visteon 仪表（默认配置）

```ini
FULL_HEIGHT=480
SRC_FULL=0,0,800,480
```

#### 标致 · CIROCCO 仪表

```ini
FULL_HEIGHT=354
SRC_FULL=0,80,800,396
```

#### 配置参数对照表

| 参考品牌 | 仪表型号 | FULL_HEIGHT | SRC_FULL |
| --- | --- | :---: | --- |
| 雪铁龙 | Visteon | `480` | `0,0,800,480` |
| 标致 | CIROCCO | `354` | `0,80,800,396` |

> [!NOTE]
> 品牌与仪表型号的对应关系仅供参考，请以车辆实际搭载的仪表型号为准。

### 第三步：执行一键部署

使用 Root 权限在目标车机执行：

```sh
cd /var/temp/nac_cn_export
sh deploy_02_05_06_cn.sh
```

部署脚本会自动校验固件关键文件的 MD5 值，校验通过后安装相关功能模块。

当终端出现以下提示时，表示部署完成：

```text
=== 02 + 05 + 06 DEPLOYED ===
```

如果出现 MD5 校验失败，请停止操作并检查固件版本，切勿强行跳过校验。

### 第四步：重启车机

部署完成后，执行以下命令重启车机：

```sh
sync
DBUS_SYSTEM_BUS_ADDRESS=unix:path=/run/dbus/system_bus_socket /usr/bin/nsm-reboot
```

等待车机重新启动，相关功能即可生效。

## 📁 部署包目录结构

```text
nac_cn_export/
├── deploy_02_05_06_cn.sh          # 一键部署脚本
├── README.md                     # 部署说明
└── rootfs_mirror/
    ├── etc/
    │   ├── systemd/
    │   └── udev/
    └── opt/
        └── nac-unchained/
            ├── boot-apply.sh
            ├── preload-sync.sh
            └── features/
                ├── 02-wireless-aa/     # 无线 CarPlay
                ├── 05-speed-touch/     # 帧率与触控优化
                └── 06-aa-cluster-map/  # 仪表导航地图
```

## ⚠️ 注意事项

- 操作前请备份原车机相关文件。
- 部署过程中请保持车辆供电稳定，避免断电或意外重启。
- 请勿混装其他来源的同类修改模块。
- 请在车辆停稳后进行部署及功能测试。
- 本项目仅适配原项目中的 02、05、06 模块，其他模块暂未适配。

## 🙏 致谢

感谢原项目作者 **[Omelnyk55](https://github.com/Omelnyk55)** 的开发与开源分享。

原项目地址：[nac_unchained](https://github.com/Omelnyk55/nac_unchained)

本项目在原项目基础上进行国行固件适配、配置调整及部署整合，原项目相关成果归原作者所有。

如果这个项目对你有所帮助，欢迎给本项目和原项目点一个 ⭐ Star！

## 📜 免责声明

本项目仅供技术研究与学习交流使用。修改车机系统存在一定风险，可能导致系统异常、功能失效或车机无法正常启动。

请在充分了解相关风险并具备恢复能力的前提下进行操作，使用者自行承担因修改车机系统所产生的风险。
