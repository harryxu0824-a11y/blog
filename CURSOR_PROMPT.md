# 给 Cursor 的 Prompt — 第二篇博客（信息图作业）

我有两个新 HTML 文件需要加到现有的 TheMargin 博客项目里：

1. `ai-marketing-paradox.html` — 第二篇博客文章页面（~500 字 + 嵌入的信息图）
2. `infographic.html` — 独立的信息图页面，通过 iframe 嵌入到博客文章里

## 需要做的事情

### 1. 把文件放到正确的位置

把 `ai-marketing-paradox.html` 和 `infographic.html` 都放到 `public/` 目录下。

### 2. 更新 vercel.json

在 rewrites 里加一条新规则，让 `/ai-marketing-paradox` 指向 `ai-marketing-paradox.html`：

```json
"rewrites": [
    { "source": "/consensus-ceiling", "destination": "/index.html" },
    { "source": "/ai-marketing-paradox", "destination": "/ai-marketing-paradox.html" }
]
```

### 3. 检查 iframe 嵌入

博客页面里用 iframe 嵌入了 `infographic.html`。确保 iframe 的 src 路径在部署后能正确加载。如果需要的话改成绝对路径。

### 4. 提交并部署

```
git add .
git commit -m "add second blog post: AI marketing paradox infographic"
git push origin main
```

## 不要改动的东西

- 不要修改第一篇博客 (index.html / consensus-ceiling)
- 不要改信息图或博客文章的内容、CSS、颜色
- 品牌系统跟第一篇完全一致，不需要改任何全局样式

## 部署后确认

部署完成后，这两个 URL 都应该能访问：
- https://blog-sooty-five-59.vercel.app/consensus-ceiling（第一篇）
- https://blog-sooty-five-59.vercel.app/ai-marketing-paradox（第二篇）

确认第二篇页面里的信息图 iframe 能正常显示，以及底部 CTA 链接到 /consensus-ceiling 能正常跳转。
