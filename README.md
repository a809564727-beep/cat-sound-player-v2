# 猫咪随机叫声播放器

这是一个手机友好的本地网页播放器，不需要后台、数据库、Vue、React 或 Node。

## 目录结构

```text
cat-sound-player/
  index.html              主页面，一个 HTML 即可打开使用
  manifest.webmanifest    PWA 安装信息
  sw.js                   离线缓存
  icon.svg                应用图标
  刷新声音列表.ps1        自动生成声音清单
  audio/
    audio-list.js         声音文件清单
    README.md
```

## 如何使用

1. 把猫咪叫声文件放进 `audio` 文件夹。
2. 支持 `.mp3`、`.wav`、`.ogg`。
3. 双击打开 `index.html`。
4. 如果页面提示没有找到声音，点击“选择 audio 文件夹”，选择本项目里的 `audio` 文件夹。

## 如何添加新的猫咪声音

把新的声音文件复制到：

```text
cat-sound-player/audio/
```

文件名可以是英文或中文，例如：

```text
Kitten_23.mp3
小猫撒娇.wav
```

然后运行：

```powershell
.\刷新声音列表.ps1
```

脚本会自动扫描 `audio` 目录，并更新 `audio/audio-list.js`。以后不需要修改网页代码。

## 关于“自动读取 audio 目录”

浏览器为了保护用户隐私，直接打开本地 HTML 时，网页不能在未授权的情况下自动扫描电脑或手机文件夹。

所以本项目做了三层兼容：

1. 优先读取 `audio/audio-list.js`，适合本地直接打开。
2. 如果用支持目录浏览的静态服务器打开，会尝试读取 `/audio` 目录。
3. 如果前两种不可用，页面会显示“选择 audio 文件夹”，由你手动授权一次。

## PWA 离线说明

直接双击 `index.html` 可以播放本地声音，但浏览器通常不会在 `file://` 模式启用 PWA 安装和 Service Worker。

如果需要安装到手机桌面，建议把整个 `cat-sound-player` 文件夹放到任意静态网站空间，或在局域网里用静态文件服务打开。首次打开后，网页外壳会被缓存，声音仍来自本地 `audio` 文件。

## 部署到 GitHub Pages

压缩包里的文件已经按 GitHub Pages 根目录准备好。

部署方法：

1. 新建一个 GitHub 仓库。
2. 解压 `cat-sound-player-github-pages.zip`。
3. 把解压出来的全部文件上传到仓库根目录。
4. 在仓库设置里打开 Pages，选择 `main` 分支和根目录。
5. 等待 GitHub Pages 发布完成后，访问它给出的链接。

如果要新增声音，先把声音文件放进 `audio` 目录，运行 `刷新声音列表.ps1`，再把更新后的 `audio` 目录和 `audio/audio-list.js` 上传到 GitHub。

## 功能

- 随机播放猫咪叫声
- 连续随机播放
- 每段声音结束后随机等待 3 到 10 秒
- 上一个声音
- 下一只猫
- 显示当前播放文件名
- iPhone、Android、电脑、平板自适应
