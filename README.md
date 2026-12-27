# 金龙戏珠 · 2027

**[在线演示 ↗](https://www.aipayone.cn/)**

![透明动效：金龙追逐龙珠，两侧悬挂 2027 宫灯，烟花在落点绽放](assets/preview.png)

一个给网页增添跨年气氛的透明动效。原生 JavaScript，单文件使用，不依赖框架、CDN 或外部图片。

移动鼠标或在触屏上单指滑动，金龙会沿着龙珠的轨迹转身，龙尾稍后跟上。点击或轻触可在落点放烟花。停止移动 5 秒后，金龙沿弧线回到顶部中央。两侧的四盏宫灯从左到右排成「2027」。

## 接入

只需下载 [newyear-2027.js](newyear-2027.js)，放进网站的静态资源目录，按实际路径引入一次：

```html
<script defer src="/newyear-2027.js"></script>
```

脚本加载后自动启动。默认在页面顶部的 `header` 下方显示宫灯，动效层不占正文空间，也不拦截按钮点击或页面滚动。

如果需要避开固定导航，在上面的脚本标签上选用一个属性即可：

| 属性 | 用法 |
| --- | --- |
| `data-after=".site-nav"` | 按指定导航元素的位置调整顶部留白 |
| `data-top="64"` | 固定留出 64 个 CSS 像素 |

## 手动控制

在脚本加载后调用：

```js
NewYear2027.fire(innerWidth / 2, innerHeight / 2); // 在视口中心放烟花
NewYear2027.hide();                               // 暂停并隐藏动效
NewYear2027.show();                               // 继续显示
NewYear2027.destroy();                            // 清除图层与事件监听，恢复指针
```

单页应用可以在挂载时调用 `NewYear2027.init({ top: 64 })`，卸载时调用 `NewYear2027.destroy()`。使用系统「减少动态效果」设置时，只保留静态宫灯和原生指针。

## 素材

- [金龙头部](assets/dragon-head.webp) 和 [龙爪、尾焰图集](assets/dragon-parts.webp) 是透明 WebP 原素材，由生成式图像工具辅助制作。脚本已内嵌这两张图，运行时不用另外部署。单独替换文件不会改变脚本里的图像。
- 金鳞、背鳍、须和烟花由 Canvas 绘制；灯笼和龙珠使用内联 SVG。龙身通过 86 个骨骼节点跟随实际路径。
- [透明预览图](assets/preview.png) 由脚本在空白页面上渲染。

## 友情链接

- [AiPayOne](https://www.aipayone.cn/)

## 许可

代码与随附素材采用 [MIT 许可证](LICENSE)。

