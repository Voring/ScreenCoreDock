# ScreenCoreDock v0.4.4

## 版本号

- 包名：`com.voring.screencoredock`
- 版本：`0.4.4`
- 依赖：`mobilesubstrate, com.susudear.screencore`
- 架构：`iphoneos-arm64`（编译 arm64 + arm64e）
- 打包方案：`roothide`

## 本版：修复从左侧拖动到底部不触发全屏

### 问题

从浮窗顶部、底部、右侧区域条起手拖到底部中央窄条，松手都能转全屏；从左侧区域条起手拖到底部，却变成关闭浮窗。

### 原因

四个区域条（Top/Left/Bottom/Right）上同时挂了 tap 和 pan 两种手势，`accessibilityIdentifier` 只在区域条上设一次，tap 与 pan 共用同一标识，手势对象本身不携带“是点击还是拖动”的信息。

v0.3.1 的“左侧手势区改为关闭”写在 `sc_handleFullscreenTap:` 入口里按 identifier 判断，而“拖底转全屏”复用同一入口并把同一个 `gesture` 原样传入。于是从左侧拖到底部时 `[gesture view]` 返回的仍是左侧条，identifier 命中 `LeftMoveFullscreen`，被改写为 `sc_handleCloseTap:`，全屏请求被拦成关闭。

### 改动

`hook_handleFullscreenTap` 的改写条件收窄为「点击」：

```objc
if ([gesture isKindOfClass:[UITapGestureRecognizer class]] &&
    ident && [ident isEqualToString:@"ScreenCore.Split.LeftMoveFullscreen"]) {
```

- 点击左侧区域条：仍关闭浮窗，与 v0.3.1 ~ v0.4.3 一致；
- 拖动（含从左侧起手）：一律走 `orig_handleFullscreenTap`，拖底转全屏恢复正常；
- 不新增任何状态变量、标志位或额外判定。

### 未改动

- 顶部点击转全屏、右/下侧点击关闭；
- 拖到底部中央窄条（75pt × 134pt）转全屏的判定；
- 打开分屏后固定贴右侧、横屏侧贴与 1/4 缩放重排、转进横屏不强制收回；
- 通知中心与锁屏收起行为交回 ScreenCore 原生。
