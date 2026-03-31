# 国内镜像源配置手册

## 一、Termux 镜像源

### 推荐镜像

| 镜像源 | 地址 | 状态 |
|--------|------|------|
| 清华大学 TUNA | `https://mirrors.tuna.tsinghua.edu.cn/termux` | ⭐ 推荐 |
| 中科大 USTC | `https://mirrors.ustc.edu.cn/termux` | 稳定 |
| 北外 BFSU | `https://mirrors.bfsu.edu.cn/termux` | 备用 |
| 南京大学 | `https://mirrors.nju.edu.cn/termux` | 备用 |

### 切换方法

**方法一：交互式选择**
```bash
termux-change-repo
# 选择 China -> mirrors.tuna.tsinghua.edu.cn
```

**方法二：一键切换到清华镜像**
```bash
sed -i 's@packages.termux.org@mirrors.tuna.tsinghua.edu.cn/termux@g' $PREFIX/etc/apt/sources.list && pkg update
```

**方法三：一键切换到中科大镜像**
```bash
sed -i 's@packages.termux.org@mirrors.ustc.edu.cn/termux@g' $PREFIX/etc/apt/sources.list && pkg update
```

**方法四：手动编辑**
```bash
nano $PREFIX/etc/apt/sources.list

# 清华镜像内容：
# deb https://mirrors.tuna.tsinghua.edu.cn/termux/termux-main stable main

# 中科大镜像内容：
# deb https://mirrors.ustc.edu.cn/termux/termux-main stable main
```

---

## 二、npm 镜像源

### 推荐镜像

| 镜像源 | 地址 | 状态 |
|--------|------|------|
| 淘宝 NPM | `https://registry.npmmirror.com` | ⭐ 推荐 |
| 华为云 | `https://repo.huaweicloud.com/repository/npm/` | 稳定 |
| 腾讯云 | `https://mirrors.cloud.tencent.com/npm/` | 备用 |

### 切换方法

**切换到淘宝镜像**
```bash
npm config set registry https://registry.npmmirror.com
```

**切换到华为镜像**
```bash
npm config set registry https://repo.huaweicloud.com/repository/npm/
```

**切换到腾讯镜像**
```bash
npm config set registry https://mirrors.cloud.tencent.com/npm/
```

**恢复官方镜像**
```bash
npm config set registry https://registry.npmjs.org
```

**查看当前镜像**
```bash
npm config get registry
```

**单次安装指定镜像**
```bash
npm install -g openclaw@latest --registry=https://registry.npmmirror.com
```

---

## 三、pip (Python) 镜像源

### 推荐镜像

| 镜像源 | 地址 | 状态 |
|--------|------|------|
| 清华大学 TUNA | `https://pypi.tuna.tsinghua.edu.cn/simple` | ⭐ 推荐 |
| 阿里云 | `https://mirrors.aliyun.com/pypi/simple/` | 稳定 |
| 中科大 USTC | `https://pypi.mirrors.ustc.edu.cn/simple/` | 备用 |

### 切换方法

**临时使用**
```bash
pip install <package> -i https://pypi.tuna.tsinghua.edu.cn/simple
```

**永久配置**
```bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

**或手动创建配置文件**
```bash
mkdir -p ~/.pip
cat > ~/.pip/pip.conf << 'EOF'
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
trusted-host = pypi.tuna.tsinghua.edu.cn
EOF
```

---

## 四、Docker 镜像源

### 推荐镜像

| 镜像源 | 地址 | 状态 |
|--------|------|------|
| 阿里云 | `https://<你的ID>.mirror.aliyuncs.com` | 需注册获取 |
| 网易 | `https://hub-mirror.c.163.com` | 免费使用 |
| 中科大 | `https://docker.mirrors.ustc.edu.cn` | 免费使用 |

### 配置方法

**Linux/Mac 编辑 `/etc/docker/daemon.json`**
```json
{
  "registry-mirrors": [
    "https://docker.mirrors.ustc.edu.cn",
    "https://hub-mirror.c.163.com"
  ]
}
```

**重启 Docker**
```bash
sudo systemctl restart docker
```

---

## 五、Homebrew 镜像源 (macOS)

### 推荐镜像

| 镜像源 | 地址 | 状态 |
|--------|------|------|
| 清华大学 TUNA | `https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/` | ⭐ 推荐 |
| 中科大 USTC | `https://mirrors.ustc.edu.cn/git/homebrew/` | 备用 |

### 切换方法

```bash
# 切换到清华镜像
export HOMEBREW_API_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-bottles/api"
export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-bottles"
export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git"
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git"
export HOMEBREW_PIP_INDEX_URL="https://pypi.tuna.tsinghua.edu.cn/simple"

# 添加到 shell 配置
echo 'export HOMEBREW_API_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-bottles/api"' >> ~/.zshrc
echo 'export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-bottles"' >> ~/.zshrc
echo 'export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git"' >> ~/.zshrc
echo 'export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git"' >> ~/.zshrc
```

---

## 六、Git 克隆加速

### 方法一：使用镜像站点

| 原地址 | 镜像地址 |
|--------|----------|
| `github.com` | `gitclone.com` |
| `github.com` | `hub.fastgit.xyz` |
| `github.com` | `kgithub.com` |

**使用示例**
```bash
# 原命令
git clone https://github.com/openclaw/openclaw.git

# 加速命令
git clone https://gitclone.com/github.com/openclaw/openclaw.git
git clone https://hub.fastgit.xyz/openclaw/openclaw.git
```

### 方法二：配置 Git 代理

```bash
# HTTP 代理
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# 取消代理
git config --global --unset http.proxy
git config --global --unset https.proxy
```

---

## 七、常用一键配置脚本

### Termux + npm 完整配置（清华镜像）

```bash
# 一键配置 Termux + npm 国内镜像
sed -i 's@packages.termux.org@mirrors.tuna.tsinghua.edu.cn/termux@g' $PREFIX/etc/apt/sources.list && \
pkg update -y && \
npm config set registry https://registry.npmmirror.com && \
echo "镜像配置完成" && \
pkg update && pkg upgrade -y
```

### macOS Homebrew + pip 完整配置

```bash
# Homebrew 清华镜像
export HOMEBREW_API_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-bottles/api"
export HOMEBREW_BOTTLE_DOMAIN="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-bottles"
export HOMEBREW_BREW_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/brew.git"
export HOMEBREW_CORE_GIT_REMOTE="https://mirrors.tuna.tsinghua.edu.cn/git/homebrew/homebrew-core.git"

# pip 清华镜像
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple

# npm 淘宝镜像
npm config set registry https://registry.npmmirror.com
```

---

## 八、镜像状态检测

```bash
# 检测 Termux 镜像
cat $PREFIX/etc/apt/sources.list

# 检测 npm 镜像
npm config get registry

# 检测 pip 镜像
pip config get global.index-url

# 检测 Git 代理
git config --global --get http.proxy
```

---

## 更新记录

- 2026-03-31: 初始创建，包含 Termux、npm、pip、Docker、Homebrew、Git 镜像配置
