# 公众号双封面生成器

一个用于生成微信公众号双封面的在线工具。

## 功能特性

- 支持渐变色、纯色背景
- 支持图片背景上传
- 卡片和主封面文字自定义
- 文字阴影效果（无、中等、强烈）
- 背景装饰文字（可调整位置、大小、透明度）
- 文字位置XY控制
- 文字背景（浅色、深色、无）
- 一键生成双封面

## 本地预览

```bash
# 启动本地服务器
python3 -m http.server 8000

# 然后在浏览器访问
http://localhost:8000
```

## 部署到 Vercel

### 方法一：通过 GitHub 部署（推荐）

1. **创建 GitHub 仓库**
   - 访问 [GitHub](https://github.com/)
   - 登录后点击右上角 "+" → "New repository"
   - 填写仓库名称（例如：wechat-cover-generator）
   - 选择 "Public" 公开仓库
   - 点击 "Create repository"

2. **上传文件到 GitHub**
   - 在新创建的仓库页面，点击 "uploading an existing file"
   - 点击 "Choose your files" 选择 `index.html` 和 `README.md` 文件
   - 在 "Commit changes" 中填写提交信息（例如："Initial commit"）
   - 点击 "Commit changes"

3. **连接到 Vercel**
   - 访问 [Vercel](https://vercel.com/) 并登录
   - 点击右上角 "+ New Project"
   - 选择 "Import Git Repository"
   - 找到你刚才创建的 GitHub 仓库
   - 点击 "Import"

4. **配置并部署**
   - **Framework Preset**：选择 "Other"
   - **Build Command**：留空
   - **Output Directory**：留空
   - 点击 "Deploy"
   - 等待部署完成（通常需要 1-2 分钟）

### 方法二：使用 Vercel CLI 部署

1. **安装 Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **部署项目**
   ```bash
   cd /Users/raylenehashimoto/Documents/新媒体/Shiyancang/公众号双封面生成器
   vercel
   ```

3. **按照提示完成部署**

## 访问网站

部署完成后，Vercel 会提供一个免费的域名，例如：
`https://wechat-cover-generator.vercel.app`

## 更新网站

- 修改 `index.html` 文件
- 推送到 GitHub 仓库
- Vercel 会自动检测到更新并重新部署

## 技术栈

- HTML5
- CSS3
- JavaScript (原生)
- Canvas API

## 浏览器支持

- Chrome
- Firefox
- Safari
- Edge