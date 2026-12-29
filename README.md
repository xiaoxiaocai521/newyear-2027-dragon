<div align="center">

# 金龙戏珠 · 2027

**给网页添一点跨年气氛的透明动效 —— 单文件接入，零框架、零 CDN、零外部图片依赖。**

![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?logo=javascript&logoColor=black) ![Canvas](https://img.shields.io/badge/Canvas-2D-E34F26?logo=html5&logoColor=white) ![Zero Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

[在线演示](https://www.aipayone.cn/) · [快速开始](#快速开始) · [API 参考](#api-参考) · [实现原理](#实现原理与素材) · [许可证](#许可证)

</div>

---


![透明动效：金龙追逐龙珠，两侧悬挂 2027 宫灯，烟花在落点绽放](assets/preview.png)

## 项目亮点

| 能力 | 说明 |
| --- | --- |
| 单文件接入 | 只需引入 `newyear-2027.js`，脚本加载后自动启动；素材已内嵌，无需额外部署图片 |
| 跟随式动效 | 移动鼠标或在触屏上单指滑动，金龙沿龙珠轨迹转身，龙尾由骨骼链自然跟随 |
| 点击烟花 | 点击或轻触任意位置，烟花在落点绽放；也可通过 API 在指定坐标触发 |
| 不打扰页面 | 动效层透明、不占正文空间，不拦截按钮点击与页面滚动 |
| 自动归位 | 停止移动 5 秒后，金龙沿弧线回到顶部中央；两侧四盏宫灯排成「2027」 |
| 无障碍友好 | 遵循系统「减少动态效果」设置，此时只保留静态宫灯与原生指针 |

## 快速开始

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

## API 参考

在脚本加载后调用：

```js
NewYear2027.fire(innerWidth / 2, innerHeight / 2); // 在视口中心放烟花
NewYear2027.hide();                               // 暂停并隐藏动效
NewYear2027.show();                               // 继续显示
NewYear2027.destroy();                            // 清除图层与事件监听，恢复指针
```

单页应用可以在挂载时调用 `NewYear2027.init({ top: 64 })`，卸载时调用 `NewYear2027.destroy()`。使用系统「减少动态效果」设置时，只保留静态宫灯和原生指针。

## 实现原理与素材

- [金龙头部](assets/dragon-head.webp) 和 [龙爪、尾焰图集](assets/dragon-parts.webp) 是透明 WebP 原素材，由生成式图像工具辅助制作。脚本已内嵌这两张图，运行时不用另外部署。单独替换文件不会改变脚本里的图像。
- 金鳞、背鳍、须和烟花由 Canvas 绘制；灯笼和龙珠使用内联 SVG。龙身通过 86 个骨骼节点跟随实际路径。
- [透明预览图](assets/preview.png) 由脚本在空白页面上渲染。

## 友情链接

- [AiPayOne](https://www.aipayone.cn/)

## 项目结构

```text
newyear-2027.js   # 动效脚本（素材已内嵌，部署只需这一个文件）
assets/           # 龙头、龙爪与尾焰的透明 WebP 原素材及预览图
LICENSE           # MIT 许可证
```

## 贡献

欢迎通过 Issue 反馈兼容性问题，或提交 Pull Request 改进动效与性能。提交前请在桌面与移动端各验证一次，并确认「减少动态效果」模式下表现正常。

## 许可证

代码与随附素材采用 [MIT 许可证](LICENSE)。
