# Apollo Remote（apollo-p2p）公开发布仓库

本仓库用于托管 **Apollo Remote（`apollo-p2p`）** 的正式发布包，面向个人自建的 **P2P 优先远程桌面与低延迟游戏串流套件**：

- **同账号多机互联**：支持 **PC ↔ PC 原生直连** 与 **Android 手机多电脑无缝切换**，支持**两阶段无损接管**与 **「继续当前游戏 / 保留游戏查看桌面」**；
- **P2P 优先、TURN 兜底**：数据面基于 WebRTC DataChannel（局域网 / IPv6 / IPv4 打洞优先，失败自动走 TURN 中继），PC 被控端**无需开放任何公网端口**，手机端**无需安装额外 VPN App**；
- **细粒度目录权限与防窥安全**：电脑端支持**读写 / 仅只读权限**、**用户主目录开放开关**与**自定义文件夹/数据盘白名单**（硬禁系统盘根目录与系统程序目录），内置 UIAccess 多屏隐私黑幕与真实锁屏确认保护；
- **零预置隐私信息**：三端安装包均**不包含任何硬编码个人域名或服务器 IP**，自建部署与首次登录时填写自己的服务端地址即可。

---

## v1.2.2 预发布

[打开 v1.2.2 下载页](https://github.com/SuperQiLo/apollo-p2p-releases/releases/tag/v1.2.2)。本次改进了手机重连、自动码率恢复、设备接管、文件传输校验和服务端升级回退。手机可在首页「连接诊断」查看握手与打洞耗时。

| 平台 | 版本 | 下载文件 |
|---|---|---|
| Linux amd64 / arm64 | 1.2.0 | `apollo-p2p-server-1.2.0-linux.run` |
| Windows x64 | 1.2.0 | `ApolloRemote-Setup-1.2.0.exe` |
| Android 12+ arm64 | 1.2.2 | `artemis-apollo-p2p-latest.apk` |

从同一发布页下载 `SHA256SUMS.txt` 并校验。先备份配置和数据库，按服务端、Windows、Android 的顺序升级。已安装的主控机使用 `sudo ./apollo-p2p-server-1.2.0-linux.run upgrade`，服务会短暂重启。电脑和服务端已经是 `1.2.0` 时只需覆盖安装手机端。不同发布页的 APK 同名，请核对版本标签。

预发布仍需验证长时蜂窝直连、切网和真实 TURN 弱网等场景。以下下载清单和部署示例对应稳定版。

## 下载清单（稳定版 v1.0.0）

请前往 [**GitHub Releases（Latest）**](https://github.com/SuperQiLo/apollo-p2p-releases/releases/latest) 下载对应平台安装包（每次发布提供 **3 个正式安装包 + 校验与构建溯源清单**）：

| 文件 | 适用平台 | 说明 |
|---|---|---|
| `ApolloRemote-Setup-1.0.0.exe` | Windows 10 / 11 (`x64`) | 单文件 UAC 图形化安装/卸载程序（内置一体化桌面端 `ApolloRemote.exe`、串流引擎、原生 D3D11VA 硬件解码播放器 `apollo-player.exe` 与 UIAccess 隐私幕布守护） |
| `artemis-apollo-p2p-latest.apk` | Android 12+ (`arm64-v8a`) | 签名正式版（内置 WebRTC P2P 隧道、多机隔离切换、独立文件互传、游戏模式与启动器辅助、锁屏解锁、扫码授权 PC 登录） |
| `apollo-p2p-server-1.0.0-linux.run` | Linux (`amd64` + `arm64`) | 双架构通用自解压安装包，内置主控服务端、独立 TURN 节点安装优化与 `apollo-server` 运维 CLI |
| `SHA256SUMS.txt` | 通用 | 三端正式安装包 SHA-256 校验清单 |
| `RELEASE_MANIFEST.json` | 通用 | 构建模式、三仓干净提交 SHA 与产物字节/哈希溯源清单 |

---

## 🚀 快速部署与使用指南

### 1. Linux 服务端与 TURN 中继（`apollo-p2p-server-1.0.0-linux.run`）

同一份 `.run` 自动识别 `x86_64 (amd64)` 与 `aarch64 (arm64)`，支持 **单机含 TURN 一键部署**、**新增独立低延迟 TURN 节点** 与 **原地无损升级**。

#### 方案 A：单台云主机一键安装（主控面板 + 信令 + 本机 TURN 兜底）

```bash
chmod +x apollo-p2p-server-1.0.0-linux.run
sudo ./apollo-p2p-server-1.0.0-linux.run install --domain game.example.com --with-turn
```

- 自动安装服务端二进制、配置 `systemd` 开机自启、注册全局命令 `apollo-server`，并自动进行网络内核参数与 UDP 缓冲优化；
- 自动生成随机 TURN 共享密钥与初始管理员密码；附带 `--with-turn` 时同时安装并优化本机 `coturn`（自动识别公网/内网 IP 并开启 `allowed-peer-ip` 解决同中继自回环），作为默认兜底中继；
- 如需同步生成独立 HTTPS `nginx` 反代配置（不修改已有 `default_server`），可追加：
  ```bash
  sudo ./apollo-p2p-server-1.0.0-linux.run install --domain game.example.com --with-turn \
    --apply-nginx --nginx-port 443 \
    --ssl-cert /path/to/fullchain.pem --ssl-key /path/to/privkey.pem
  ```

#### 方案 B：新增独立国内低延迟 TURN 中继（可选，主控在海外时推荐）

如果主控机在海外，可准备一台国内轻量云主机专门跑无状态 `coturn` 中继（无需安装面板或数据库）：

```bash
# ① 在主控服务器查看 TURN 共享密钥
sudo apollo-server turn secret --show

# ② 将同一份 .run 传到国内云主机执行（安全组需放行 3479 TCP/UDP 和 50000-52000 UDP）
chmod +x apollo-p2p-server-1.0.0-linux.run
sudo ./apollo-p2p-server-1.0.0-linux.run install-turn --secret <上面的密钥> --realm game.example.com

# ③ 回到主控服务器，将国内中继设为第一优先并执行一键体检
sudo apollo-server turn add --primary turn:<国内公网IP>:3479
sudo apollo-server doctor
```

#### 常用运维命令（安装后全局可用）

| 命令 | 说明 |
|---|---|
| `sudo apollo-server doctor` | 一键全面体检（服务状态、配置、端口、TURN 凭证分配与同中继自回环检测） |
| `sudo apollo-server status` | 查看服务端运行状态、在线设备与当前配置摘要 |
| `sudo apollo-server turn list` | 查看已配置中继节点及优先级 |
| `sudo apollo-server turn add [--primary] <url>` | 添加 TURN 节点（`--primary` 设为第一优先） |
| `sudo apollo-server turn remove <url>` | 移除指定 TURN 节点 |
| `sudo apollo-server turn test` | 实测全部中继节点的 UDP/TCP 连通性与延迟 |
| `sudo apollo-server devices list` | 查看已绑定设备与在线状态 |
| `sudo apollo-server user reset-password` | 重置面板管理员登录密码 |
| `sudo ./apollo-p2p-server-1.0.0-linux.run upgrade` | 保留原有配置与数据原地无损升级服务端 |
| `sudo apollo-server uninstall` | 卸载服务端（可选保留或清除配置数据） |

---

### 2. Windows PC 端（`ApolloRemote-Setup-1.0.0.exe`）

1. 下载并双击运行 `ApolloRemote-Setup-1.0.0.exe`（需 UAC 管理员权限），一键完成安装或覆盖升级（原有个人配置与游戏库会自动保留）。
2. 打开 **Apollo Remote**，填写你的服务端域名（例如 `https://game.example.com`），使用管理员账号密码或 Android 手机端**扫码授权**登录。
3. 登录后本机自动上线为同账号被控电脑；在「远程设备」列表点击其他在线电脑即可发起 **PC 控 PC** 硬件解码远程桌面、**继续游戏 / 保留游戏看桌面**、**双栏 P2P 文件传输**、**直接拖拽文件到远程窗口上传**以及**双向剪贴板图文同步**。
4. **远程文件目录访问权限**：在桌面端「本机电脑」（或左侧「本机管理 → 隐私与文件权限」/「设置」）可直接开关远程文件访问、切换 **读写 / 仅只读模式**、开关**默认开放当前用户主目录**，并可添加任意文件夹或 `D:\` / `E:\` 等非系统数据盘至安全白名单（系统盘 `C:\` 及系统程序目录硬性禁止访问）；在「安全与诊断」支持分类筛选与分页查看连接、锁屏与文件审计日志。
5. 本地防偷窥应急：隐私黑幕覆盖本机屏幕时，可随时按 `Ctrl+Alt+Shift+P` 紧急退出黑幕并立即锁屏。

---

### 3. Android 手机端（`artemis-apollo-p2p-latest.apk`）

1. 下载并安装 `artemis-apollo-p2p-latest.apk`。
2. 打开后在登录页填写自有服务端域名与账号密码，登录即可自动同步同账号下的全部电脑，无需手填 IP 或配置 VPN。
3. 点选在线电脑进入**桌面模式**、**游戏库**或独立**文件传输**（文件浏览与下载不会打断其他设备正在进行的串流）：
   - 启动前可自由设置虚拟屏/副屏、画质帧率、隐私黑幕与断开自动锁屏；
   - 电脑处于锁屏状态进入游戏模式时，支持在弹窗中直接输入 Windows 密码 / PIN 解锁并进入游戏；遇到二段式启动器游戏可一键使用启动器辅助点击进入主画面；
   - 支持使用手机端扫码快速授权新电脑登录。

---

## 🔒 校验下载文件完整性

### Windows（PowerShell）

```powershell
Get-FileHash .\ApolloRemote-Setup-1.0.0.exe, .\artemis-apollo-p2p-latest.apk, .\apollo-p2p-server-1.0.0-linux.run -Algorithm SHA256
```

将输出的哈希与同版本的 `SHA256SUMS.txt` 比对即可。

### Linux / macOS

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

## 🛡️ 安全设计概要

- **零公网端口暴露**：被控 PC 仅主动出站建立 WSS 信令与 WebRTC 连接，串流引擎仅监听 `127.0.0.1` 回环地址；
- **强鉴权与最小暴露**：面板强制登录、设备凭据仅存 SHA-256 哈希、PC 本地控制台仅限回环并强制 `X-Apollo-Console-Token` 校验；
- **隐私模式断连与退出锁屏保护**：开启隐私幕布后持续进行 `500ms` 心跳监控，异常断连 `1.5s` 内或主动锁屏退出均经真实物理锁屏确认后再撤幕布，防止远程断开瞬间本机桌面暴露。
