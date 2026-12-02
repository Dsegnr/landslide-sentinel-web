# 边坡哨兵 · 多传感器监测与分级预警 Web

React / TypeScript + FastAPI 的监测与预警可视化项目。公开仓库收录 Web 工程快照和本地运行说明。

**竞赛成果**　《边坡哨兵：空天地一体化滑坡监测预警系统》获 2026 年第十届中国（国际）传感器创新创业大赛河南赛区高校组创新应用类二等奖。

## 网站状态与本地体验

网站已下线。可按[本地运行步骤](#本地运行)启动 Web 工程，或查看[固定演示场景、地形资源与数据说明](docs/DEMO.md)。

## 已实现的工程功能

- 多通道监测过程线、历史查询、预警等级与来源标识。
- 当前状态与未来风险展示，区分硬件通道和外部水文数据。
- 三维坡体与地形约束情景展示、地图、天气参比。
- 设备通信、数据完整性、实时推送及轮询恢复。
- 普通用户浏览与独立管理权限，管理操作审计。

除硬件外，本人独立完成前端、后端、数据库及核心软件算法开发，并完成测试与部署。团队硬件、上游数据与第三方基础组件保留原有归属。

## 本地运行

需要 Python 3.12、Node.js 与 npm。以下步骤使用独立的本地 SQLite 数据库。

```powershell
cd backend
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt
Copy-Item .env.example .env
# 编辑 .env，为本地 JWT、普通用户及管理员分别设置配置。
.venv/Scripts/python -m uvicorn main:app --host 127.0.0.1 --port 8081
```

另开终端：
```powershell
cd frontend
npm ci
npm run dev
```

打开 http://localhost:5173 。使用自己在 `backend/.env` 中配置的本地账号登录。

```powershell
# 前端测试与构建
cd frontend
npm test
npm run build
# 后端鉴权测试，在独立测试 SQLite 中运行
cd ../backend
python tests/test_auth.py
```

## 数据与研究边界

本仓库不附带数据库、现场照片、在线地图瓦片缓存、大型科研数据、模型参数、论文稿件、未发表实验协议、知识库或生产凭据。必要的固定演示场景与地形派生文件已附带，来源及许可边界见 [资源说明](docs/ASSETS.md)。部分影像与预测功能需要另行配置具有使用权的素材和模型；本地源码版不等同于完整线上部署副本。缺少模型时不应将占位状态理解为真实预测。

已发布数据成果见 [ScienceDB / DOI 10.57760/sciencedb.014lj](https://doi.org/10.57760/sciencedb.014lj)，王佳豪为第一位作者；原始观测来自数据记录列明的上游来源，并非均由本人采集。数据集公开不等于论文发表，论文修订和后续研究继续私有保留。

预警研究针对明确协议下的变形事件；地形情景并非经岩土标定的动力学预测。本项目不构成现场灾害预报或安全保证。

## 代码来源与发布记录

Web 骨架参考团队 [XINGTU](https://github.com/Talent-Star-Map/XINGTU)，使用 React、FastAPI、Three.js、Leaflet、ECharts 等第三方组件，各自权利与许可证保持。此仓库为源码公开展示，尚未另行授予覆盖所有代码和素材的统一开源许可证。

本次从本地 Web 工作区按白名单创建全新历史，不公开旧私有仓库的研究文件与历史。2026-11-10 导出快照的文件哈希见[当时的发布清单](docs/release-manifest.json)。2026-11-10 发布时的检查结果见[验证记录](docs/VALIDATION.md)。
