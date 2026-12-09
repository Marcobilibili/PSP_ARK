# PSP XMB 便携启动版

> **先读这条**：双击启动器时若 Windows 提示「已保护你的电脑」或杀毒软件报警，这是 PyInstaller 单文件打包的**误报**。点「更多信息」→「仍要运行」，或把整个 PSP_ARK 文件夹加入杀毒软件白名单后再启动即可。

|                         |    |
| ----------------------- | -- |
| [English](README_EN.md) | 中文 |

> 在你的 Windows 电脑上，用 PPSSPP 直接启动索尼原版的 PSP 系统界面（XMB / VSH），  
> 享受高清渲染和一键启动的怀旧体验。

## 这是什么

这是一个**免安装、可直接拷走的 PSP 怀旧启动环境**。它把 PPSSPP 模拟器、ARK 补丁和启动器组合好，双击启动器就能直接进入索尼原版的 XMB 主界面——就是当年 PSP 开机看到的那个波浪背景菜单。

它不是一台 PSP，也不是重新画出来的仿制菜单，而是**让模拟器真正运行 PSP 原版系统界面**。

## 能做什么

- 直接进 XMB：开机音乐、波浪背景、真实菜单和音效，全是索尼原版
- 高清渲染：默认 4x（1920×1088），可在启动器中选择原生（480×272）至 6x，比真机清晰得多
- 一键全屏：在启动器中勾选全屏，无需每次点菜单
- 从 XMB 启动游戏：ISO / CSO 镜像、EBOOT.PBP 文件夹游戏都能列出并运行
- 完全便携：整个文件夹拷到 U 盘或别的电脑就能用，不依赖安装路径
- 作者链接：启动器窗口左下角的「关于作者」按钮，点击可打开 Marco 的 B 站主页

## 下载与校验

正式发布包（Release）附带 `SHA256SUMS.txt`，逐行列出每个文件的 SHA-256 校验值。下载后可用系统自带工具核对：

```
在 PowerShell 里执行：
Get-FileHash .\PSP_ARK_v1.0.zip -Algorithm SHA256
```

把输出的哈希值与 `SHA256SUMS.txt` 中对应的一行比对，一致即文件完整、未被篡改。

## 怎么开始

### 第一步：获取固件（必做）

本包**不含任何索尼文件**。要运行 XMB，你需要 PSP 6.61 官方系统更新程序，请从索尼官方服务器自行下载：

