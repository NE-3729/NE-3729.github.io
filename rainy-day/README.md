# Rainy Day · 网页版雨夜壁纸

从 Steam 创意工坊 Wallpaper Engine 壁纸「• Rainy Day」（ID 1403160205）提取的网页版，
原本是 Codrops 的 [RainEffect](https://github.com/codrops/RainEffect) WebGL 演示（作者 Lucas Bebber）。

## 用途

把旧手机摆在桌上当电子摆件：打开网页 → 全屏 → 屏幕常亮 → 一整屏雨夜城市。

## 相比原壁纸的改动

- **只保留雨天**：原壁纸那套「大雨 / 小雨 / 晴 / 雷雨 / 辐射」五场景轮播已去掉，只剩默认的雨夜场景。
- **画面自适应手机**：画布像素按背景图原始比例（2834×1644）算，显示尺寸用 `max(100vw, 100vh × 比例)` 兜底，竖屏不会把城市压扁变形，也不会在上下露黑边，多出来的部分居中裁掉。
- **无交互**：点屏幕不做任何事（iOS Safari 不支持网页全屏 API，所以原先的「轻点全屏」在 iPhone 上无效，已移除）。
- **屏幕常亮**：用 Wake Lock API 阻止自动锁屏（需要 https 或 localhost）。
- **可加到主屏幕**：带 manifest，添加到主屏幕后以全屏独立窗口打开，没有地址栏。
- **瘦身**：两张主纹理 PNG→WebP(q96)，其余纹理 WebP(q88)；删掉未引用的 `city.png`(4.9MB)、`z6a8egfca5001.png`(6.6MB)、未压缩 JS 副本和另外两个演示页。整站 23.5MB → 1.2MB。
- **渲染上限**：devicePixelRatio 封顶 1.5，省电、降发热。
- 修掉了原版温度里 `°` 的乱码。

## 用法

用浏览器打开（建议起个本地 http 服务，`file://` 下 Chrome 可能不让 WebGL 取本地纹理）：

```
python -m http.server 8123
```

然后访问 <http://localhost:8123>。

- 手机浏览器打开 → 「添加到主屏幕」→ 从桌面图标启动（全屏、无地址栏）
- 浏览器里直接看会有顶部状态栏和底部地址栏，那是浏览器自己的界面，网页去不掉；只有添加到主屏幕（standalone）才能真正无边。

## 文件

```
index.html            页面（内联了尺寸计算、常亮、全屏交互）
css/style.css
js/rain.js            WebGL 渲染逻辑（原 index.min.js，改了两处：尺寸计算、纹理后缀）
img/drop-*.png        水珠贴图
img/weather/*.webp    天气纹理（只有 rain 那两张是实际渲染用的）
manifest.webmanifest  PWA 配置
```

注：`img/weather` 里另外 4 套天气纹理（合计约 40KB）还留着，因为 `js/rain.js` 初始化时会引用它们的变量，删文件要连带改代码，收益不大。

## 许可

原始 WebGL 效果来自 Codrops（MIT），城市夜景背景与纹理来自该创意工坊壁纸作者。
仅供个人使用，不要用于商业分发。