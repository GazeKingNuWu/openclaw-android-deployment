# OpenClaw Android Termux 完整部署指南

> 基于真实部署经验整理 | 测试设备: 华为 Honor 8 (FRD-AL00), Android 7.0, arm64-v8a
> 
> 部署日期: 2026-03-31

---

## 目录

1. [概述](#概述)
2. [架构说明](#架构说明)
3. [准备工作](#准备工作)
4. [部署步骤](#部署步骤)
5. [配置详解](#配置详解)
6. [手机控制功能](#手机控制功能)
7. [常见问题](#常见问题)
8. [注意事项](#注意事项)
9. [维护与故障排除](#维护与故障排除)
10. [附录](#附录)

---

## 概述

### 什么是 OpenClaw

OpenClaw 是一个开源的个人 AI 助手框架，支持多种模型提供商。本项目将 OpenClaw 部署到 Android 手机的 Termux 环境中，实现：

- 在手机上运行 AI 助手
- 通过电脑浏览器远程控制
- 手机硬件控制（相机、位置、短信等）
- SSH 远程管理

### 部署成果

| 功能 | 状态 | 说明 |
|------|------|------|
| OpenClaw Gateway | ✅ 运行中 | 端口 18789 |
| SSH 远程登录 | ✅ 已配置 | 端口 8022 |
| XXXX XXX XXXX | ✅ 已配置 | 默认模型 |
| Termux:API | ✅ 已安装 | 手机控制 |
| ADB 端口转发 | ✅ 已配置 | 电脑访问 |

---

## 架构说明

### 整体架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                          电脑 (控制端)                               │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │   浏览器    │    │ SSH 客户端  │    │   ADB       │             │
│  │ Control UI │    │  Terminal   │    │  端口转发   │             │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘             │
│         │                  │                  │                     │
│         │ localhost:18790  │ localhost:8022  │ ADB forward         │
│         ▼                  ▼                  ▼                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                    USB / WiFi ADB 连接
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        手机 (运行端)                                 │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                     Termux 环境                               │  │
│  │                                                               │  │
│  │   ┌─────────────────┐     ┌─────────────────────────────┐   │  │
│  │   │ OpenClaw Gateway│────▶│        Node.js 24           │   │  │
│  │   │ (AI 对话处理)   │     │  (运行时环境)               │   │  │
│  │   │ Port: 18789     │     └─────────────────────────────┘   │  │
│  │   │ Bind: 0.0.0.0   │                                        │  │
│  │   └────────┬────────┘                                        │  │
│  │            │                                                  │  │
│  │            │ 调用 termux-* 命令                               │  │
│  │            ▼                                                  │  │
│  │   ┌─────────────────────────────────────────────────────┐   │  │
│  │   │              Termux:API App                          │   │  │
│  │   │  相机 | 位置 | 短信 | 电话 | 通知 | TTS | 更多...    │   │  │
│  │   └─────────────────────────────────────────────────────┘   │  │
│  │                                                               │  │
│  │   ┌─────────────────┐                                        │  │
│  │   │   SSH Server    │◄──── SSH 端口 8022                    │  │
│  │   │   (远程管理)    │                                        │  │
│  │   └─────────────────┘                                        │  │
│  │                                                               │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  IP: 192.168.3.x (局域网)                                           │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 数据流向

```
用户请求 ──▶ 浏览器 ──▶ ADB端口转发 ──▶ Termux Gateway ──▶ AI 模型
                                                          │
                                                          ▼
                                                    XXXXX XXXXX API
                                                          │
                                                          ▼
                                                    响应返回
```

### 端口说明

| 端口 | 服务 | 说明 |
|------|------|------|
| 18789 | Gateway | OpenClaw 主服务 |
| 8022 | SSH | 远程登录管理 |
| 18790 | ADB转发 | 电脑访问 Gateway |

---

## 准备工作

### 硬件要求

| 项目 | 最低要求 | 推荐配置 |
|------|----------|----------|
| Android 版本 | 7.0+ | 10.0+ |
| RAM | 2GB | 4GB+ |
| 存储空间 | 500MB | 1GB+ |
| CPU 架构 | arm64-v8a | arm64-v8a |

### 软件下载

#### 必需软件

1. **Termux App**
   - 官方来源: F-Droid（推荐）
   - GitHub: https://github.com/termux/termux-app/releases
   - ⚠️ 不要从 Google Play 安装（版本过旧）

2. **Termux:API App**（用于手机控制）
   - GitHub: https://github.com/termux/termux-api/releases
   - 直接下载: 
     ```
     https://github.com/termux/termux-api/releases/download/v0.53.0/termux-api-app_v0.53.0+github.debug.apk
     ```

#### 电脑端软件

- **ADB (Android Debug Bridge)**
  - macOS: `brew install android-platform-tools`
  - Linux: `sudo apt install adb`
  - Windows: 从官网下载 platform-tools

---

## 部署步骤

### 第一步：手机端准备

#### 1.1 开启开发者选项

```
设置 → 关于手机 → 连续点击"版本号" 7次 → 开发者选项已开启
```

#### 1.2 开启 USB 调试

```
设置 → 开发者选项 → USB 调试 → 开启
```

#### 1.3 安装 Termux App

从 F-Droid 或 GitHub 下载安装 Termux。

**重要提示：**
- 不要从 Google Play 安装
- F-Droid 版本更新更频繁
- 建议同时安装 F-Droid 应用商店

### 第二步：配置国内镜像源（重要）

打开 Termux，执行以下命令：

```bash
# 切换到清华镜像
sed -i 's@packages.termux.org@mirrors.tuna.tsinghua.edu.cn/termux@g' $PREFIX/etc/apt/sources.list

# 更新包列表
pkg update

# 升级已安装包
pkg upgrade -y
```

**⚠️ 注意：** 这一步非常重要，国内网络直连 Termux 官方源非常慢或无法连接。

### 第三步：安装依赖

```bash
# 安装 Node.js 和必要工具
pkg install -y nodejs-lts git wget curl openssh

# 配置 npm 国内镜像
npm config set registry https://registry.npmmirror.com
```

### 第四步：安装 OpenClaw

```bash
# 安装 OpenClaw
npm install -g openclaw@latest

# 验证安装
openclaw --version
```

### 第五步：初始配置

```bash
# 运行初始设置
openclaw setup

# 创建必要目录
mkdir -p ~/.openclaw/agents/main/agent
```

### 第六步：配置模型

创建配置文件 `~/.openclaw/openclaw.json`：

```json
{
  "agent": {
    "model": "XXXXXX/XXXXXXX"
  },
  "gateway": {
    "port": 18789,
    "bind": "lan",
    "controlUi": {
      "dangerouslyAllowHostHeaderOriginFallback": true
    }
  },
  "models": {
    "providers": {
      "XXXXXX": {
        "baseUrl": "https://XXXXX",
        "apiKey": "YOUR_XXXX_API_KEY",
        "api": "openai-completions"
      }
    }
  }
}
```

### 第七步：配置 SSH（远程管理）

```bash
# 设置密码（可选，建议使用密钥）
# passwd

# 启动 SSH 服务
sshd

# 查看 IP 地址
ifconfig wlan0 | grep inet
```

### 第八步：启动 Gateway

```bash
# 前台运行（调试用）
openclaw gateway --verbose

# 后台运行（推荐）
nohup openclaw gateway --verbose > ~/gateway.log 2>&1 &

# 查看日志
tail -f ~/gateway.log
```

### 第九步：电脑端配置

#### 9.1 ADB 连接

```bash
# USB 连接后查看设备
adb devices

# 设置端口转发（Gateway）
adb forward tcp:18790 tcp:18789

# 设置端口转发（SSH）
adb forward tcp:8022 tcp:8022
```

#### 9.2 SSH 免密登录

```bash
# 生成密钥（如没有）
ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa

# 复制公钥到手机
ssh-copy-id -p 8022 localhost

# 或手动复制
cat ~/.ssh/id_rsa.pub | ssh -p 8022 localhost "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

#### 9.3 访问 Control UI

```bash
# 获取访问 Token
ssh -p 8022 localhost "openclaw dashboard --no-open"

# 浏览器访问
# http://localhost:18790/#token=YOUR_TOKEN
```

### 第十步：安装 Termux:API（手机控制）

```bash
# 在 Termux 中安装 API 包
pkg install termux-api

# 在电脑上通过 ADB 安装 App
# 先下载 APK，然后：
adb install termux-api-app_v0.53.0+github.debug.apk
```

---

## 配置详解

### 目录结构

```
~/.openclaw/
├── openclaw.json              # 主配置文件
├── workspace/                 # 工作目录
├── credentials/              # 凭证存储
└── agents/
    └── main/
        └── agent/
            ├── models.json        # 模型配置
            └── auth-profiles.json # API Keys
```

### 主配置文件 (openclaw.json)

```json5
{
  // 元数据
  "meta": {
    "lastTouchedVersion": "2026.3.28",
    "lastTouchedAt": "2026-03-31T03:05:00.000Z"
  },
  
  // Agent 配置
  "agents": {
    "defaults": {
      "model": {
        "primary": "XXXXXX/XXXXXXX"
      },
      "workspace": "/data/data/com.termux/files/home/.openclaw/workspace"
    }
  },
  
  // 模型提供商配置
  "models": {
    "providers": {
      "XXXXXX": {
        "baseUrl": "https://XXXXXX",
        "apiKey": "XXXXXX-xxx...",
        "api": "openai-completions"
      }
    }
  },
  
  // Gateway 配置
  "gateway": {
    "port": 18789,
    "bind": "lan",  // 重要：绑定到 LAN 才能远程访问
    "controlUi": {
      "dangerouslyAllowHostHeaderOriginFallback": true  // 允许跨域
    },
    "auth": {
      "mode": "token",
      "token": "YOUR_TOKEN"
    }
  }
}
```

### auth-profiles.json 配置

```json
{
  "version": 1,
  "profiles": {
    "XXXXXXX:default": {
      "type": "api_key",
      "provider": "XXXXX",
      "apiKey": "XXXXXX-xxx..."
    }
  },
  "lastGood": {
    "XXXXXXX": "XXXXXXX:default"
  }
}
```

### 重要配置项说明

| 配置项 | 作用 | 注意事项 |
|--------|------|----------|
| `gateway.bind` | 网络绑定 | 必须为 `lan` 才能远程访问，`loopback` 仅本机 |
| `controlUi.dangerouslyAllowHostHeaderOriginFallback` | 跨域支持 | 远程访问必须为 `true` |
| `models.providers.*.apiKey` | API 密钥 | 安全存储，不要泄露 |
| `agents.defaults.model.primary` | 默认模型 | 格式：`provider/model-id` |

---

## 手机控制功能

### Termux:API 功能列表

| 功能 | 命令 | 权限要求 |
|------|------|----------|
| 相机拍照 | `termux-camera-photo` | 相机权限 |
| 位置获取 | `termux-location` | 位置权限 |
| 短信发送 | `termux-sms-send` | 短信权限 |
| 短信列表 | `termux-sms-list` | 短信权限 |
| 电话拨打 | `termux-telephony-call` | 电话权限 |
| 通讯录 | `termux-contact-list` | 通讯录权限 |
| 通知 | `termux-notification` | 通知权限 |
| 剪贴板 | `termux-clipboard-get/set` | 无 |
| 电池状态 | `termux-battery-status` | 无 |
| WiFi 信息 | `termux-wifi-connectioninfo` | 位置权限 |
| TTS 语音 | `termux-tts-speak` | 无 |
| 语音识别 | `termux-speech-to-text` | 麦克风权限 |
| 手电筒 | `termux-torch` | 相机权限 |
| 振动 | `termux-vibrate` | 无 |

### 使用示例

```bash
# 拍照（后置摄像头）
termux-camera-photo -c 1 ~/photo.jpg

# 获取电池状态
termux-battery-status | jq '.percentage'

# 发送通知
termux-notification --title "OpenClaw" --content "任务完成"

# 语音播报
termux-tts-speak "你好，我是 OpenClaw 助手"

# 发送短信
termux-sms-send -n 13800138000 "测试短信"
```

### 在 OpenClaw 中使用

用户可以通过对话让 AI 调用这些功能：

```
用户: 帮我拍张照片
AI: [执行 termux-camera-photo] 拍照完成！

用户: 手机电量多少？
AI: [执行 termux-battery-status] 当前电量 85%

用户: 发个通知提醒我
AI: [执行 termux-notification] 通知已发送
```

---

## 常见问题

### Q1: Gateway 启动失败：端口被占用

**症状：**
```
Error: listen EADDRINUSE: address already in use :::18789
```

**解决方案：**
```bash
# 查找并杀掉占用进程
pkill -f openclaw

# 或使用其他端口
openclaw gateway --port 8080
```

### Q2: 无法从电脑访问手机 Gateway

**症状：** 浏览器无法连接到 `localhost:18790`

**检查清单：**
1. ADB 端口转发是否设置？
   ```bash
   adb forward --list
   adb forward tcp:18790 tcp:18789
   ```

2. Gateway 是否绑定到 `lan`？
   ```bash
   # 检查配置
   cat ~/.openclaw/openclaw.json | grep bind
   ```

3. 手机和电脑是否在同一网络？

### Q3: 模型调用失败：No API key found

**症状：**
```
No API key found for provider "XXXXX"
```

**解决方案：**
```bash
# 检查 auth-profiles.json
cat ~/.openclaw/agents/main/agent/auth-profiles.json

# 重新配置 API Key
openclaw config set models.providers.XXXXXX.apiKey YOUR_KEY
```

### Q4: Termux:API 命令无响应

**症状：** 执行 `termux-*` 命令后卡住

**原因：** Termux:API App 未安装或未授权

**解决方案：**
1. 确认已安装 Termux:API App
2. 打开 App 授予相应权限
3. 在 Termux 中执行 `pkg install termux-api`

### Q5: SSH 连接被拒绝

**症状：**
```
Connection refused
```

**解决方案：**
```bash
# 确认 sshd 正在运行
ps | grep sshd

# 启动 sshd
sshd

# 检查端口
netstat -tlnp | grep 8022
```

### Q6: Node.js 版本过低

**症状：**
```
Error: Node.js version not supported
```

**解决方案：**
```bash
# 安装 Node.js LTS 版本
pkg uninstall nodejs
pkg install nodejs-lts

# 检查版本
node -v  # 应该是 v20+ 或 v22+
```

### Q7: 手机息屏后服务断开

**解决方案：**
```bash
# 方法1: 使用 Wake Lock
pkg install termux-api
termux-wake-lock

# 方法2: 禁用电池优化
设置 → 应用 → Termux → 电池 → 无限制

# 方法3: 使用 tmux 保持会话
pkg install tmux
tmux new -s openclaw
openclaw gateway
# Ctrl+B, D 分离会话
```

---

## 注意事项

### 安全相关

1. **API Key 保护**
   - 不要在代码仓库中提交 API Key
   - 定期更换 API Key
   - 使用环境变量存储敏感信息

2. **网络安全**
   - 仅在可信网络中使用
   - 使用 Tailscale 等 VPN 进行远程访问
   - 不要暴露 Gateway 到公网

3. **SSH 安全**
   - 使用密钥认证而非密码
   - 定期更换 SSH 密钥
   - 限制 SSH 访问来源

### 性能相关

1. **电池消耗**
   - Gateway 运行会消耗电量
   - 建议在充电时运行
   - 使用 `nohup` 后台运行

2. **内存管理**
   - 定期重启 Gateway
   - 监控内存使用：`free -h`
   - 关闭不必要的后台应用

3. **存储空间**
   - 定期清理日志：`rm -rf ~/.openclaw/logs/*`
   - 清理 npm 缓存：`npm cache clean --force`

### 兼容性相关

1. **Android 版本**
   - Android 7.0 以下可能有问题
   - 部分功能需要更高版本

2. **设备差异**
   - 不同厂商 ROM 可能有限制
   - 华为/小米可能需要额外权限设置

3. **Termux 版本**
   - 必须使用 F-Droid 版本
   - Google Play 版本已停止维护

---

## 维护与故障排除

### 日常维护

```bash
# 更新系统
pkg update && pkg upgrade

# 更新 OpenClaw
npm update -g openclaw

# 查看日志
tail -f ~/gateway.log

# 检查进程
ps | grep openclaw

# 检查端口
netstat -tlnp | grep 18789
```

### 健康检查脚本

```bash
#!/bin/bash
# health-check.sh

echo "=== OpenClaw 健康检查 ==="

# 检查进程
if pgrep -f "openclaw" > /dev/null; then
    echo "✅ Gateway 进程运行中"
else
    echo "❌ Gateway 进程未运行"
fi

# 检查端口
if netstat -tlnp 2>/dev/null | grep -q ":18789"; then
    echo "✅ 端口 18789 监听中"
else
    echo "❌ 端口 18789 未监听"
fi

# 检查 SSH
if pgrep -f "sshd" > /dev/null; then
    echo "✅ SSH 服务运行中"
else
    echo "❌ SSH 服务未运行"
fi

# 检查电池
BATTERY=$(termux-battery-status 2>/dev/null | jq -r '.percentage')
echo "📱 电池电量: ${BATTERY}%"

# 检查存储
STORAGE=$(df -h ~ | tail -1 | awk '{print $4}')
echo "💾 可用存储: ${STORAGE}"
```

### 重启服务

```bash
# 重启 Gateway
pkill -f openclaw
sleep 2
openclaw gateway --verbose &

# 重启 SSH
pkill sshd
sshd
```

### 日志分析

```bash
# 查看最近错误
grep -i error ~/gateway.log | tail -20

# 查看连接记录
grep -i "connected\|disconnected" ~/gateway.log | tail -20

# 查看模型调用
grep -i "model" ~/gateway.log | tail -20
```

---

## 附录

### A. 常用命令速查

```bash
# === 系统管理 ===
pkg update && pkg upgrade     # 更新系统
pkg install <package>          # 安装包
pkg list-installed             # 已安装包

# === OpenClaw ===
openclaw --version             # 查看版本
openclaw setup                 # 初始设置
openclaw gateway               # 启动 Gateway
openclaw dashboard --no-open   # 获取访问链接
openclaw config get <path>     # 获取配置
openclaw config set <path> <value>  # 设置配置

# === SSH ===
sshd                           # 启动 SSH 服务
pkill sshd                     # 停止 SSH 服务
ssh -p 8022 localhost          # 本地连接

# === ADB ===
adb devices                    # 查看设备
adb forward tcp:18790 tcp:18789  # 端口转发
adb shell                      # 进入 shell
adb push <local> <remote>      # 推送文件
adb pull <remote> <local>      # 拉取文件

# === Termux:API ===
termux-battery-status          # 电池状态
termux-camera-photo -c 1 file.jpg  # 拍照
termux-location                # 位置
termux-notification --title "T" --content "C"  # 通知
termux-tts-speak "text"        # 语音播报
```

### B. 配置文件模板

#### openclaw.json (完整版)

```json
{
  "meta": {
    "lastTouchedVersion": "2026.3.28"
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "XXXXXXX"
      },
      "workspace": "/data/data/com.termux/files/home/.openclaw/workspace"
    }
  },
  "models": {
    "providers": {
      "XXXX": {
        "baseUrl": "https://XXXXXXXXX",
        "apiKey": "XXXXXXX-xxx",
        "api": "openai-completions"
      },
      "openai": {
        "baseUrl": "https://api.openai.com/v1",
        "apiKey": "sk-xxx"
      }
    }
  },
  "commands": {
    "native": "auto",
    "nativeSkills": "auto",
    "restart": true
  },
  "gateway": {
    "port": 18789,
    "bind": "lan",
    "controlUi": {
      "dangerouslyAllowHostHeaderOriginFallback": true
    },
    "auth": {
      "mode": "token",
      "token": "your-secure-token"
    }
  }
}
```

### C. 一键部署脚本

```bash
#!/bin/bash
# termux-openclaw-install.sh
# 在 Termux 中运行此脚本

set -e

echo "=========================================="
echo "   OpenClaw Termux 一键安装脚本"
echo "=========================================="

# 配置镜像源
echo "[1/6] 配置国内镜像..."
sed -i 's@packages.termux.org@mirrors.tuna.tsinghua.edu.cn/termux@g' $PREFIX/etc/apt/sources.list

# 更新系统
echo "[2/6] 更新系统..."
pkg update -y && pkg upgrade -y

# 安装依赖
echo "[3/6] 安装依赖..."
pkg install -y nodejs-lts git wget curl openssh termux-api

# 配置 npm 镜像
echo "[4/6] 配置 npm 镜像..."
npm config set registry https://registry.npmmirror.com

# 安装 OpenClaw
echo "[5/6] 安装 OpenClaw..."
npm install -g openclaw@latest

# 初始化配置
echo "[6/6] 初始化配置..."
openclaw setup

# 创建目录
mkdir -p ~/.openclaw/agents/main/agent

echo ""
echo "=========================================="
echo "   安装完成！"
echo "=========================================="
echo ""
echo "下一步："
echo "1. 编辑配置文件: nano ~/.openclaw/openclaw.json"
echo "2. 添加 API Key"
echo "3. 启动 Gateway: openclaw gateway --verbose"
echo "4. 启动 SSH: sshd"
echo ""
```

### D. 国内镜像源汇总

| 类型 | 名称 | 地址 |
|------|------|------|
| Termux | 清华 TUNA | `mirrors.tuna.tsinghua.edu.cn/termux` |
| Termux | 中科大 | `mirrors.ustc.edu.cn/termux` |
| npm | 淘宝 | `https://registry.npmmirror.com` |
| npm | 华为 | `https://repo.huaweicloud.com/repository/npm/` |
| pip | 清华 | `https://pypi.tuna.tsinghua.edu.cn/simple` |

### E. 故障排除流程图

```
Gateway 启动失败
       │
       ▼
  端口被占用？────是────▶ pkill -f openclaw
       │                      │
       否                     │
       ▼                      │
  配置文件错误？──是──▶ 检查 JSON 格式 ◀────┘
       │                      │
       否                     │
       ▼                      │
  Node 版本？───低───▶ pkg install nodejs-lts ◀────┘
       │                      │
       正确                   │
       ▼                      │
  查看日志 ◀───────────────────┘
       │
       ▼
  根据错误信息处理
```

---

## 结语

本指南基于实际部署经验整理，涵盖了从准备到维护的完整流程。如有问题，请参考常见问题章节或查阅 OpenClaw 官方文档。

**文档版本:** 1.0  
**最后更新:** 2026-03-31  
**适用版本:** OpenClaw 2026.3.28, Termux v0.118.x
