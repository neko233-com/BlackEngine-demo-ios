# BlackEngine-demo-ios

BlackEngine 单工程多平台演示：同一份工程源码与资源，同时导出

| 平台 | 导出入口 | 产物 |
| --- | --- | --- |
| 微信小游戏 | `BlackEngine/tools/mini-game.ps1 -Platform wechat` | 本地小游戏工程目录 |
| 抖音小游戏 | `BlackEngine/tools/mini-game.ps1 -Platform douyin` | 本地小游戏工程目录 |
| Android | `BlackEngine/tools/player.ps1 android -Project <dir>` | APK（加 `-AppBundle` 导出 AAB） |
| iOS | `BlackEngine/tools/player.ps1 ios -Project <dir>` | `BlackEngine-iOS.zip` 源码包；经 `tools/ios/build-sim.ps1` 得模拟器 `.app`（**iOS 测试使用 `.app`，不是 `.ipa`**）；`tools/ios/build-ipa.ps1` 仅用于分离的未签名真机 IPA |

它是独立 BlackEngine `demo2d` gameplay 工程（竖屏 750x1624），不是引擎源码树或子模块。依赖由兄弟仓库 `../BlackEngine` 与 `../wang` 提供。

## 一键导出

在 BlackEngine 根目录：

```powershell
pwsh -NoProfile -File tools/demo-repos.ps1 -Action Export -Repos BlackEngine-demo-ios
```

脚本会把四个平台依次导出到本仓库 `build/export/<platform>-<timestamp>/`，并输出每个产物的路径、字节数与状态。

## 分平台命令

先定位同级仓库（示例路径按本机修改）：

```powershell
$engine = Join-Path (Split-Path $PWD.Path) 'BlackEngine'
$project = $PWD.Path
```

准备 `pwsh 7.5+`、Node 22+、Wang CLI（或 `WANG_EXE`），小游戏导出另需 Emscripten；iOS 导出源包只要求 BlackEngine 自带导出脚本。iOS 实际编译与运行需 Xcode 与 `wang-embed` 的 iOS 静态库（`aarch64-apple-ios-sim`、`aarch64-apple-ios`）；真机安装另需 Apple 签名身份与描述文件。`build-sim.ps1` / `build-ipa.ps1` 直接用 `swiftc` 编译，不强制 XcodeGen。

```powershell
# 微信小游戏
pwsh -NoProfile -File "$engine/tools/mini-game.ps1" -Project $project -Platform wechat
# 抖音小游戏
pwsh -NoProfile -File "$engine/tools/mini-game.ps1" -Project $project -Platform douyin
# Android APK
pwsh -NoProfile -File "$engine/tools/player.ps1" android -Project $project
# Android AAB
pwsh -NoProfile -File "$engine/tools/player.ps1" android -Project $project -AppBundle
# iOS 源包
pwsh -NoProfile -File "$engine/tools/player.ps1" ios -Project $project
```

- 小游戏默认输出到本仓库 `build/<platform>-<唯一标识>/`；`player.ps1` 默认输出到 `BlackEngine/dist/projects/<applicationId>/<target>/`。
- 小游戏 `minigame.settings.json` 已配置微信 AppID `wx6ac3f5090a6b99c5`，抖音未绑定 AppID（`localOnly`，可在开发者工具选择本人账号或导出时传 `-AppId`）。不要把密钥写入仓库。
- iOS 导出的是 `BlackEngine-iOS.zip` 源包；用 BlackEngine 的 `tools/ios/build-sim.ps1` 构建模拟器 `.app` 并实测完整 HUD/安全区；**iOS 测试一律使用 `.app`，不使用 `.ipa`**。`tools/ios/build-ipa.ps1` 只构建未签名 arm64 IPA，真机安装需 Apple 签名身份与描述文件；详见 `docs/platforms.md`。

## 目录

- `src/gameplay.wang`：GPU 玩法入口（固定 tick、确定性，750x1624 竖屏）。
- `src/main.wang` / `src/Anime.wang`：离线软件光栅回放与确定性 PNG 证明。
- `assets/`：场景、精灵图集、HD 分层、音频、图标。
- `player.settings.json`：固定应用身份，勿改 `applicationId`。
- `minigame.settings.json`：微信与抖音两平台配置。
- `game.settings.json`：标题、尺寸、速度、调色板。
- `docs/platforms.md`：平台导出与验收边界。

## 本地纯 Wang 检查

```powershell
$w = (Get-Command wang -CommandType Application | Select-Object -First 1).Source
& $w check src/main.wang
& $w check src/gameplay.wang
& $w test tests/Demo2d.test.wang -j 1
& $w test tests/gameplay.test.wang -j 1
```

## 验证边界

源码检查与纯 Wang 测试可在开发机完成；小游戏开发者工具、Android 模拟器/真机、iOS Xcode 构建与真机签名属于宿主环境验收，本仓库不伪造结果。未验证项以实际导出日志为准。
