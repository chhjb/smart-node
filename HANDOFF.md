# 智能节点 · 交接包 v5.12.5

## 包内文件

| 文件 | 说明 |
|------|------|
| `smart-node.sh` | 主脚本（装到小鸡 `/root/smart-node.sh`） |
| `smart-node-panel.html` | 命令生成面板（浏览器打开） |
| `smart-node-cf-pages.zip` | 可直接上传 Cloudflare Pages |
| `smart-node-github-flat-v5.12.5.zip` | GitHub 扁平上传包（无内层目录） |
| `README.md` | 总览 |
| `CHANGELOG.md` | 版本摘要 |
| `DEPLOY.md` | 面板静态托管 |
| `PANEL_README.txt` | 面板用法 |
| 本文件 | 交接说明 |

## 原则

1. 默认仅 **VLESS 隧道**（64/128MB）
2. 其它协议 **勾选才装**
3. 面板纯静态，只生成 `SN_*` 命令
4. Alpine / BusyBox 友好

## 常用

```bash
bash /root/smart-node.sh
bash /root/smart-node.sh 推荐|状态|体检|清理 --强制

SN_PROTOCOLS=vless SN_AUTO=1 bash <(curl -fsSL 你的脚本raw地址)
```

## 环境变量（节选）

`SN_PROTOCOLS` `SN_TOKEN` `SN_HOST` `SN_ADDR` `SN_AUTO` `SN_REUSE`  
`SN_PANEL_MEM` `SN_FORCE` `SN_SMART` `SN_UUID` `SN_PATH` `SN_CDN_IP`

## 踩坑

- CF 公共主机名 **路径留空**
- 固定域名异常、临时隧道正常 → 域名/SNI 干扰
- 在线安装请自建 raw，避免旧镜像
- 重装沿用 UUID：`SN_REUSE=1`

## 版本

`SCRIPT_VERSION="5.12.5"` · 面板徽章 v5.12.5
