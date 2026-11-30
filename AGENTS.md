# 项目说明
GitHub Pages 站点（Jekyll + just-the-docs，纯 Markdown），
自定义域名：https://mindkit.140103.xyz

## 必须遵守
1. 本地路径固定为 ~/projects/app-guides，不要在 ~ 根目录初始化或使用 git 仓库
2. 根目录 CNAME 文件内容为 mindkit.140103.xyz，禁止删除、修改或覆盖
3. 开始任何修改前先执行 git pull --rebase origin main，冲突时保留远程的 CNAME
4. _config.yml 中 url 为 "https://mindkit.140103.xyz"，不要设置 baseurl
5. 内部链接用 `{% raw %}{% link xxx.md %}{% endraw %}`，不要写死 github.io 地址
6. 不使用 git add .，只提交站点相关文件
7. 新增应用页：复制现有应用页模板，front matter 用 layout: default，
   设置 nav_order，并在 index.md 表格加一行
8. 图片放 assets/images/，用 relative_url 引用
9. 页面语言为简体中文

## 推送前检查
- CNAME 文件存在且内容正确
- 没有出现 zhuifeng-hero.github.io/app-guides 的写死链接
