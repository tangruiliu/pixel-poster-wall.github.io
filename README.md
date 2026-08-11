# Pixel Poster Wall

一个温馨像素农场风格的海报墙与月度回忆编辑器。

## 功能

- 9 个室内、农场、海滩、节庆与矿洞主题场景
- 上传 JPG、PNG、WEBP，并转换为固定 36 色拼豆画
- 海报拖动、缩放、复制、删除、图层调整与木质画框
- 自动保存当前编辑状态
- 成品预览、命名、时间水印与 PNG 导出
- 月度美好回忆日历
- 每日照片等比例适配、拖动定位与 1–3 倍缩放
- 月历 PNG 导出
- 离线 HTML 导出

所有照片处理均在用户浏览器本地完成。

## 本地打开

推荐使用本地静态服务器：

```bash
python3 -m http.server 8080
```

然后访问 `http://localhost:8080`。

## 上传并启用 GitHub Pages

1. 在 GitHub 新建一个空仓库。
2. 将本项目的全部文件上传到仓库根目录。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中，将 Source 设为 **GitHub Actions**。
5. 推送到 `main` 分支后，工作流会自动发布网站。
6. 部署完成后，在仓库右侧 **Deployments** 或 Settings → Pages 中打开网站链接。

## 数据说明

海报墙状态保存在浏览器本地存储中；月度回忆照片保存在 IndexedDB 中。更换浏览器或清除网站数据后，本地内容不会自动同步。

## 项目结构

```text
index.html                 网站入口
app.js                     海报墙与日历交互
calendar-fix.js            月历自适应导出
*.css                      像素 UI 样式
rooms/                     场景模板
.github/workflows/pages.yml GitHub Pages 自动部署
```
