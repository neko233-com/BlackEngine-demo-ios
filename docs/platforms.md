# 平台导出与验收边界

本仓库是 BlackEngine 单一工程多平台演示：`blackengine.project.json` 的 `template` 为 `demo2d`，`gameplay` 指向 `src/gameplay.wang`，启动场景 `assets/main.scene`。同一个工程目录可直接交给 `mini-game.ps1`（微信/抖音）与 `player.ps1`（Android/iOS），不需要为平台复制工程。

## 导出命令（在 BlackEngine 根目录）

```powershell
$p = "../BlackEngine-demo-ios"


pwsh -NoProfile -File tools/mini-game.ps1 -Project $p -Platform wechat
pwsh -NoProfile -File tools/mini-game.ps1 -Project $p -Platform douyin
pwsh -NoProfile -File tools/player.ps1 android -Project $p
pwsh -NoProfile -File tools/player.ps1 android -Project $p -AppBundle
pwsh -NoProfile -File tools/player.ps1 ios -Project $p
```

- 小游戏每次生成新的 `build/wechat-<id>/` 或 `build/douyin-<id>/`；`-OutDir` 必须是不存在的新目录。
- `player.ps1` 默认输出 `dist/projects/<applicationId>/<target>/`；可用 `-OutDir` 指定新目录。
- Android 需要 Wang CLI、NDK、JDK、Android SDK；MuMu/真机安装验证另由 `-VerifyInstall` 或平台测试脚本执行。
- iOS 只生成源码包 `BlackEngine-iOS.zip`（AOT 单元 + Swift UIScene + Metal + XcodeGen 工程描述），不是 IPA。在装好 Xcode/XcodeGen 的 Mac 上解压并归档；真机签名与运行未在仓库内验证。
- 抖音默认只允许 WebGPU；微信 `backend` 为 `auto`。两者均默认竖屏 `portrait`。
- 不把 AppID 当密钥；不要在 `minigame.settings.json` 写入任何令牌或私钥。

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
| 微信/抖音小游戏导出目录 | 由 BlackEngine `tools/mini-game.ps1` 生成；IDE 与真机另验 |
| Android APK/AAB 导出 | 由 BlackEngine `tools/player.ps1` 生成；模拟器/真机另验 |
| iOS 源码包 | 由 BlackEngine `tools/pack-ios.ps1` 生成；Xcode 编译、签名、真机未验证 |
