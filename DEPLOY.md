# 部署指南

本项目是纯静态网页 + 本地数值分析，部署方式灵活。以下按推荐程度排列。

## 〇、中国用户最快路径（无需服务器、无需账号）

**单文件版**：运行 `python src/build_single.py` 生成
`web/single_viewer.html`（3.1MB）——three.js 与全部数据已内联，
**双击即用**，可微信发送、优盘拷贝、网盘分享，任何电脑浏览器都能打开。
（`report.html` 本身就是 6MB 自包含单文件，同样可直接分享。）

## 一、本地一键部署（零依赖，推荐先用这个）

**Windows**：双击 `deploy.bat`（或命令行 `deploy.bat 9000` 指定端口），
脚本会自动启动 HTTP 服务器并打开浏览器访问
`http://127.0.0.1:8000/index.html`（默认端口 8000）。

**Mac / Linux**：在项目目录执行
```bash
python3 -m http.server 8000
```
然后浏览器访问 `http://127.0.0.1:8000/index.html`。

**局域网访问**（手机/其他电脑）：确保在同一 Wi-Fi，找到本机局域网 IP
（`ipconfig` 或 `ifconfig`），访问 `http://<你的IP>:8000/index.html`。
服务器已绑定 `0.0.0.0`。

## 二、公网部署（免费，5 分钟上线）

项目完全静态化，任意静态托管平台可直接部署。部署前请先本地运行
`python src/main.py` 生成全部产物（figs / results / web/data.js / report.html）。

### 方案 A：GitHub Pages（推荐，国内可配置加速）
1. 把整个项目推送到 GitHub 仓库：
   ```bash
   git init && git add . && git commit -m "water structure seismic analysis"
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```
2. 仓库 Settings → Pages → Source 选 `main` 分支 / root 目录 → Save
3. 等待 1-2 分钟，访问 `https://<用户名>.github.io/<仓库名>/index.html`

### 方案 B：Vercel（全球 CDN，自动 HTTPS）
1. 访问 https://vercel.com 用 GitHub 账号登录 → New Project → Import 该仓库
2. Framework Preset 选 **Other**，Build Command 留空，Output 目录留空
3. Deploy 后获得 `https://<项目名>.vercel.app` 网址

### 方案 C：Netlify（拖拽上传，无需 Git）
1. 访问 https://app.netlify.com/drop
2. 把整个项目文件夹直接拖入，数秒后获得 `https://<随机名>.netlify.app`

### 方案 D：国内平台（国内访问最快，推荐国内用户使用）
- **Gitee Pages（码云，国内访问快，教程最全）**：
  1. 注册 https://gitee.com → 新建仓库（公开）→ 上传全部文件
     （或 `git remote add origin https://gitee.com/<用户名>/<仓库名>.git` 推送）
  2. 仓库 → 服务 → **Gitee Pages** → 部署分支选 `master`、部署目录留空
  3. 首次使用需实名认证（手机号即可），审核后获得
     `https://<用户名>.gitee.io/<仓库名>/index.html`
  - 注意：Gitee Pages 需手动"更新"才会重新部署（每次推送后点一次）
- **腾讯云 COS / 阿里云 OSS**：创建存储桶 → 开启"静态网站"功能 →
  上传全部文件 → 获得官方域名（国内直连快）；绑定自定义域名需 ICP 备案
- **Coding Pages / 华为云 OBS**：同类静态托管，国内节点

### 方案 E：内网穿透（临时给朋友看，无需备案）
- **cpolar / ngrok / frp**：把本机 `8000` 端口映射到公网临时域名，
  3 分钟即可生成一个 `https://xxx.cpolar.cn` 链接发给对方（无需服务器）

## 三、注意事项

1. **三维网页**（`web/viewer3d.html`）需要浏览器 WebGL 支持；
   数据文件 `web/data.js`（2.5MB）已随页面加载，无需后端。
2. **重新生成数据**：修改模型/参数后运行 `python src/main.py`，
   会重新生成 results / figs / web/data.js / report.html。
3. **分析代码**不需要部署到公网（数值计算在本地完成），
   公网上发布的是计算结果的静态展示。
4. 若部署后三维页面空白，多数是浏览器 WebGL 未开启或硬件加速被禁用；
   可在浏览器地址栏输入 `chrome://gpu` 检查。

## 四、目录结构速览

```
├── index.html          综合门户（三维 + 交互图 + 报告 + 画廊）
├── report.html         自包含分析报告（内嵌全部图表）
├── gallery.html        图表画廊
├── deploy.bat          一键部署脚本（Windows）
├── web/                三维交互网页（viewer3d.html + three.js + 数据）
├── figs/               二维图表（PNG / GIF / plotly HTML）
├── results/            分析结果（summary.csv / results.json）
├── src/                数值内核与分析代码（Python）
└── data/               地震波原始记录
```
