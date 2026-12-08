# 变更摘要

## v5.12.5 · 2026-12-08
- **临时隧道体验升级**（无法锁定 trycloudflare 域名，这是 CF 限制）
  - 域名变化时自动写 `/root/smart-node-link.txt`（最新推荐链接一行）
  - 记录 `/usr/local/etc/xray/last_argo_change.txt`（旧→新 + 时间）
  - 菜单 2 / 24 醒目提示「域名曾变更，请用新链接」
  - crontab 保活在进程重建后同步更新链接文件
- 菜单 24 刷新成功后提示 `cat /root/smart-node-link.txt`

## v5.12.4
- 脚本头部精简（去掉近百行历史注释，可读性提升）
- 交接包文档重梳

## v5.12.x
- 在线脚本 + 面板内存档推荐 + 抗封锁搭配评估
- SN_AUTO 非交互重装 / SN_REUSE / SN_PANEL_MEM
- 智能裁剪重协议、装后摘要

## v5.11.x
- AnyTLS 按需 sing-box；SOCKS/SS-TCP；审计修 purge/缺失函数

## v5.10–5.7
- 协议自选 SN_PROTOCOLS；Hy2/TUIC；面板自由组合

## 更早
- Argo Quick/固定隧道、REALITY、低内存路径、工具箱

完整历史曾写在脚本注释中；自 5.12.4 起以本文件与 HANDOFF 为准。
