# OTG Link（简体中文汉化版）

<p align="center">
  <img src="docs/assets/logo.png" width="128" alt="OTG Link Logo" />
</p>

<h1 align="center">OTG Link</h1>

<p align="center">
  让 USB OTG 始终保持开启，解决 ColorOS 设备 10 分钟无操作后自动关闭 OTG 的问题。
</p>

<p align="center">
  <strong>非官方简体中文汉化分支</strong>
</p>

<p align="center">
  基于原作者 Mishra-coder 的开源项目修改，保留原项目核心功能。
</p>

<p align="center">
  <a href="https://github.com/Mishra-coder/OTG_Link_App">原始项目</a>
</p>

---

## 📖 目录

- [项目简介](#项目简介)
- [问题背景](#问题背景)
- [工作原理](#工作原理)
- [支持的设备](#支持的设备)
- [汉化分支修改内容](#汉化分支修改内容)
- [安装与使用](#安装与使用)
- [六步初始化设置](#六步初始化设置)
- [项目结构](#项目结构)
- [设计决策](#设计决策)
- [已知限制](#已知限制)
- [验证状态](#验证状态)
- [路线图](#路线图)
- [添加新厂商支持](#添加新厂商支持)
- [故障排查](#故障排查)
- [技术栈](#技术栈)
- [安全与贡献](#安全与贡献)
- [致谢与声明](#致谢与声明)
- [许可证](#许可证)

---

## 项目简介

**OTG Link** 是一款面向 OPPO、Realme、一加等 ColorOS/OxygenOS 设备的 Android 工具，用于保持 USB OTG 功能常开。

部分 ColorOS 设备会在 OTG 闲置 10 分钟后自动关闭该功能，导致 USB-C 数字耳机无法直接使用。

OTG Link 通过 Android 系统设置接口监控 OTG 状态，在系统自动关闭 OTG 后重新开启，使 USB-C 耳机能够在插入时直接使用，无须每次手动进入系统设置开启 OTG。

### 项目特点

- 🔌 **OTG 常开**：自动恢复被系统关闭的 OTG 功能。
- ⚡ **自动监控**：通过三种机制监控 OTG 状态。
- 🔄 **开机恢复**：支持设备重启后的服务恢复。
- 🔋 **后台运行**：使用前台服务维持监控。
- 🌏 **简体中文**：界面文案及代码注释已汉化。
- 🧩 **轻量设计**：不依赖第三方 Android 库。

> 本仓库是非官方简体中文汉化分支，不代表原作者发布或维护的官方中文版本。

## 问题背景

### 为什么 OTG 会自动关闭？

OPPO、Realme 和一加的部分 ColorOS/OxygenOS 设备提供了一个名为「OTG 连接」的系统开关。

为了节省电量，系统会在 OTG 功能连续 10 分钟没有连接设备时自动关闭该功能。

对于使用 USB-C 数字耳机的用户，这会带来一些不便：

1. 耳机拔出后，系统开始计算 OTG 闲置时间。
2. 闲置达到 10 分钟，系统自动关闭 OTG。
3. 再次插入 USB-C 耳机时，手机无法正常识别耳机。
4. 用户需要重新进入系统设置，手动开启 OTG。

系统没有提供可直接配置的超时时间选项，因此需要一种能够自动恢复 OTG 状态的方法。

### OTG Link 的解决方案

OTG Link 通过监控系统设置中的 OTG 开关，在检测到系统将 OTG 关闭时，自动将其重新设置为开启状态。

这样可以减少反复手动开启 OTG 的操作。

## 工作原理

### 1. 核心系统设置

ColorOS 的 OTG 开关由以下 `Settings.Global` 配置项控制：

```java
persist.sys.oplus.otg_support
```

对应的状态值：

| 数值 | 含义 |
|---|---|
| `1` | OTG 已开启 |
| `0` | OTG 已关闭 |

OTG Link 通过 Android 系统 API 读取和修改该配置项。

当系统将配置值修改为 `0` 时，应用会尝试将其重新写入 `1`。

### 2. 三种状态监控机制

应用运行一个 Android 前台服务，通过三种机制共同维持 OTG 开启状态。

| 监控机制 | 作用 | 说明 |
|---|---|---|
| `ContentObserver` | 监听系统设置变化 | 主要监控机制，检测到 OTG 状态变化后及时处理 |
| `ACTION_SCREEN_ON` | 亮屏广播 | 设备重新亮屏时检查 OTG 状态，弥补设备休眠期间可能遗漏的变化 |
| 60 秒轮询 | 定时检查 | 每隔 60 秒检查一次，作为最后一道保障 |

工作流程：

```text
          ColorOS 系统
               |
               v
       OTG 闲置 10 分钟
               |
               v
   persist.sys.oplus.otg_support
               |
               v
          系统写入 0
               |
               v
       OTG Link 检测到变化
               |
       +-------+-------+
       |       |       |
       v       v       v
 ContentObserver  亮屏广播  60秒轮询
       |       |       |
       +-------+-------+
               |
               v
    Settings.Global.putString()
               |
               v
              写入 1
               |
               v
          OTG 恢复开启
```

三种机制相互补充，降低系统自动关闭 OTG 后应用未能及时恢复的概率。

### 3. 必需的系统权限

应用需要以下权限：

```xml
android.permission.WRITE_SECURE_SETTINGS
```

`WRITE_SECURE_SETTINGS` 是 Android 的特殊系统权限，普通应用安装时无法自动获得。

需要通过 ADB 手动授予一次：

```bash
adb shell pm grant com.otgon.keeper android.permission.WRITE_SECURE_SETTINGS
```

权限授予后通常可以跨越应用更新和设备重启继续保留，无须每次重新授权。

**注意：**

- 仅安装 APK 不会自动获得该权限。
- OPPO、Realme、一加设备通常需要先开启「停用权限监控」，否则可能出现 `SecurityException`。
- 该权限不等同于 Root 权限，应用不要求获取 Root。
- 如果系统撤销了权限，需要重新通过 ADB 授予。

## 支持的设备

### 设备兼容性

| 品牌 | 系统 | 支持状态 | 说明 |
|---|---|---|---|
| Realme | Realme UI / ColorOS | **已验证** | 已在 Realme Narzo 70（RMX5003）上验证 |
| OPPO | ColorOS | 预期可用，待验证 | 使用相同系统配置键，尚未完成实际机型验证 |
| 一加 | OxygenOS / ColorOS | 预期可用，待验证 | 预计兼容使用相同配置键的系统版本 |
| vivo | OriginOS | 暂不支持 | OTG 配置键不同，尚未实现适配 |
| iQOO | OriginOS | 暂不支持 | OTG 配置键不同，尚未实现适配 |
| 其他 Android 品牌 | 各自系统 | 通常不需要 | 一般没有相同的 OTG 超时限制 |

### 已验证设备

- 品牌：Realme
- 设备：Narzo 70
- 型号：RMX5003
- 系统：Realme UI / ColorOS 16
- Android 版本：Android 16

### 兼容性说明

本项目依赖厂商系统提供的内部配置项：

```text
persist.sys.oplus.otg_support
```

因此，是否兼容取决于设备厂商、系统版本及其底层 OTG 实现。

即使设备属于 OPPO、Realme 或一加，也不能保证所有系统版本均可使用。

对于尚未实际测试的设备，请将兼容性视为预期支持，而不是已经验证。

在不支持的设备上，应用会提示设备不受支持，而不是将其当作正常工作状态。

## 汉化分支修改内容

本仓库基于原项目进行简体中文本地化及构建配置调整。

### 1. 界面汉化

- 将 `strings.xml` 中的应用界面文案翻译为简体中文。
- 将相关资源注释翻译为简体中文。
- 保留原有资源结构和功能逻辑。

### 2. 代码注释汉化

- 将 Java 源代码中的英文注释翻译为简体中文。
- 不修改原有业务逻辑。
- 不改变核心功能实现。

### 3. Release 签名配置调整

Release 构建改为复用默认 Debug 签名：

```kotlin
signingConfig = signingConfigs.getByName("debug")
```

同时保留：

```kotlin
isMinifyEnabled = true
isShrinkResources = true
```

这样可以在不额外配置正式签名密钥的情况下直接构建 Release APK，方便个人测试和自用分发。

**注意：Debug 签名不适合正式商业发布或长期维护的公开发行版本。**

### 4. APK 输出位置

成功构建后，Release APK 位于：

```text
app/build/outputs/apk/release/app-release.apk
```

## 安装与使用

### 方式一：直接下载 Release APK 安装

1. 打开本汉化分支的 GitHub 仓库。
2. 进入 `Releases` 页面。
3. 下载最新版本的 `app-release.apk`。
4. 在 Android 手机上安装 APK。
5. 根据后续说明完成 ADB 权限授予及初始化设置。

如果 GitHub 仓库尚未发布 Release，请使用下面的构建方式自行生成 APK。

### 方式二：通过电脑构建

#### 环境要求

| 项目 | 要求 |
|---|---|
| JDK | 17 |
| Android SDK | 36 |
| minSdk | 26 |
| Gradle | 8.13 |
| Android Gradle Plugin | 8.12 |
| 构建脚本 | Gradle Kotlin DSL |

确保电脑已经正确配置 JDK 17 和 Android SDK。

#### 获取项目

```bash
git clone <汉化分支仓库地址>
cd OTG_Link_App
```

#### 构建 Release APK

```bash
./gradlew assembleRelease --no-daemon
```

Windows 用户可以使用：

```bat
gradlew.bat assembleRelease --no-daemon
```

构建成功后，APK 位于：

```text
app/build/outputs/apk/release/app-release.apk
```

将 APK 传输到手机并安装即可。

### 方式三：通过 Termux 构建

如果没有电脑，也可以在 Android 手机上使用 Termux 构建。

基本要求：

- Termux 环境。
- JDK 17。
- Android SDK 36。
- 已正确配置 Android SDK 路径。

进入项目目录后执行：

```bash
./gradlew assembleRelease --no-daemon
```

构建完成后，在以下目录查找 APK：

```text
app/build/outputs/apk/release/app-release.apk
```

Termux 环境下的 Android SDK 配置需要根据实际安装路径完成。

### 一次性授予 ADB 权限

安装完成后，需要授予应用 `WRITE_SECURE_SETTINGS` 权限。

#### 方法一：使用 ADB 命令

手机开启 USB 调试，并连接电脑。

执行：

```bash
adb shell pm grant com.otgon.keeper android.permission.WRITE_SECURE_SETTINGS
```

如果命令没有返回错误，通常表示授权成功。

#### 方法二：使用项目脚本

项目提供了自动授权脚本：

```bash
./scripts/grant-permission.sh
```

运行脚本前，需要确保：

- 已连接开启 USB 调试的 Android 设备。
- 电脑已经安装 ADB。
- ADB 能够正常识别设备。

可以通过以下命令检查连接：

```bash
adb devices
```

#### OPPO / Realme / 一加特别说明

在执行授权之前，请先开启：

```text
设置
  └── 开发者选项
       └── 停用权限监控
            └── 开启
```

部分系统版本的选项名称或所在位置可能不同。

如果未开启该选项，ADB 授权可能出现：

```text
SecurityException
```

授权成功后，可以根据需要关闭「停用权限监控」。

## 六步初始化设置

首次启动 OTG Link 后，请按照应用内的设置清单完成以下六项配置。

| 步骤 | 设置项目 | 操作说明 |
|---|---|---|
| 1 | 一次性 ADB 权限 | 授予 `WRITE_SECURE_SETTINGS` |
| 2 | 保持 OTG 常开 | 开启应用内的 OTG 常开开关 |
| 3 | 通知权限 | 允许应用发送通知，确保前台服务能够正常运行 |
| 4 | 电池优化白名单 | 将应用设置为不受电池优化限制 |
| 5 | 厂商后台活动 / 自启动 | 允许应用后台运行，并开启自启动 |
| 6 | 重启后自启动验证 | 重启手机，确认应用能够自动恢复运行 |

### 各步骤说明

**步骤 1：授予 ADB 权限**

确保应用具有修改系统 OTG 配置的权限。

没有此权限，应用无法正常完成 OTG 自动恢复。

**步骤 2：开启 OTG 常开**

进入 OTG Link，开启「保持 OTG 常开」功能。

应用将启动前台服务，开始监控系统 OTG 状态。

**步骤 3：允许通知权限**

Android 前台服务需要通过通知向用户展示运行状态。

请允许应用发送通知，不要随意关闭相关通知权限。

**步骤 4：关闭电池优化限制**

在系统电池管理设置中，将 OTG Link 加入电池优化白名单。

不同厂商的设置路径可能不同，请根据手机系统提示操作。

**步骤 5：允许后台活动和自启动**

进入手机的应用管理或后台管理设置：

- 允许应用自启动。
- 允许后台活动。
- 避免系统清理或限制应用后台运行。

OPPO、Realme、一加的相关设置名称可能不同。

**步骤 6：重启后验证**

重启手机后，检查 OTG Link 是否自动恢复运行。

应用内对应的检查项目通过后，说明开机恢复流程已通过当前设备的验证。

> 六项设置全部完成后，建议实际等待一次系统 OTG 超时，并测试 USB-C 耳机能否正常使用。

## 项目结构

```text
OTG_Link_App/
│
├── app/
│   ├── build.gradle.kts
│   ├── lint.xml
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/otgon/keeper/
│       │   │   ├── core/
│       │   │   │   ├── OtgSwitch.java
│       │   │   │   └── KeeperState.java
│       │   │   ├── device/
│       │   │   │   └── Vendor.java
│       │   │   ├── service/
│       │   │   │   ├── OtgKeeperService.java
│       │   │   │   └── BootReceiver.java
│       │   │   └── ui/
│       │   │       ├── MainActivity.java
│       │   │       └── SetupViews.java
│       │   └── res/
│       └── test/
├── docs/
│   ├── research-notes.md
│   └── assets/
├── scripts/
│   ├── grant-permission.sh
│   └── find-otg-key.sh
├── gradle/
│   └── libs.versions.toml
└── .github/
    └── workflows/
        └── android.yml
```

### 核心文件说明

| 文件 | 用途 |
|---|---|
| `OtgSwitch.java` | 读取和写入厂商 OTG 系统配置 |
| `KeeperState.java` | 保存应用状态，处理开机及服务异常退出检测 |
| `Vendor.java` | 识别设备厂商，提供厂商设置页面跳转 |
| `OtgKeeperService.java` | 前台服务，负责持续监控并保持 OTG 开启 |
| `BootReceiver.java` | 监听设备启动及应用更新，恢复前台服务 |
| `MainActivity.java` | 主界面，展示初始化清单及设备状态 |
| `SetupViews.java` | 通过代码构建设置卡片和步骤视图 |
| `strings.xml` | 应用界面文案及本地化资源 |
| `AndroidManifest.xml` | 声明应用组件、权限及服务 |
| `research-notes.md` | OTG 系统配置键及相关研究记录 |
| `grant-permission.sh` | 一次性 ADB 权限授权脚本 |
| `find-otg-key.sh` | 辅助发现其他厂商的 OTG 配置键 |
| `libs.versions.toml` | Gradle 依赖及插件版本管理 |
| `android.yml` | GitHub Actions 自动化构建及检查流程 |

## 设计决策

### 1. 不引入第三方依赖

项目不依赖第三方 Android 库，核心功能使用 Android 平台 API 实现。

这样可以：

- 减少不必要的依赖。
- 降低 APK 体积。
- 减少外部代码带来的维护成本。
- 简化构建和依赖管理。

### 2. 使用纯代码构建界面

项目没有使用 XML Layout 构建主要界面。

`MainActivity.java` 负责获取设备状态，`SetupViews.java` 负责根据状态构建界面。

界面在 `onResume` 时重新构建，以便反映最新的设置状态。

这种设计减少了布局文件数量，也使设置清单与设备状态保持一致。

### 3. 不猜测无法读取的后台状态

部分 ColorOS 系统将「允许后台活动」状态保存在厂商私有系统存储中。

应用无法通过公开接口可靠读取该状态。

因此，OTG Link 不会随意推测用户是否开启了相关设置，而是让用户手动确认。

此外，`KeeperState` 会辅助判断服务是否被系统异常终止：

- 服务之前正常运行。
- 没有正常触发 `onDestroy`。
- 期间没有发生设备重启或应用更新。

符合相关条件时，应用会将后台活动检查项目重新标记为需要处理。

### 4. 使用设置页面跳转及备用方案

不同厂商的自启动管理页面并不完全一致。

部分系统设置页面仅允许系统应用访问。

`Vendor` 会尝试打开已知且允许访问的设置页面；无法直接打开时，则退回应用信息页面，并提供对应厂商的操作提示。

### 5. 使用资源文件管理界面文案

用户可见的文本集中放在 `strings.xml` 中。

汉化工作主要通过修改资源文件完成，无须为了翻译界面而修改核心业务代码。

## 已知限制

### ADB 授权门槛

应用需要 `WRITE_SECURE_SETTINGS` 权限。

普通安装无法获得该权限，因此首次使用必须通过 ADB 授权。

目前这一要求增加了普通用户的使用门槛。

Shizuku 支持是未来可以考虑的改进方向，但目前不能将其视为已经实现的功能。

### Google Play 发布政策

项目涉及以下权限或服务声明：

- `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`
- `specialUse` 前台服务类型

Android Lint 可能对电池优化权限给出 `BatteryLife` 提示。

如果未来计划发布到 Google Play，需要按照平台当时有效的政策检查相关权限用途和前台服务声明。

必要时考虑改用：

```java
Settings.ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS
```

具体是否符合发布要求，需要根据实际实现和 Google Play 政策进行评估。

### 电量消耗尚未测量

保持 OTG 常开意味着设备可能持续维持 USB OTG 相关功能。

项目尚未完成系统性的电量消耗测试。

目前不能保证不同设备上的实际耗电量，也不应将其描述为完全没有额外耗电。

### 厂商系统行为可能变化

本项目依赖厂商内部系统配置：

```text
persist.sys.oplus.otg_support
```

未来的 ColorOS/OxygenOS 更新可能：

- 修改配置键名称。
- 修改 OTG 状态管理方式。
- 增加系统自带的 OTG 常开选项。
- 改变后台服务限制。
- 调整权限监控机制。

如果系统底层实现发生变化，应用可能需要相应更新。

### 设备兼容性有限

目前只有 Realme 设备完成了实际验证。

OPPO 和一加属于预期兼容范围，但尚不能保证所有型号均可正常运行。

vivo/iQOO 因系统配置键不同，当前不在支持范围内。

## 验证状态

以下为目前已知的项目测试情况。

| 验证项目 | 状态 | 说明 |
|---|---|---|
| OTG 配置键发现 | 已验证 | 已确认相关系统配置键 |
| ADB 读取及修改 OTG 状态 | 已验证 | 可以通过 ADB 操作配置值 |
| USB-C 耳机正常工作 | 已验证 | 写入配置键后可以正常使用 |
| 服务自动恢复 OTG | 已验证 | 强制写入 `0` 后，服务可在 1 秒内恢复 |
| Realme 设备兼容性 | 已验证 | Narzo 70（RMX5003） |
| ColorOS 真实 10 分钟超时测试 | 待验证 | 尚未完成完整端到端验证 |
| 重启后自动启动 | 待验证 | 初始化清单第六步尚待完整验证 |
| OPPO 设备 | 待验证 | 预期可用 |
| 一加设备 | 待验证 | 预期可用 |
| vivo / iQOO | 不支持 | 配置键不同 |
| `KeeperState` 单元测试 | 已通过 | 相关测试通过 |
| `Vendor` 单元测试 | 已通过 | 相关测试通过 |

原项目记录的 JVM 单元测试共 7 项通过。

实际使用时，请以对应版本的构建及测试结果为准。

## 路线图

以下为后续可以考虑的开发方向，均不代表当前版本已经实现。

- [ ] **Shizuku 支持**：探索通过无线调试或 Shizuku 简化特殊权限授予流程。
- [ ] **vivo / iQOO 支持**：研究不同系统版本的 OTG 配置键。
- [ ] **更多厂商适配**：探索其他 Android 厂商的 OTG 管理方式。
- [ ] **电量测试**：测量持续保持 OTG 开启的实际耗电情况。
- [ ] **正式签名**：配置专属 Release 签名密钥。
- [ ] **发布准备**：评估 Google Play 发布政策及前台服务合规性。
- [ ] **兼容性测试**：增加更多 OPPO、Realme 和一加设备的实际验证。

## 添加新厂商支持

如果希望为其他 Android 厂商添加 OTG 支持，需要先研究其系统实际使用的 OTG 配置键。

项目提供了辅助脚本：

```bash
./scripts/find-otg-key.sh
```

### 基本研究流程

1. 使用 USB 调试连接目标 Android 设备。
2. 运行 `find-otg-key.sh`。
3. 按照脚本提示操作，在系统设置中切换 OTG 开关。
4. 观察系统配置变化，寻找与 OTG 状态相关的配置键。
5. 使用 ADB 验证候选配置键是否能够实际控制 OTG。
6. 确认配置键有效后，再考虑将其整合进应用。

### 代码适配方向

如果发现了新的有效配置键，可以考虑：

- 将 `OtgSwitch.KEY` 从固定配置调整为按厂商选择。
- 在 `Vendor.java` 中增加厂商识别逻辑。
- 为新厂商增加对应的设置页面跳转。
- 在 `strings.xml` 中添加相应的设置说明。
- 增加针对新厂商的单元测试。
- 使用真实设备验证 OTG 自动恢复效果。

**重要：**

不要仅凭配置键名称相似就认定设备兼容。

必须确认该配置键确实能够改变系统 OTG 状态。

如果厂商没有通过 `Settings.Global` 暴露对应配置，或者该配置无法控制 OTG，那么目前的实现方式可能不适用于该设备。

## 故障排查

| 问题 | 可能原因 | 解决方法 |
|---|---|---|
| ADB 授权出现 `SecurityException` | 系统权限监控限制 | 开启开发者选项中的「停用权限监控」，重新执行授权 |
| 应用无法保持 OTG 开启 | 未授予 `WRITE_SECURE_SETTINGS` | 重新执行 ADB 授权命令 |
| `adb devices` 找不到设备 | USB 调试未开启或连接异常 | 检查 USB 调试授权及数据线连接 |
| `adb install` 一直等待 | 手机等待安装确认 | 检查手机上的「通过 USB 安装」确认提示 |
| OTG 一段时间后再次关闭 | 前台服务被系统终止 | 检查通知、电池优化和后台活动设置 |
| 重启后应用没有自动运行 | 厂商限制自启动 | 检查自启动和后台活动权限 |
| 应用提示设备不受支持 | 系统配置键不匹配 | 确认设备厂商及系统版本 |
| USB-C 耳机无法正常使用 | OTG 未开启或设备不兼容 | 检查系统 OTG 开关及设备兼容性 |
| 应用后台运行异常 | 系统电池管理限制 | 将应用加入电池优化白名单 |

### 查看运行日志

可以使用 ADB 查看应用相关日志：

```bash
adb logcat -s OtgKeeper
```

如果遇到无法解决的问题，建议提交 Issue，并提供：

- 手机品牌及具体型号。
- Android 版本。
- ColorOS / OxygenOS 版本。
- 应用版本。
- 问题发生时的操作步骤。
- 相关日志。

提交日志前，请检查并删除可能包含个人信息的内容。

## 技术栈

| 技术 | 版本 / 说明 |
|---|---|
| 编程语言 | Java |
| JDK | 17 |
| Android SDK | 36 |
| minSdk | 26 |
| Android Gradle Plugin | 8.12 |
| Gradle | 8.13 |
| 构建脚本 | Gradle Kotlin DSL |
| 版本管理 | Gradle Version Catalog |
| 单元测试 | JUnit 4 |
| 自动化构建 | GitHub Actions |
| 第三方依赖 | 无 |

## 安全与贡献

### 不要提交敏感文件

参与项目开发时，请勿将本地环境文件、构建产物或签名密钥提交到 GitHub。

以下文件和目录不应提交：

```gitignore
# 本地 Android SDK 配置
local.properties

# Gradle 缓存
.gradle/

# 项目构建产物
build/
app/build/

# 签名密钥
*.jks
*.keystore

# 本地环境及 IDE 文件
.idea/
*.iml
```

特别注意：

**不要将个人 Release 签名密钥、密钥库密码或其他敏感凭据上传到公开仓库。**

### 关于 Release 签名

当前汉化分支使用默认 Debug 签名构建 Release：

```kotlin
signingConfig = signingConfigs.getByName("debug")
```

该配置主要用于：

- 个人测试。
- 本地安装。
- 自用 APK 分发。
- 方便贡献者验证构建结果。

Debug 签名不适合正式长期发布。

如果计划长期维护公开发行版本，建议生成专属签名密钥，并配置安全的 Release 签名流程。

同时注意，使用不同签名密钥构建的 APK 可能无法直接覆盖安装，需要先处理已有应用的签名兼容问题。

### 参与贡献

欢迎提交以下类型的贡献：

- 简体中文文案修正。
- Android 设备兼容性测试。
- 新厂商 OTG 配置键研究。
- Bug 修复。
- 构建流程优化。
- 文档完善。

提交代码时，请尽量保持原项目的代码结构和设计风格。

涉及 OTG 核心功能的修改，应提供相应的测试或真实设备验证结果。

## 致谢与声明

本项目基于以下开源项目进行简体中文本地化：

**原项目作者：Mishra-coder**

原始仓库：

https://github.com/Mishra-coder/OTG_Link_App

感谢原作者开发并开源 OTG Link，为 ColorOS 系统的 OTG 自动关闭问题提供解决方案。

本汉化分支主要修改内容为：

- 应用界面简体中文汉化。
- Java 代码注释汉化。
- Release 构建签名配置调整。

汉化工作不改变原项目的核心功能逻辑。

本仓库为社区维护的非官方汉化分支，与原作者不存在官方合作、授权发布或从属关系的声明。

如果原项目的许可证、版权声明或其他文件要求保留特定内容，请以原项目许可证及相关声明为准。

## 许可证

本汉化分支基于原项目修改。

原项目许可证及其版权声明应继续保留，汉化分支的分发和修改应遵循原项目适用的许可证条款。

请在分发前查阅原始仓库中的许可证文件：

https://github.com/Mishra-coder/OTG_Link_App

---

<p align="center">
  <strong>OTG Link · 让 OTG 始终保持开启</strong>
</p>

<p align="center">
  非官方简体中文汉化分支
</p>


## 🙏 致谢

- **[Mishra-coder](https://github.com/Mishra-coder)**：原项目 [OTG_Link_App](https://github.com/Mishra-coder/OTG_Link_App) 作者
- **DeepSeek**：协助完成简体中文界面翻译、代码注释汉化及 README 文档本地化
