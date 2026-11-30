# 娅娅天地 · Olivia Rodrigo OR3 沉浸式 2.5D 音乐卧室

这是一个零构建依赖、所有美术素材均已内联打包的独立公网部署包，解压后可直接一键部署到 **Netlify** 或 **Vercel** 生成公开 HTTPS 链接，无需访问者登录任何账号。

## 30 秒一键公网部署方式

### 方式 A：Netlify Drop（最简单，免命令行）
1. 解压本压缩包，得到 `yaya-world-or3-deploy` 文件夹（内含 `index.html`、`netlify.toml`、`vercel.json`）。
2. 浏览器打开 https://app.netlify.com/drop 。
3. 将整个文件夹直接拖入页面，几秒内即可生成全球可访问的 HTTPS 公网链接。

### 方式 B：Vercel CLI
```bash
npm i -g vercel
cd yaya-world-or3-deploy
vercel --prod
```

### 方式 C：本地直接运行
直接双击 `index.html` 在浏览器中打开，或在文件夹内执行：
```bash
python3 -m http.server 8080
```
