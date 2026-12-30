# Codex 的 RDK 硬件插件

在 Codex CLI 注册市场、四个技能、PreToolUse 和本地及远端两项 MCP。支持串口与 USB 网络发现、SSH 调试、指标采样、SFTP、回环转发、BPU 首次检测及受保护的介质校验。

[下载 v1.0.1](https://github.com/xuguosheng110/rdk-plugin-codex/releases/tag/v1.0.1) · [rdk-hardware-mcp v1.0.1 基线](https://github.com/xuguosheng110/rdk-hardware-mcp/releases/tag/v1.0.1) · [官方只读知识服务](https://rdk.d-robotics.cc/mcp)

本地 11 项工具，独立知识端 7 项。核心单文件 SHA256 为 `ee2a9e8ed0d52440ba8775c38b06d2694563cff736f9eb919e3bed26dd291dd0`。

[使用手册](docs/USER_GUIDE.md) · [应用开发与版本管理](docs/DEV_MANAGEMENT.md) · [变更记录](CHANGELOG.md) · [参与贡献](CONTRIBUTING.md) · [安全规则](SECURITY.md)

## 五分钟安装

准备 Node.js >=22、对应宿主、Git、curl、shasum 及解包工具。macOS/Linux 串口需 Python 3。先备份目标配置和启用状态。已配置同名服务或市场时先核对来源，避免重复安装。在新终端选下面一条路径，成功后留在当前目录继续启用。

### A · Release 下载与校验

逐项核对 Release 说明中的 SHA256 和下列命令的 OK 结果，失败立即停下。

```sh
set -e
mkdir rdk-plugin-codex-v1.0.1
cd rdk-plugin-codex-v1.0.1
url=https://github.com/xuguosheng110/rdk-plugin-codex/releases/download/v1.0.1
for file in rdk-plugin-codex-v1.0.1.zip SHA256SUMS.txt; do
  curl -fLsS "$url/$file" -o "$file"
done
shasum -a 256 -c SHA256SUMS.txt
unzip -q rdk-plugin-codex-v1.0.1.zip
```

### B · 从 Git 标签安装

```sh
git clone --branch v1.0.1 --depth 1 https://github.com/xuguosheng110/rdk-plugin-codex.git
cd rdk-plugin-codex
npm test
```

### 启用并验证

```sh
codex plugin marketplace add .
codex plugin list --marketplace rdk-plugins --available
codex plugin add rdk-hardware-agent@rdk-plugins
codex plugin list --marketplace rdk-plugins
codex mcp list
```

检查 `rdk-hardware-agent@rdk-plugins` 安装和启用状态，在受信任的新会话复核工具清单。`mcp list` 或市场可见本身不足以证明工具加载。

Linux Codex CLI 0.161.0 在隔离市场实装，app-server 原生发现 CH340 并调用 get_status。macOS Codex CLI 0.180.0 · 已安装并在 app-server 只读线程枚举 11+7，调用发现及 get_status。同名知识配置另按清单独立核实，未做模型推理。以上是已验证版本，不代表宿主最低要求。

在根目录运行以下只读检查。第一行应输出 `11`，第二行联网成功时应列出 7 个工具和版本 `0.4.1`。进入新会话另查服务加载和四份技能 rdk-connect、rdk-dev、rdk-first-run、rdk-flash，详见手册。文件自检不能证明宿主已启用。

```sh
node --input-type=module -e "import {tools} from './server/rdk-hardware-mcp.mjs'; console.log(tools.length)"
node server/rdk-hardware-mcp.mjs --knowledge-check
```

## 安全与隐私

只处理已授权板卡。凭据仅通过环境引用，知识查询只用公开资料。未获拍摄许可请指定 `mode:offline`。刷写须人工二次确认，保留所有 Hook 和系统盘保护。X5 的 115200 已实测英文登录和密码提示，多串口及串口认证未测。USB IPv6 直连仅验证 TCP 22 可达，未认证。六块板经独立 SSH 路径做过 BPU 短测，USB 摄像头预览仅覆盖 X5、S100、S100P。Linux x86_64 普通用户实测无参发现、串口登录提示、空刷写列表、SSH 到 X5 离线推理和知识服务。未做 Linux USB 直连实板、GUI 对话、真实写盘、配网、Windows 或 Linux ARM64 开发机验收。

分发时保留[第三方声明](THIRD_PARTY_NOTICES.md)。
