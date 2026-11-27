# christmas-tree-v17.6

单文件 HTML 圣诞树 Canvas 动画（无外部依赖，GitHub Pages 托管）。

## 文件
- `index.html` — 页面、样式、脚本全部内联，浏览器直接打开即可运行。

## 本地预览
双击 `index.html`，或起静态服务：

```bash
npx serve .
# 或
python3 -m http.server 8080
```

## GitHub Pages
仓库 Settings → Pages → Source 选 `main` 分支、目录 `/ (root)`，保存后访问：
`https://ws12333.github.io/christmas-tree-v17.6/`

## 效果
- 七层分层松树，层底积雪、渐变立体树形
- 彩色彩灯随机闪烁 + 悬挂装饰挂球摆动
- 飘落雪花、背景星星、树下礼盒与蝴蝶结
- 自适应窗口尺寸，自动循环动画