[官方 6.61 更新程序（playstation.org）](http://du01.psp.update.playstation.org/update/psp/image/us/2014_1212_6be8878f475ac5b1a499b95ab2f7d301/EBOOT.PBP)

下载得到一个 `EBOOT.PBP` 文件。

### 第二步：安装固件

打开 PPSSPP 主界面，进入设置（两种方法任选其一，打开的是同一个页面）：

- 方法一：点击屏幕右上角的「游戏设置」按钮（扳手图标）
- 方法二：点击顶部菜单栏的「游戏设置(G)」，在展开的菜单里选「更多设置」

在设置页面左侧点击「系统设置」，在右侧列表找到并点击「PSP 固件 (XMB)」，再点「安装 PSP 固件更新」。

选中刚才下载的 `EBOOT.PBP`，确认安装。装完后 PPSSPP 会把固件解压到 `memstick\PSP\NAND\flash0`，XMB 才能启动。

> 没装固件就启动会报 `vshmain.prx 缺失`，这是正常的——装完固件就好了。

### 第三步：放入游戏

把你的游戏放到对应目录（详见下一节）。本包不含任何游戏，请自行准备。

### 第四步：启动

双击 `PSP原生系统启动器.exe` —— 弹出标题为 **Marco** 的窗口，选择「渲染倍率（游戏内分辨率）」和「是否全屏」，点「运行」即直接进入 XMB。默认 4x + 全屏。

> 不通过启动器、直接双击 `PPSSPPWindows64.exe` 时，PPSSPP 使用自身配置（默认 1x 窗口模式），这不是故障；4x + 全屏是启动器传入的参数。

## 游戏放哪

路径里的 `X:` 是你存放本文件夹的磁盘，`XXX` 是从盘符到 PSP_ARK 之间的目录（比如 `Users\你的名字\Desktop`）。举例：如果你的文件夹在 `C:\Users\marco\Desktop\PSP_ARK\`，下面所有 `X:\XXX\PSP_ARK\` 就是指它。

**ISO 镜像（光盘游戏）**

```
X:\XXX\PSP_ARK\memstick\ISO\游戏名.iso
```

放进去后 XMB 的 Game 栏会自动列出。支持 ISO / CSO。

**文件夹游戏（EBOOT.PBP，比如自制软件、PS1 游戏）**

```
X:\XXX\PSP_ARK\memstick\PSP\GAME\游戏名\EBOOT.PBP
```

必须套一层文件夹，不能直接把 EBOOT.PBP 丢在 GAME 根目录下。

## 音乐 / 图片 / 视频 / 主题放哪

按真机 PSP 的路径结构放置，`X:\XXX\PSP_ARK\` 仍指本文件夹：

| 内容 | 路径 |
| --- | --- |
| 音乐 | `X:\XXX\PSP_ARK\memstick\MUSIC\` |
| 图片 | `X:\XXX\PSP_ARK\memstick\PICTURE\` |
| 视频 | `X:\XXX\PSP_ARK\memstick\VIDEO\` |
| 主题 | `X:\XXX\PSP_ARK\memstick\PSP\THEME\` |

视频请转成 PSP 可识别的格式（H.264 Baseline、480×272、AAC 音频），否则 XMB 里不会显示。主题按 PSP 主题格式放入各自的文件夹。

## 按键设置

退出 XMB，回到 PPSSPP 主界面（Games 那一页），进入 `Settings -> Controls`，按键映射和系统快捷键都在这里，改完保存，下次进 XMB 生效。

当前已设置的系统快捷键（都在小键盘区）：

| 按键      | 功能              |
| ------- | --------------- |
| 小键盘 `+` | 音量调高            |
| 小键盘 `-` | 音量调低            |
| 小键盘 `*` | 亮度调节（暂时无法使用）    |
| 小键盘 `/` | PSP 音符键（暂时无法使用） |

## 注意事项

- XMB 里不能用即时存档 / 回溯
- 游戏只认 ISO / CSO：ZSO 能列出但起不来，CHD 检测不到
- 首次进 XMB 会弹一个区码错误，按 ○ 关掉即可
- 整个文件夹拷到别的机器也能用，启动器用的是相对路径
- 首次运行 PPSSPP 会在 `SYSTEM` 目录自动生成空配置文件，属正常现象

## 法律声明

本仓库**不包含任何索尼公司的文件或游戏镜像**，仅提供配置说明和启动器。

- 系统固件请从索尼官方服务器获取，并用于你合法拥有的设备
- 游戏镜像请自行准备，本仓库不提供、不链接任何游戏资源
- PPSSPP 是开源模拟器项目，ARK 是开源自定义固件项目，版权归各自作者所有

## 方案署名与致谢

### 方案作者

本套「在 Windows 上通过 PPSSPP 启动索尼原版 PSP XMB」的方案，由 **Marco** 独立研究、整合与验证。
具体工作包括：整体思路设计、PPSSPP devbuild 与原版 XMB 启动流程的跑通、ARK vshctrl 的接入、
4x/8x 高清渲染与全屏参数验证、ISO/CSO 与 EBOOT.PBP 在 XMB 中列出的目录结构、
音乐/图片/视频/主题的媒体路径核对，以及一键启动器和中英文说明文档的编写。

### 开源致谢

- **PPSSPP** —— https://github.com/hrydgard/ppsspp  
  作者 Henrik Rydgård（hrydgard）及全体贡献者，GPL-2.0 许可。
- [PPSSPP XMB 官方使用文档](https://www.ppsspp.org/docs/getting-started/how-to-run-the-xmb/) —— VSH 启动说明。
- **ARK-4** —— https://github.com/PSP-Archive/ARK-4  
  ARK-4 Team（主要开发者 JoseAaronLopezGarcia / arthrnus 等）；其 vshctrl 组件使 XMB 能列出 `memstick\ISO` 下的游戏镜像。

### 版权声明

PPSSPP 与 ARK 的版权归各自作者所有，遵循各自许可证。本方案仅为配置与集成说明，
与上述项目无隶属关系，不代表其官方立场。PSP 系统文件版权归索尼所有，需用户自行从官方渠道获取。
