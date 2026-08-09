# 水工结构地震动力分析

三个典型水工结构（混凝土重力坝 / 双曲拱坝 / 土石坝）× 三种地震动力分析方法
（等效静力法 / 反应谱法 / 时程分析法）的完整对比分析工程。

**数值内核全部自写**：2D CST 有限元、稀疏模态分析、Newmark-β 时程积分、
反应谱（SRSS/CQC）、Seed-Idriss 等效线性化——不依赖任何商业有限元软件。

## 功能亮点

- **三维交互网页**（`web/viewer3d.html`）：three.js WebGL 三维模型 +
  地震变形动画 + 位移/应力着色 + 轨道控制，离线可用
- **综合门户**（`index.html`）：三维可视化 / 交互图 / 报告 / 画廊一页集成
- **自包含中文报告**（`report.html`）：内嵌全部图表与结果表
- **动画 GIF**、plotly 交互图、静态图共 11 个可视化产物

## 快速开始

```bash
# 1) 一键部署（Windows 双击 deploy.bat，或）
python -m http.server 8000
# 浏览器打开 http://127.0.0.1:8000/index.html

# 2) 完整重跑分析流水线（生成 results/figs/web/report）
python src/main.py

# 3) 运行测试（15 项：解析解对照 + 模型 + 产物完整性）
python -m pytest tests/ -q
```

依赖：`numpy scipy matplotlib pandas seaborn pillow imageio plotly`
（见 requirements.txt，Python 3.9+）。

## 目录结构

```
├── index.html          综合门户（三维 + 交互图 + 报告 + 画廊）
├── report.html         自包含中文分析报告
├── gallery.html        图表画廊
├── deploy.bat          一键部署脚本（Windows）
├── DEPLOY.md           部署指南（本地/局域网/GitHub Pages/Vercel/国内）
├── web/                三维交互网页（viewer3d.html + three.js + data.js）
├── figs/               二维图表（PNG / GIF / plotly HTML）
├── results/            分析结果（summary.csv / results.json）
├── src/                数值内核与分析代码
│   ├── fe2d.py         CST 有限元求解器（组装/约束/应力恢复）
│   ├── analysis.py     模态分析 / Newmark-β / 反应谱 / SRSS / CQC
│   ├── seismic.py      地震波读取 / 基线校正 / 调幅 / 人工波合成
│   ├── models.py       三结构模型（含 Westergaard 动水附加质量）
│   ├── run_analysis.py 三种方法对比分析主流程
│   ├── visualize.py    二维可视化（静态图/GIF/plotly）
│   ├── export_viewer.py 三维网页数据导出
│   ├── report.py       HTML 报告生成
│   └── main.py         一键流水线
├── data/               地震波记录（EL Centro 1940 / Ferndale 1954）
└── tests/              pytest 测试（15 项）
```

## 模型说明

| 结构 | 模型 | 基频 |
|---|---|---|
| 重力坝 | Koyna 型 2D 平面应变 CST（996 节点），Delaunay 网格，
  计入 Westergaard 动水附加质量（满库 96.5 m） | 2.45 Hz |
| 拱坝 | 拱冠梁变截面梁 + 拱效应刚度标定 | 2.03 Hz |
| 土石坝 | 20 层剪切楔 MDOF + Seed-Idriss 等效线性化 | 2.60 Hz |

地震输入：EL Centro 1940 / Ferndale 1954 实测记录 + 人工合成设计谱波 +
近断层脉冲波（Kobe/Taft 原始记录因网络限制未获取，报告已注明）。

## 主要结果（EL Centro 1940，坝顶位移）

| 结构 | 等效静力 (SRSS) | 反应谱 (CQC) | 时程 | 备注 |
|---|---|---|---|---|
| 重力坝 | 33.6 mm | 33.6 mm | 32.1 mm | 三法偏差 <6% |
| 拱坝 | 13.4 mm | 13.4 mm | 13.4 mm | 高度一致 |
| 土石坝 | 38.2 mm | 38.2 mm | 41.0 / **85.3** mm | 等效线性化放大 2.1 倍 |

土石坝非线性效应显著：EL Centro 作用下 G/Gmax 降至 0.43，线性分析
会明显低估地震位移。
