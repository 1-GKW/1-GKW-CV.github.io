# Gao Kewei 学术主页

[打开网站](https://1-gkw.github.io/1-GKW-CV.github.io/)

网站使用 HTML 和 CSS。英文首页是仓库根目录的 `index.html`，中文首页是 `zh/index.html`。相册位于 `gallery.html` 和 `zh/gallery.html`，样式统一放在 `styles.css`。

## 更新个人资料

1. 在 GitHub 中打开对应的 HTML 文件，点击铅笔图标编辑。中英文内容分别维护。
2. 修改页面顶部的姓名和简介，再在相应的 `section` 中填写研究方向、教育经历、论文、会议、专利、项目、获奖和联系方式。修改姓名时同步更新 `<title>` 和页面描述。
3. 如需头像，将照片上传为 `assets/avatar.jpg`。在英文页把 `<div class="avatar" aria-hidden="true">GK</div>` 替换为 `<div class="avatar"><img src="assets/avatar.jpg" alt="Portrait of Gao Kewei"></div>`。中文页用 `../assets/avatar.jpg`，并填写中文替代文字。
4. 提交到 `main`。GitHub Pages 的发布来源为 `Deploy from a branch`，分支为 `main`，目录为 `/ (root)`。

页面结构参考 [yangcv](https://github.com/Y-a-n-g-Y-a-n-g/yangcv)。
