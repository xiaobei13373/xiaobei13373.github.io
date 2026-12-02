# 郭金榜 · 具身智能与机器人

双语个人作品集，介绍 Dexora（ICRA 2026）、LIBERO-Safety（ECCV 2026）、机器人项目与个人经历。

## 本地预览

在仓库根目录启动静态服务器。

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

打开 [中文版](http://127.0.0.1:8000/) 或 [English version](http://127.0.0.1:8000/en/)。

## 维护与部署

- `index.html` 是中文主页，`en/index.html` 是英文主页。更新项目和个人介绍时同步修改两页。
- `assets/styles.css` 是两页共享的样式。头像和字体由同一网站提供。
- 部署到任意静态托管平台时，将仓库根目录作为发布目录。GitHub Pages 可以直接选择 `main` 分支的 `/(root)`。

Instrument Sans 字体的许可见 [OFL](assets/instrument-sans-OFL.txt)。
