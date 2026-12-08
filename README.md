# smart-node

面向 **NAT / 低内存小鸡**（64MB–256MB）的轻量节点脚本，可选静态网页面板生成安装命令。

- 默认只跑 **VLESS + Cloudflare 隧道**（控内存）
- 其它协议（VMess / Trojan / Hy2 / TUIC / AnyTLS 等）**勾选才安装**
- 支持 Alpine / Debian 等常见环境

脚本版本以文件内 `SCRIPT_VERSION` 为准（当前 **v5.12.8**）。

## 快速使用

### 交互菜单

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/chhjb/smart-node/main/smart-node.sh)
```

```bash
chmod +x smart-node.sh && ./smart-node.sh
```

### 非交互

```bash
SN_PROTOCOLS=vless SN_AUTO=1 bash <(curl -fsSL https://raw.githubusercontent.com/chhjb/smart-node/main/smart-node.sh)
```

```bash
bash /root/smart-node.sh 推荐   # 一行链接
bash /root/smart-node.sh 状态
bash /root/smart-node.sh 刷新   # 刷新 Quick 域名并写链接文件
bash /root/smart-node.sh 更新   # 更新脚本
bash /root/smart-node.sh 体检
bash /root/smart-node.sh 清理 --强制
cat /root/smart-node-link.txt   # 最新推荐链接（隧道就绪后）
```

## 网页面板（在线）

**直接打开：** https://chhjb.github.io/smart-node/

- 纯静态、无后端，手机浏览器可用
- 源文件：`index.html`（与 `smart-node-panel.html` 同内容）
- 可生成：安装 / 推荐 / 刷新域名 / 状态 / 体检 / 清理 等命令

本地打开：下载 `index.html` 用浏览器打开即可。  
上传说明见 [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md)。

## 主要环境变量

| 变量 | 说明 |
|------|------|
| `SN_PROTOCOLS` | 如 `vless,vmess,hy2` |
| `SN_TOKEN` / `SN_HOST` | 固定 Argo 隧道 |
| `SN_ADDR` | 无公网 IP 时的连接域名 |
| `SN_AUTO=1` | 免菜单安装 |
| `SN_REUSE=1` | 重装沿用 UUID/路径 |
| `SN_PANEL_MEM` | 面板内存档 |
| `SN_FORCE=1` | 强制保留重协议 |

## 仓库结构

```
smart-node.sh
index.html
smart-node-panel.html
README.md
LICENSE
CHANGELOG.md
DEPLOY.md
GITHUB_UPLOAD.md
HANDOFF.md
STATUS.md
```

## 注意

- CF 固定隧道：Public Hostname **路径留空**
- 临时 Quick 隧道重启后域名会变；脚本会保活并写入 `/root/smart-node-link.txt`
- 要域名长期不变请用固定隧道（Token + 域名）

## License

MIT
