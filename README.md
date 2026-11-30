[README.md](https://github.com/user-attachments/files/35604201/README.md)
# 报告二维码查询系统（GitHub Pages 静态版）

## 文件
- `index.html`：报告编辑与二维码生成管理页。
- `reports/`：每份报告生成的独立 HTML 页面放在这里。

## 首次部署
1. 将本目录中的 `index.html` 和 `reports` 文件夹上传到 GitHub 仓库根目录。
2. 在 GitHub 仓库打开 **Settings → Pages**。
3. 在 **Build and deployment** 中选择 **Deploy from a branch**。
4. Branch 选择 `main`，Folder 选择 `/(root)`，保存。
5. 等待 GitHub Pages 发布，在给出的 `https://用户名.github.io/仓库名/` 地址打开管理页。

## 新增或修改报告
1. 打开已发布的管理页，填写报告信息和唯一短编号（例如 `137`）。
2. 点击“生成二维码并下载报告页面”。浏览器会下载 `137.html`。
3. 将文件上传到仓库的 `reports` 文件夹，提交更改。
4. 等待 Pages 更新。二维码目标地址为 `https://用户名.github.io/仓库名/reports/137.html`。
5. 修改同一份报告时继续使用相同短编号并覆盖仓库中的同名文件，原二维码地址不变。

## 重要限制
- 本方案不使用数据库或后台服务。报告信息保存在独立 HTML 文件中；每次新增/修改后，需要将下载的文件上传到 GitHub。
- GitHub Pages 是公开托管。任何人获得报告链接都可以查看页面，不适合存放个人敏感信息或未获授权公开的客户资料。
- 首次发布后，管理页才会知道正式网站地址；如果在本地打开管理页，需要手动填写 GitHub Pages 首页地址。
- 页面仅用于信息展示，不提供报告真伪鉴定或法律效力核验。
