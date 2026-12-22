# ScreenCoreDock v0.4.6

## 版本号

- 包名：`com.voring.screencoredock`
- 版本：`0.4.6`
- 依赖：`mobilesubstrate, com.susudear.screencore`
- 架构：`iphoneos-arm64`（编译 arm64 + arm64e）
- 打包方案：`roothide`

## 本版：去掉自绘动画，改成一帧直达

v0.4.5 把两段动画压成一段，但仍会闪一下：自绘那段动画本身要从「把容器撑回全屏」起步，这一帧会被提交到屏幕。

本版把自绘动画整段删除：

- 仍然 hook `-sc_animatePresentationWithDuration:`，这一次把时长压成 `0`（ScreenCore 流程照走、状态照装）。
- `orig_openFrontmostApplicationAsSplit:` 与 `sc_dockSession:fromCorner:` 包进**同一个 `CATransaction`** 并 `setDisableActions:YES`，中间的「大浮窗」状态不提交，屏幕只提交最终侧贴。
- 不再改容器 `bounds`/`center`/`transform`，不动 App 的场景尺寸，不会再有内容重排。

结果：全屏 → 右上角侧贴，硬切，无过渡帧。

## 偏好

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `SeamlessDockTransition` | YES | NO 则完全恢复 v0.4.4 的两段动画 |

`TransitionDuration` / `TransitionDamping` 在 0.4.6 已不再读取。

## 日志

`/var/mobile/Library/Logs/ScreenCoreDock.log`：

- `presentation hook -> <类名>`：presentation hook 安装目标。
- `instant dock: result=1`：这次走的是瞬间到位路径。

# ScreenCoreDock v0.4.5

## 版本号

- 包名：`com.voring.screencoredock`
- 版本：`0.4.5`
- 依赖：`mobilesubstrate, com.susudear.screencore`
- 架构：`iphoneos-arm64`（编译 arm64 + arm64e）
- 打包方案：`roothide`

## 本版：无缝过渡——两段动画合成一段

### 问题

「全屏→侧贴」实际是两段动画抢同一个 layer：

1. `orig_openFrontmostApplicationAsSplit:` 内部已经以「大浮窗 frame」启动 presentation 弹簧动画；
2. 我们的 hook 在同一个 runloop 紧接着 `sc_dockSession:fromCorner:`，又改一次几何。

观感就是「先弹成较大的浮窗，再缩到右上角」。

### 做法

- 运行时扫出实现 `-sc_animatePresentationWithDuration:` 的类并 hook，在**本次打开**（`sc_seamlessActive`）时把时长压成 `0`。ScreenCore 的流程照走、状态照装，只是视觉上瞬间到位，不会触发动画完成回调异常。
- 随后照旧 `sc_dockSession:fromCorner:`，容器瞬间落到 dock 后的终态。
- 读 dock 后的终态（`bounds` / `center` / `transform`），把容器**摆回全屏**当起点，再用一段 spring 动画把它送到终态。全程只有一段：全屏 → 右上角侧贴。

容器查找：遍历窗口层级里的 `SCFloatingContainerView`（同级取最上层、要求可见且非空）。找不到就退回 ScreenCore 原动画，不会更糟。

### 新增偏好（`com.voring.screencoredock`，改完立即生效）

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `SeamlessDockTransition` | YES | 总开关；NO 则完全恢复 v0.4.4 的两段动画 |
| `TransitionDuration` | 0.34 | 这一段动画的时长（秒，0.05–1.0） |
| `TransitionDamping` | 0.86 | 弹簧阻尼（0.4–1.0，越接近 1 越不弹） |

### 日志

`/var/mobile/Library/Logs/ScreenCoreDock.log` 会写：

- `presentation hook -> <类名>`：presentation hook 装到了哪个类（没这行说明没装到）。
- `seamless: host=... endSize=... endT=... dur=...`：这次过渡的几何与参数。
- `seamless: done finished=1`：一段动画收尾。
- `seamless: 没找到浮窗容器`：退回原动画。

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
