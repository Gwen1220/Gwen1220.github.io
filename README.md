# Gwen (Jiaqing) Guan 的个人主页

这份源码使用 HTML 和 CSS。网页、照片和 PDF 简历都在同一个文件夹里，解压后双击 index.html 就能浏览。

## 改一句自我介绍

1. 解压整个文件包，用 VS Code 打开解压后的文件夹。
2. 打开 index.html，搜索 I graduated。找到这句英文后直接改文字，保留两端的 <p> 和 </p>。
3. 在 Mac 上按 Command + S 保存。在浏览器里打开同一文件夹中的 index.html，按 Command + R 刷新，就能看到修改。

## 每个文件管什么

| 文件 | 可以改什么 |
| --- | --- |
| index.html | 首页姓名、CMU 和 OSU 的自我介绍、邮箱与 CV 链接 |
| research.html | 两篇论文的作者、摘要、DOI 链接和罗马会议照片 |
| about.html | K-pop、UKAN 舞团和 Peach、Mario 的介绍与照片 |
| style.css | 三个页面的字体、颜色、间距和手机排版 |
| gwen-guan-cv.pdf | 点击首页 CV 打开的简历 |
| gwen-snow.jpg | 首页个人照片 |

改顶栏的标签名时，在三个 HTML 文件里都改一次 <nav> 中对应的文字。论文列表的作者名采用发表时的署名。

## 换照片或简历

- 换简历时，用新版 PDF 覆盖 gwen-guan-cv.pdf。
- 换照片时，可以用相同格式的新照片覆盖同名文件。如果使用新的文件名，同时改 HTML 中的 <img src="…"> 和外层 <a href="…">。把 alt 中的图片说明改成新照片的内容。

## 发布到自己的 GitHub Pages（可选）

1. 在 GitHub 创建名为「你的用户名.github.io」的仓库，或打开你已有的个人主页仓库。
2. 将解压出来的 HTML、CSS、图片和 PDF 放在仓库根目录，让 index.html 与 style.css 并排，再提交。
3. 在仓库的 Settings → Pages 中选 Deploy from a branch，再选保存网页的分支（通常为 main）和 /(root)，保存后等待部署。
4. 之后可以直接在 GitHub 网页中打开 HTML 文件，用铅笔按钮编辑，再点 Commit changes。部署完成后，刷新你的 github.io 网址即可。

电脑上的文件、GitHub Pages 和当前的 ChatGPT Sites 是独立副本。在哪个地方改动，就需要向对应的线上站点发布新版。

GitHub 官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
