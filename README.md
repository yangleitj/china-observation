# 中国观察 · China Observation

> 基于官方统计数据的中国社会变迁观察站
> An observation station of China's social change based on official statistics

本站汇集基于中国官方统计公报（国家统计局、民政部等）的数据可视化文章，聚焦人口、婚姻、生育、城镇化等社会长期趋势。所有图表均为纯静态 SVG 渲染，无需联网或 JavaScript 即可查看，数据可追溯至官方源头。

This site collects data-visualization articles based on China's official statistical communiqués (National Bureau of Statistics, Ministry of Civil Affairs, etc.), focusing on long-term social trends — population, marriage, fertility, urbanization. All charts are pure static SVG, viewable without network or JavaScript, with data traceable to official sources.

## 文章列表 · Articles

| 文章 Article | 数据跨度 | 数据来源 |
|---|---|---|
| [中国结婚率与出生率（2000—2024）](articles/marriage-birth-rates-2000-2024.html) | 2000—2024（25年） | 民政部、国家统计局历年统计公报 |

## 站点结构 · Site Structure

```
china-observation/
├── index.html                                      # 首页 Homepage
├── articles/
│   └── marriage-birth-rates-2000-2024.html         # 结婚率vs出生率文章
├── README.md
└── .gitignore
```

## 技术特点 · Technical Notes

- **纯静态 SVG 图表** — 用 Python 预计算坐标，SVG 直接内嵌于 HTML，不依赖任何 JavaScript 或 CDN，任意环境均可渲染。
- **官方数据优先** — 所有数据采集自中国官方来源（民政部《民政事业发展统计公报》、国家统计局《国民经济和社会发展统计公报》等），优先于媒体/第三方。
- **深色主题** — 适配 IDE 暗色风格；红色=涨/结婚、金色=出生率（中国股市惯例：红涨绿跌）。
- **GitHub Pages 托管** — 启用后访问 `https://<username>.github.io/china-observation/`。

## 本地预览 · Local Preview

直接用浏览器打开 `index.html` 即可，或启动本地服务：

```bash
python3 -m http.server 8000
# 访问 http://localhost:8000
```

## 数据来源 · Data Sources

- 民政部《2024年民政事业发展统计公报》（2025-07-30 发布）
- 国家统计局《中华人民共和国2024年国民经济和社会发展统计公报》（2025-02-28 发布）
- 民政部历年《社会服务发展统计公报》《民政事业发展统计公报》（2000—2023）
- 国家统计局历年统计公报、第六次（2010）/第七次（2020）全国人口普查、《中国统计年鉴》

## License

数据版权归官方来源所有；本站可视化代码与排版采用 MIT License。
