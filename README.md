# The Margin — Blog

Static site on Vercel. All deployable assets live under `public/`.

## Vercel 设置

在 Vercel 项目里：**Settings → General → Root Directory** 设为 **`public`**。  
这样 `/consensus-ceiling`、`/ai-marketing-paradox`、静态资源路径才会与 `vercel.json` 里的 rewrites 一致。

## 本地预览

```bash
cd public && python3 -m http.server 8765
```

## 项目结构

```
blog/
├── vercel.json             # rewrites（根目录保留）
├── public/
│   ├── index.html          # 重定向到 /consensus-ceiling
│   ├── consensus-ceiling/index.html
│   ├── ai-marketing-paradox.html
│   ├── infographic.html
│   ├── images/
│   └── favicon.svg
└── README.md
```

## URL

- `/consensus-ceiling` — 第一篇
- `/ai-marketing-paradox` — 第二篇（含信息图 iframe）

## Image Credits (第一篇)

- Hero: Luke Chesser (Unsplash)
- Section 1: Vitaly Gariev (Unsplash)
- Section 2: 1981 Digital (Unsplash)
