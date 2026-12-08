# 智能节点 smart-node · 状态

版本：**v5.12.5** · 可维护  
日期：2026-12-08  

原则：默认仅 VLESS 隧道；其它协议勾选才装；Alpine/低内存友好。  
权威脚本：`smart-node.sh`

### v5.12.5 要点
临时隧道（Quick）重启后域名仍会变（Cloudflare 限制，无法沿用旧 trycloudflare 域名）。  
本版把「变了」变成可感知、可取用：
- `/root/smart-node-link.txt` — 最新推荐链接
- 菜单 2 / 24 显示变更横幅
- 保活脚本同步写回

要域名长期不变 → 请用固定隧道（菜单 25 / Token）。
