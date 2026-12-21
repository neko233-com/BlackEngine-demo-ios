# 平台导出与验收边界

本仓库是 BlackEngine 单一工程多平台演示：`blackengine.project.json` 的 `template` 为 `demo2d`，`gameplay` 指向 `src/gameplay.wang`，启动场景 `assets/main.scene`。同一个工程目录可直接交给 `mini-game.ps1`（微信/抖音）与 `player.ps1`（Android/iOS），不需要为平台复制工程。

## 导出命令（在 BlackEngine 根目录）

> 状态：iOS 导出链路完整可用；微信/抖音/Android 导出依赖的旧 C++ emitter 已退役，对应脚本现会前置报 retired，待迁移 wang-embed 宿主。

```powershell
$p = "../BlackEngine-demo-ios"

pwsh -NoProfile -File tools/mini-game.ps1 -Project $p -Platform wechat
pwsh -NoProfile -File tools/mini-game.ps1 -Project $p -Platform douyin
pwsh -NoProfile -File tools/player.ps1 android -Project $p
pwsh -NoProfile -File tools/player.ps1 android -Project $p -AppBundle
pwsh -NoProfile -File tools/player.ps1 ios -Project $p
# 或一键导出指定平台到 build/export/
pwsh -NoProfile -File tools/demo-repos.ps1 -Action Export -Repos BlackEngine-demo-ios -Platforms ios
```

- 小游戏每次生成新的 `build/wechat-<id>/` 或 `build/douyin-<id>/`；`-OutDir` 必须是不存在的新目录。
- `player.ps1` 默认输出 `dist/projects/<applicationId>/<target>/`；可用 `-OutDir` 指定新目录。
- Android 需要 Wang CLI、NDK、JDK、Android SDK；MuMu/真机安装验证另由 `-VerifyInstall` 或平台测试脚本执行。
- 抖音默认只允许 WebGPU；微信 `backend` 为 `auto`。两者均默认竖屏 `portrait`。
- 不把 AppID 当密钥；不要在 `minigame.settings.json` 写入任何令牌或私钥。

## iOS 打包（wang-embed + Swift）

当前 Wang 已退役 C++ emitter，BlackEngine 的 iOS sprites 工程只走 `wang-embed` 解释执行纯 Wang 玩法（`pack-ios.ps1` 已删除旧 C++ 分支，非 sprites 工程会直接报错）。首次需为两个 iOS target 构建静态库（需要 Xcode SDK，必要时先 `export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`）：

```bash
cd ../wang
cargo build -p wang-embed --release --target aarch64-apple-ios-sim
cargo build -p wang-embed --release --target aarch64-apple-ios
```

导出源码包时指定 Wang CLI 与模拟器库（默认也会尝试使用 `../wang/target/aarch64-apple-ios-sim/release/libwang_embed.a`）：

```powershell
$env:WANG_EXE = "../wang/target/release/wang"
$env:BE_WANG_EMBED_LIB = "../wang/target/aarch64-apple-ios-sim/release/libwang_embed.a"
pwsh -NoProfile -File tools/demo-repos.ps1 -Action Export -Repos BlackEngine-demo-ios -Platforms ios
```

源码包解压后得到 `BlackEngine-iOS.zip`（含 `Player/WangGame.swift`、`gameplay.wanglib`、HD 分层、`game.json`、`Bridge.h`、`libwang_embed.a` 等），不是可直接安装的 IPA。实际构建：

```powershell
# iOS 模拟器 .app（可直接装进 simctl；强制验收：iOS 测试使用 .app，不用 .ipa）
pwsh -NoProfile -File tools/ios/build-sim.ps1 -Package <.../BlackEngine-iOS.zip> -Out <sim-out> -Launch -Udid <simulator-udid>

# 真机架构未签名 IPA（Payload/BlackEngine.app，11 MB 左右）
pwsh -NoProfile -File tools/ios/build-ipa.ps1 -Package <.../BlackEngine-iOS.zip> -Out <ipa-out>
```

`build-sim.ps1` 使用 `xcrun --sdk iphonesimulator swiftc` 直接编译 Swift，Metal shader 通过打包的 `Player.metal` 在运行时编译（离线 Metal 工具链不可用时也不阻塞）；HD 分层按 `game.settings.json` 的 750x1624 设计分辨率渲染并拉伸到屏幕。模拟器下 `PlayerAudio.play` 禁用 AVAudioEngine，以规避无音频设备主机上的 CoreAudio `SIGABRT`；真机保留音频路径。

UI 走 `gameplay.texts()` 10-float 命令流：`PlayerUI.swift` 用 CoreGraphics/CoreText 把面板、血条、武器槽、奖章和文本栅格化为设计分辨率纹理，再在 Metal 精灵后合成；安全区通过 `gameplay.layout` 注入，隐藏 iOS 状态栏；左上语言芯片可在中文/英文间切换，死亡界面点击可重开。

## 配置

`minigame.settings.json` 保存两平台独立配置：

- `wechat.appid`：`wx6ac3f5090a6b99c5`（示例账号，换账号时由导出者确认）。
- `douyin`：未固定 AppID；不配置时导出结果 `localOnly:true`，需在开发者工具绑定本人账号或导出时传 `-AppId`。
- 触摸策略：`tap`/`drag`/`menu`/`choice` 与左上角 `lang` 热区，映射到玩法按键。

`game.settings.json`：`width:750,height:1624` 竖屏；`player.settings.json` 固定 `applicationId`，发布升级只递增 `version`/`build`，不要重新生成。

## 验收边界

| 项目 | 状态 |
| --- | --- |
| Wang `check` 与 `tests/*.test.wang` 解释器测试 | 可本机执行 |
| 微信/抖音小游戏导出目录 | 旧 C++ emitter 已退役，`tools/mini-game.ps1` 现前置报 retired；待迁移 wang-embed/wanglib 宿主 |
| Android APK/AAB 导出 | 旧 C++ emitter 已退役，`tools/player.ps1 android` 现前置报 retired；待迁移 wang-embed 宿主 |
| iOS 模拟器 `.app` 构建与运行 | 已验证：iPhone 17 Pro（iOS 26.1 模拟器）安装启动，HD 场景/角色渲染，完整 HUD 面板/文字/武器槽/死亡界面，连续截图帧变化 |
| iOS 源码包 `BlackEngine-iOS.zip` | 由 `demo-repos.ps1 -Action Export -Platforms ios` 生成，约 34.86 MB |
| iOS 未签名真机 IPA | 由 `build-ipa.ps1` 生成（`BlackEngine-unsigned.ipa`，约 11.07 MB）；缺少 Apple 签名身份/描述文件，未做真机安装验证 |
| iOS 模拟器测试（.app） | **唯一验收方式**：`build-sim.ps1` 生成的 `.app` 用 `simctl install` 安装测试；`.ipa` 不是模拟器测试产物 |