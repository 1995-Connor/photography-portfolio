# 个人摄影网站

一个极简主义风格的个人摄影网站，采用杂志排版设计，适合社交分享。

## 预览效果

```
┌─────────────────────────────────────────────────────┐
│  CHENYU        作品  关于  联系                     │
├─────────────────────────────────────────────────────┤
│                                                     │
│                    CHENYU                           │
│           用镜头捕捉光影                            │
│         记录生活中的诗意瞬间                        │
│                                                     │
│                      ↓                              │
│                                                     │
│    ┌───────────────────────────────────┐           │
│    │                                   │           │
│    │        大幅开场照片               │           │
│    │                                   │           │
│    └───────────────────────────────────┘           │
│    阿尔卑斯 · 晨曦                                  │
│    Sony A7R IV | 24mm f/8 | 1/250s ISO100         │
│                                                     │
│    ┌───────────────┐  ┌───────────────┐           │
│    │               │  │               │           │
│    │   照片网格    │  │   照片网格    │           │
│    │               │  │               │           │
│    └───────────────┘  └───────────────┘           │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## 特性

- ✨ **杂志排版**：大小图交替，有节奏感
- 🎨 **极简设计**：大量留白，突出照片
- 📱 **响应式**：完美适配手机和电脑
- 🖼️ **灯箱效果**：点击全屏查看
- 📝 **拍摄信息**：展示相机参数和地点
- 🚀 **即刻部署**：纯静态 HTML，可部署到任何静态托管

## 使用方式

### 1. 本地预览

```bash
# 方式 1: 直接打开
open index.html

# 方式 2: 使用本地服务器
python3 -m http.server 8000
# 访问 http://localhost:8000
```

### 2. 替换照片

编辑 `index.html`，找到 `<img>` 标签，替换 `src` 属性：

```html
<!-- 原图 -->
<img src="https://images.unsplash.com/..." alt="...">

<!-- 替换为你的照片 -->
<img src="./photos/your-photo.jpg" alt="你的作品标题">
```

推荐照片存放结构：
```
photography-site/
├── index.html
└── photos/
    ├── cover.jpg      # 封面大图
    ├── photo-001.jpg
    ├── photo-002.jpg
    └── ...
```

### 3. 修改文字

- **标题**：搜索 `hero-title` 修改 "CHENYU"
- **副标题**：搜索 `hero-subtitle` 修改介绍语
- **关于我**：搜索 `about-text` 修改个人介绍
- **页脚**：搜索 `footer-text` 修改版权信息

### 4. 部署上线

#### GitHub Pages（推荐）

```bash
# 1. 初始化 Git
cd ~/projects/photography-site
git init
git add .
git commit -m "Initial commit"

# 2. 创建仓库并推送
# 在 GitHub 创建新仓库后执行：
git remote add origin https://github.com/YOUR_USERNAME/photography-site.git
git push -u origin main

# 3. 在 GitHub 仓库设置启用 Pages
# Settings → Pages → Source → main branch → Save
```

访问：`https://YOUR_USERNAME.github.io/photography-site`

#### Vercel / Netlify

直接拖拽项目文件夹即可部署。

#### 你自己的服务器

```bash
# 上传到服务器
scp -r ~/projects/photography-site/* user@your-server:/var/www/html/
```

## 自定义样式

编辑 `index.html` 中的 `<style>` 部分：

```css
:root {
  --bg-color: #fafafa;        /* 背景色 */
  --text-primary: #1a1a1a;    /* 主文字色 */
  --text-secondary: #666;     /* 次要文字色 */
  --accent: #2a2a2a;          /* 强调色 */
}
```

## 添加更多照片

复制现有照片模块，粘贴到新位置：

```html
<!-- 单张大图 -->
<article class="photo-spread fade-in">
  <div class="photo-container">
    <img src="..." alt="..." onclick="openLightbox(this.src)">
  </div>
  <div class="photo-meta">
    <div>
      <h2 class="photo-title">标题</h2>
      <p class="photo-description">描述文字...</p>
    </div>
    <div class="photo-details">
      <span>相机型号</span>
      <span>参数</span>
      <span>拍摄地点</span>
    </div>
  </div>
</article>
```

## 技术栈

- 纯 HTML5 + CSS3 + 原生 JavaScript
- 无需构建工具
- 无需 npm 依赖
- 使用 Unsplash 占位图（请替换为自己的照片）

## 浏览器支持

- Chrome / Safari / Firefox / Edge（最新版）
- iOS Safari 12+
- Android Chrome 80+

---

**祝你使用愉快！** 📸
