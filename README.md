# 小林不动产官网 / Kobayashi Real Estate Official Website

这是小林不动产公司的官方网站，支持日语、中文和英语三种语言。

## 功能特点

- 多语言支持（日/中/英）
- 响应式设计，支持移动端和桌面端
- 静态网站，无需后端服务器
- 适配 Cloudflare Pages 部署

## 部署到 Cloudflare Pages

1. Fork 或上传此项目到您的 GitHub 仓库
2. 登录 Cloudflare Pages
3. 创建新项目并连接到您的 GitHub 仓库
4. 使用以下设置：
   - 构建命令：留空（静态网站无需构建）
   - 构建输出目录：`/`
5. 部署

## 本地预览

```bash
npm run serve
```

然后访问 `http://localhost:8080`

## 项目结构

- `index.html` - 主页面
- `css/` - 样式文件
- `js/` - JavaScript 文件
- `images/` - 图片资源
- `locales/` - 多语言文件
