# 小小涂色屋 · 萌系动物涂色游戏

一个无需后端的静态网页涂色游戏，可直接部署到 GitHub Pages。

## 功能
- 8 幅原创 SVG 萌系动物线稿：兔子、猫咪、小熊、狐狸、企鹅、小鲸鱼、海豹、刺猬
- 自由涂色与数字填色两种模式
- 12 色自由调色盘、数字颜色提示
- 撤销、重做、清空、缩放
- 自动保存涂色进度到浏览器 LocalStorage
- 完成作品集、PNG 图片导出
- 手机、平板、桌面浏览器自适应
- 无需服务器、账号、数据库或第三方运行时依赖

## 本地预览
直接双击 `index.html`，或在项目目录运行：

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 部署到 GitHub Pages
1. 在 GitHub 创建一个新仓库，例如 `little-coloring-house`。
2. 将本目录中的 `index.html`、`style.css`、`app.js`、`README.md` 上传到仓库根目录。
3. 打开仓库 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. Branch 选择 `main`，目录选择 `/ (root)`，点击 Save。
6. 等待 GitHub Pages 发布完成，访问页面显示的 `https://你的用户名.github.io/little-coloring-house/`。

如果使用已有的 GitHub Pages 仓库，也可以直接把这四个文件上传到对应仓库的发布目录。

## 数据说明
作品和进度保存在当前浏览器的 LocalStorage 中。清除浏览器网站数据、更换设备或浏览器后，进度不会自动同步。游戏本身不收集或上传用户数据。
