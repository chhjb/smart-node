# 上传与在线面板

## 本仓库已就绪

- 仓库：https://github.com/chhjb/smart-node
- **在线面板：** https://chhjb.github.io/smart-node/
- 脚本 raw：https://raw.githubusercontent.com/chhjb/smart-node/main/smart-node.sh

GitHub Pages 已从 `main` 分支根目录部署，打开上面的面板地址即可。

## 若需在自己的新仓库重做

1. 新建空仓库（可不初始化 README）
2. 推送本仓库文件后：

```bash
git remote add origin https://github.com/<用户名>/smart-node.git
git push -u origin main
```

3. Settings → Pages → Deploy from branch → `main` / `/ (root)`  
4. 等待约 1～2 分钟，访问：`https://<用户名>.github.io/smart-node/`

## 安装命令示例

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/chhjb/smart-node/main/smart-node.sh)
```
