# 变更摘要

## v5.12.6 · 2026-12-08
- **审计优化**
  - 隧道建立成功后立即写入 `/root/smart-node-link.txt`
  - Quick 安装完成后**自动挂 crontab 保活**（不再只靠口头提醒菜单 23）
  - 装完下一步提示增加链接文件路径
  - `node.info` 继续 `chmod 600`（含 Token）
- 说明不变：trycloudflare 域名无法跨重启固定（Cloudflare 限制）

## v5.12.5 · 2026-12-08
- 域名变化时自动写 `/root/smart-node-link.txt` 与 `last_argo_change.txt`
- 保活重建隧道后同步更新链接；菜单 2/24 醒目提示

## v5.12.4
- 脚本头部精简；交接包文档重梳

## v5.12.x
- 在线脚本 + 面板内存档推荐 + 抗封锁搭配评估
- SN_AUTO / SN_REUSE / SN_PANEL_MEM；智能裁剪重协议

## 更早
- Argo Quick/固定隧道、REALITY、协议自选、低内存路径
