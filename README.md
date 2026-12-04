# 滋滋答题（ScreenSolve）

安卓悬浮球截屏搜题。点一下悬浮球 → 冻结屏幕框选题目 → 图片发给多模态模型 → 答案直接浮在屏幕上，不跳转、不遮挡题目。

独立应用，和豆包 App 无关，Android 8.0（API 26）及以上可装。

## 功能

- **悬浮球**：可拖动，点一下进入框选；框选支持新建、移动、四角缩放，也能一键整屏。
- **答案面板**：屏幕中下部半透明面板，边识别边流式滚字；可收起成右侧圆形角标（只显示答案字母），点角标还原。
- **对话**：完整的聊天页，和悬浮球共用同一段会话——浮窗拍完的题会出现在聊天里，可以继续追问；聊天里说「再拍一题」会触发截屏。
- **模式**：快速模式（直接出答案）与深度思考（先推理再作答）开关。
- **公式**：模型吐出的 LaTeX 在客户端转成可读文本（`\frac{\pi}{2}` → π/2，`\boxed{-2/3}` → -2/3），不依赖 WebView。
- **模型管理**：预设下拉 + 新增/删除模型，支持纯文本模型（先本地 OCR 再发文字）。
- **运行日志**：记录耗时、HTTP 状态、异常原因，方便自查 404 / 超时。

## 编译

需要 JDK 17、Android SDK Platform 34、Build-Tools 34.0.0。

```bash
# 1. 指向自己的 SDK
echo "sdk.dir=/path/to/Android/Sdk" > local.properties

# 2. 构建（首次会下载 Gradle 8.7 与依赖）
./gradlew assembleDebug

# 产物
app/build/outputs/apk/debug/app-debug.apk
```

Android Studio 直接 Open 本目录也可以，同步后 Run。

## 首次配置

App 首页填三项，都在火山方舟控制台拿：

| 配置 | 说明 |
|---|---|
| 接口地址 | 默认 `https://ark.cn-beijing.volces.com/api/v3/chat/completions`，任何 OpenAI 兼容接口都行 |
| API Key | `ark-` 开头 |
| 模型 ID | 控制台里**已开通且支持图片输入**的模型 ID，整段粘贴会自动提取 |

然后「保存配置」→「开始」→ 允许「显示在其他应用上层」→ 允许录屏。悬浮球出现后即可使用。

> 重启手机或点过「停止」后要重新授权录屏，这是 Android 的系统限制。
> 每次截屏系统都会弹一次授权确认，同样绕不过去（Android 14 起更严格）。

## 代码结构

```
app/src/main/java/com/screensolve/app/
├─ MainActivity.kt          配置页：接口、Key、模型、开关、提示词
├─ FloatingService.kt       前台服务：MediaProjection 镜像、悬浮球、答案面板、角标
├─ RegionPickerActivity.kt  冻结屏幕做框选
├─ RegionOverlayView.kt     选框绘制与手势（拖动 / 四角缩放）
├─ ChatActivity.kt          App 内对话页
├─ ShotService.kt           一次性截屏（给对话页用）
├─ ConversationStore.kt     浮窗与对话页共用的会话（内存，最多 24 条）
├─ VisionApi.kt             OpenAI 兼容接口：流式、SSE 解析、错误翻译
├─ Ocr.kt                   ML Kit 中文 OCR（纯文本模型模式）
├─ LatexText.kt             LaTeX → 可读文本（括号配对扫描，支持嵌套）
├─ OptionCheck.kt           选项完整性检查 / 两屏文本合并
├─ Prefs.kt                 配置与模型预设
├─ LogStore.kt / LogActivity.kt  运行日志
```

关键实现点：

- 录屏用 `MediaProjection + VirtualDisplay + ImageReader`，每次取最新帧（`acquireLatestImage` 循环丢弃旧帧）。
- 全程流式（`stream: true`），`delta.content` 逐字回调，`delta.reasoning_content` 单独收集。
- 图片按 1280 宽、JPEG q88 压缩后以 base64 内联发送；跨屏题目会两张一起发。
- 请求失败区分 404 / 401 / 超时并翻译成中文，完整原因写进运行日志。

## 隐私

- API Key 只存在手机本地 `SharedPreferences`（`screen_solve`），不上传任何第三方。
- 截图只发往**你自己填的那个接口地址**；本仓库不含任何密钥、账号或统计数据。
- 无埋点、无统计 SDK。

## 已知限制

- 银行、视频、部分网课 App 用了 `FLAG_SECURE`，录屏只能拿到黑屏。
- 一次只处理一题；多题同屏时只答最上面完整的那一道。
- 会话存在内存里，杀进程后清空。
- 部分纯文本模型不支持 `thinking` 字段，请求会自动去掉该字段重试。

## 图标

`app/src/main/res/mipmap-*/` 下是示例图标，替换成自己的即可（保留多密度 + `mipmap-anydpi-v26` 自适应配置）。底色在 `values/colors.xml` 的 `ic_launcher_background`。

## 协议

MIT，见 [LICENSE](LICENSE)。
