# christmas-tree-v17.6

一棵会下雪的圣诞树，整个页面只有一个 `index.html`：没有任何依赖、没有构建步骤，双击就能打开。

## 页面里有什么

- **树冠**：三层 SVG 渐变枝叶，边缘带一层浅浅的雪色
- **灯串**：沿圆锥螺旋盘绕的 128 颗灯，按前后景深浅自动调节大小与亮度
- **挂饰**：39 颗随机分布的彩球，错峰闪烁，带轻微光晕
- **顶星**：五角星 + 呼吸光晕
- **雪**：canvas 落雪，带风向摆动与景深模糊
- **交互**：点击任意位置会炸开一小把金色星屑

## 本地打开

```bash
git clone https://github.com/bin6052/christmas-tree-v17.6.git
open christmas-tree-v17.6/index.html
```

## 在线预览

开启 GitHub Pages 后访问：https://bin6052.github.io/christmas-tree-v17.6/

## 改造建议

- 换配色：改 `:root` 里的 `--gold`，以及 `#leafA/#leafB/#leafC` 三个渐变
- 想改树的层数：加一条 `<path>` 到 `#foliage`，再在脚本的 `tiers` 数组里补一组坐标
- 想少一点雪：调 `buildFlakes()` 里的 `count` 上限

Merry Christmas 🎄