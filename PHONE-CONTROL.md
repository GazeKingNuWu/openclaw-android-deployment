# OpenClaw 手机控制方案

## 架构说明

```
┌─────────────────────────────────────────────────────────────┐
│ 手机 (Termux)                                                │
│                                                              │
│  ┌─────────────────┐     ┌─────────────────────────────┐   │
│  │ OpenClaw Gateway│────▶│ Termux:API (控制手机硬件)    │   │
│  │ (AI 对话处理)   │     │ - 相机、位置、短信、电话等   │   │
│  └─────────────────┘     └─────────────────────────────┘   │
│         │                              │                    │
│         │ exec 调用                    │ API 调用           │
│         ▼                              ▼                    │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ termux-camera-photo, termux-location, 等命令        │   │
│  └─────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

## 方案一：Termux:API（推荐）

### 安装步骤

1. **安装 Termux:API App（必须）**
   - 从 F-Droid 安装: https://f-droid.org/packages/com.termux.api/
   - 或从 GitHub 下载 APK

2. **Termux 中已安装的包**
   ```bash
   pkg install termux-api
   ```

### 可用功能

| 功能 | 命令 | 说明 |
|------|------|------|
| 相机拍照 | `termux-camera-photo` | 拍摄照片 |
| 位置获取 | `termux-location` | 获取 GPS 位置 |
| 短信发送 | `termux-sms-send` | 发送短信 |
| 短信列表 | `termux-sms-list` | 获取短信列表 |
| 电话拨打 | `termux-telephony-call` | 拨打电话 |
| 通讯录 | `termux-contact-list` | 获取联系人 |
| 通知 | `termux-notification` | 发送通知 |
| 剪贴板 | `termux-clipboard-get/set` | 读写剪贴板 |
| 电池状态 | `termux-battery-status` | 获取电池信息 |
| WiFi | `termux-wifi-*` | WiFi 控制 |
| TTS | `termux-tts-speak` | 语音合成 |
| 语音识别 | `termux-speech-to-text` | 语音转文字 |
| 手电筒 | `termux-torch` | 控制闪光灯 |
| 振动 | `termux-vibrate` | 振动反馈 |
| 亮度 | `termux-brightness` | 调节屏幕亮度 |
| 音量 | `termux-volume` | 调节音量 |

### 在 OpenClaw 中使用

通过 `exec` 工具调用：

```bash
# 拍照
termux-camera-photo -o ~/photo.jpg

# 获取位置
termux-location

# 发送短信
termux-sms-send -n 13800138000 "Hello from OpenClaw!"

# 发送通知
termux-notification --title "OpenClaw" --content "任务完成!"

# 语音播报
termux-tts-speak "你好，我是 OpenClaw 助手"
```

---

## 方案二：OpenClaw Node App

### 安装步骤

1. 下载 OpenClaw Android App
2. 连接到本地 Gateway: `ws://127.0.0.1:18789`
3. 配对后即可控制

### 优势

- 原生集成 OpenClaw
- 支持 Canvas 显示
- 支持语音对话
- 更完整的控制能力

---

## 方案三：ADB 控制（已可用）

通过 SSH + ADB 控制手机：

```bash
# 截图
adb shell screencap -p /sdcard/screenshot.png

# 模拟点击
adb shell input tap x y

# 模拟滑动
adb shell input swipe x1 y1 x2 y2

# 发送按键
adb shell input keyevent KEYCODE_HOME
```

---

## 推荐方案

**最佳组合：Termux:API + OpenClaw exec 调用**

1. 安装 Termux:API App
2. 在 OpenClaw 对话中通过 exec 调用 termux-* 命令
3. AI 可以直接控制手机硬件

### 示例对话

```
用户: 拍一张照片看看
AI: [执行 termux-camera-photo 命令] 拍照完成！

用户: 我在哪里？
AI: [执行 termux-location 命令] 你在北京市朝阳区...

用户: 发个通知提醒我
AI: [执行 termux-notification 命令] 通知已发送！
```
