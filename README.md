# 银河系三维尘埃密度图 · HR7 5 kpc

Gaia DR4 XP 视差与定标后色余重建的太阳周围 5 kpc 三维尘埃密度图。

- **交互式三维图：** https://bingqiuchen.github.io/GDR4_XP3D/
- **主页：** https://bingqiuchen.github.io/

## 文件结构

- `GDR4_XP3D/index.html`：完整的交互式三维图。单个自包含 HTML，约 10.7 MB；数据、样式和 JavaScript 均已内嵌，不加载外部 CDN、字体、图片或网络接口。
- `HR7_3D/index.html`：旧路径的轻量重定向页，会把访问者带到新的交互图地址。
- `index.html`：指向交互图的主页入口。
- `before_HR7_3D.html`：此前 GitHub Pages 的 Hello World 占位页备份。
- `.nojekyll`：让 GitHub Pages 原样提供该大型静态 HTML 文件，避免不必要的 Jekyll 处理。

## 使用

打开 https://bingqiuchen.github.io/GDR4_XP3D/ 。页面中可用鼠标旋转、缩放、切换高度范围和显示项。

## 星表

完整星表后续将上传至国家天文科学数据中心（NADC）：https://nadc.china-vo.org/ 。具体星表条目的链接待上传后补充。

## 说明

本图由 Gaia DR4 恒星的视差和经 LAMOST 星对法色余定标的 XP 色余反演得到。交互图是一个自包含 HTML 文件。
