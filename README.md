# Madrid2flip-MIXFlip1（小米 18 背屏移植 — MIX Flip 1 适配版）

面向 **Xiaomi MIX Flip 1 (`ruyi`, HyperOS 3 / HyperOS 4)** 的独立 Xposed 适配发布仓库，基于 [@Aragamiz](https://github.com/Aragamiz) 开源的 **[Aragamiz/Madrid2flip](https://github.com/Aragamiz/Madrid2flip)**，将小米 18 (`madrid`) 背屏中心（`com.xiaomi.subscreencenter`）移植到 MIX Flip 1 外屏运行。

> [!IMPORTANT]
> **前置依赖（配套系统资源模块 — 请前往原项目下载）**
> 本仓库 **仅提供适配 MIX Flip 1 (`ruyi`) 的 HyperOS 3 / HyperOS 4 两个版本 LSPosed 模块安装包**，不二次分发配套系统资源模块。
> 仅安装 LSPosed 模块无法点亮小米 18 背屏，请先前往原作者 [@Aragamiz](https://github.com/Aragamiz) 的开源项目下载配套的小米 18 背屏系统资源模块（`madrid_subscreen_port_v1.0.0.zip`，用于挂载 `/product/app/subscreencenter`、`/product/media/rearscreen`、`/product/etc/precust_theme/theme/.data`），在 KernelSU / SukiSU / Magisk 中刷入并授予本应用 Root 权限：
> 👉 **[Aragamiz/Madrid2flip Releases](https://github.com/Aragamiz/Madrid2flip/releases)**
>
> **挂载环境提示**：测试环境中使用 **Magic Mount RS** 与 **Zygisk Next** 挂载背屏附加资源模块；如果刷入后仍提示未检测到 KSU 背屏模块，请依次检查 **Magic Mount RS**、**Zygisk Next** 与 **小米 18 背屏资源模块（`madrid_subscreen_port_v1.0.0.zip`）** 这三个模块是否正常安装并启用。

## 版本下载说明（Releases）

请根据你手机当前的系统版本，前往 [Releases 页面](https://github.com/DLAlone/Madrid2flip-MIXFlip1/releases) 选择对应的安装包下载：

| 安装包文件名 | 适用系统 | 说明 |
| :--- | :--- | :--- |
| **`Madrid2flip_MIXFlip1_HyperOS4_v2.0.5.apk`** | **HyperOS 4**（实测通过） | 针对 MIX Flip 1 HyperOS 4 适配并含**外屏启停逻辑与高清壁纸优化**；代码内置 OS3 分支**理论上兼容 HyperOS 3（未回退实测）** |
| **`Madrid2flip_MIXFlip1_HyperOS3_v2.0.4.apk`** | **HyperOS 3**（实测通过） | 针对 MIX Flip 1 HyperOS 3 适配，含高清壁纸与亮度/引导修复 |

## 针对 MIX Flip 1 (`ruyi`) 的额外适配与外屏逻辑优化

除了完整移植原版特性外，本适配版还针对 MIX Flip 1 的日常使用与外屏交互逻辑做了以下专项优化：

- **HyperOS 3 与 HyperOS 4 分版本适配**：针对 MIX Flip 1 在 HyperOS 3 与 HyperOS 4 上不同的系统混淆入口（覆盖 `SecurityCore` 背部轻拍快捷手势、`ThemeManager` 设备识别与 `RearScreenUtil` 尺寸参数、`BrightnessController` 外屏亮度控制）分别完成适配并实测通过；
- **外屏启停状态机重构（`L1 > L2 > L3 > L4` 四层优先级上移至 `system_server`，HyperOS 4 版）**：
  - 严格记住用户手动开关意图（`L2`），如果用户通过双击指纹键彻底关闭了背屏，后续合盖/展开/半折切换绝不会乱弹重开；
  - 将后置接近传感器（`33171124` / `33171123`）托管至系统层，实现「平放桌面自动暂息、拿离桌面自动恢复」，且不破坏用户手动开关意图；
- **解除主题商店背屏壁纸三道高清降采样压缩**：拦截并跳过 `BitmapUtil`、`GlideImageDecoder` 与 `AlbumPickerHelper` 对竖屏壁纸的强行缩放（原逻辑会把壁纸压到 `~589×1047` 导致在外屏放大发糊），保留高清原图清晰度；
- **外屏体验细节修复**：直读 `displayId=1` 亮度信息与浮点曲线调光（修复亮度滑块跳回 50% 问题），并永久跳过官方背屏新手引导，避免在小折叠屏上反复弹出教程或最后一步黑屏卡死。

## 核心特性（继承自原版 v2.0.0）

- **多场景自由唤起与退出**
  - **指纹键轻拍两下**：支持展开态、半展开态以及合盖解锁进外屏桌面后轻拍两下侧边指纹键快速开关小米 18 背屏（支持系统快捷手势原生菜单注入与开机防重置持久化）；
  - **展开 / 半折桌钟 / 弯折支架模式**：支持展开自动开启、半折（`~90°`）自动开启、控制中心「小米18背屏」快捷磁贴；支持 **弯折支架模式**（半展开时自动熄灭内屏、只亮背屏当桌面支架展示壁纸，展开/合盖/关闭开关立即恢复内屏）；
  - **多种退出方式**：合盖背屏支持「直接息屏直达 AOD（默认，零闪屏）」「回原厂锁屏」「回外屏桌面」三档退出，双击毛玻璃空白区亦可快速退出。
- **显示、视口与动效适配**
  - **双摄对齐半屏 ↔ 原厂全屏视口无缝切换**：默认按双摄挖孔精准对齐半屏视口，下半屏可选纯黑 OLED 熄灭或实时 `PixelCopy` 采样毛玻璃延展背板；开启「背屏全屏模式（原厂视口）」可满铺 `1208×1392` 展示自定义照片/视频壁纸，切换自动重载并带平滑淡入淡出动画；
  - **翻转 / 弯折双摄避让三档可选**：支持重力 `0°/180°` 倒置旋转与半折自动固定摄像头朝下、内容朝上，提供「贴左避让」「居中满幅」「关闭翻转」三档避让方式；
  - **防误触与屏幕保护**：内置 **背屏触摸锁定**（展开态拦截外屏触摸且在 WMS 层阻止抢占焦点，打字时不收起内屏输入法，弯折支架模式下自动放行触摸）、三档防烧屏位移（原厂 AOD / 平衡 / 积极大幅）、无操作超时自动息屏、后置接近传感器平放桌面自动息屏。
- **官方背屏个性化增强（主题商店）**
  - **半屏 / 全屏双分区与真实比例预览**：官方「相册轮播」「壁纸与签名」拆分为 **半屏** 与 **全屏** 两组独立模块，选图调图所见即所得；
  - **解锁视频与 Live 实况图 + 四档播放模式**：解锁官方相册选择器直接选择图片、视频与 Live 动图，模块内提供「循环」「点击重播」「亮屏一次」「仅播一次」四档播放模式；
  - **原厂体验修复**：独立后置光感自动亮度（5 档精细倍率 + 亮度上限保护）、解锁 AI 应用卡社区广场与 Lumi 语音对话、自动隐藏硬件不支持的入口。

## 安装与使用步骤

1. 先在 **KernelSU / SukiSU / Magisk** 中安装并启用 **Magic Mount RS** 与 **Zygisk Next**，确认生效后前往 [@Aragamiz/Madrid2flip Releases](https://github.com/Aragamiz/Madrid2flip/releases) 下载并刷入 `madrid_subscreen_port_v1.0.0.zip`，重启手机；
2. 在本仓库 [Releases 页面](https://github.com/DLAlone/Madrid2flip-MIXFlip1/releases) 根据当前系统下载对应安装包（**HyperOS 4** 下载 `Madrid2flip_MIXFlip1_HyperOS4_v2.0.5.apk`，**HyperOS 3** 下载 `Madrid2flip_MIXFlip1_HyperOS3_v2.0.4.apk`）并安装；
3. 在 **LSPosed** 中启用本模块，并**务必勾选下方全部 7 个推荐作用域（尤其是 `com.xiaomi.subscreencenter`）**；
4. 在 **KernelSU / SukiSU** 超级用户列表中授予模块 Root 权限，重启一次手机使 `system_server` Hook 生效；
5. 打开模块 App，通过「背屏引擎开关」「背屏显示开关」即可随时启停；在「系统设置 → 个性背屏」即可自定义半屏/全屏相册轮播、签名、萌宠与 AI 应用卡。

## 常见问题排查（必看）

- **提示未检测到 KSU 背屏模块 / 系统里找不到 `com.xiaomi.subscreencenter`**：
  - 必须**先安装并启用 Magic Mount RS 与 Zygisk Next**，再刷入 `madrid_subscreen_port_v1.0.0.zip` 并重启；
  - 如果此前是先刷了背屏资源模块、后装的 Magic Mount RS，请在保持 Magic Mount RS 启用状态下**卸载并重新刷入 `madrid_subscreen_port_v1.0.0.zip`**，再重启手机。
- **已挂载背屏模块，但开启背屏瞬间闪退 / 无画面（`LoadedApk` / `Resources.getConfiguration()` 空指针）**：
  - 通常是 **LSPosed 漏勾了 `com.xiaomi.subscreencenter`** 所致：Zygisk Next 会对不在 LSPosed 作用域内的应用执行卸载（`umount`），把 `com.xiaomi.subscreencenter` 自身挂载的 APK 卸掉导致启动秒崩；
  - 解决方法：在 **LSPosed 中勾选 `com.xiaomi.subscreencenter`** 并重启；若同时安装了月虹隐藏（`YH_YC`）、悲伤压缩包（`bszip`）等环境隐藏模块，也请将 `com.xiaomi.subscreencenter` 从隐藏/卸载列表中放行（或在 KernelSU 超级用户中为 `com.xiaomi.subscreencenter` 关闭「卸载模块」）。

## 推荐作用域（LSPosed）

- `系统框架 (android)`
- `com.xiaomi.subscreencenter`
- `com.android.settings`
- `com.android.thememanager`
- `com.miui.securitycore`
- `com.miui.fliphome`
- `com.android.systemui`

## 致谢

- 感谢 [@Aragamiz](https://github.com/Aragamiz) 开源的 **[Madrid2flip](https://github.com/Aragamiz/Madrid2flip)** 原项目与配套小米 18 背屏系统资源模块。
- 感谢 [@yutouyes](https://github.com/yutouyes) 为原项目贡献的背屏防误触锁定、视频壁纸循环、全屏原厂视口、弯折支架模式与后置接近原始流传感器（`33171124`）适配思路与代码。
