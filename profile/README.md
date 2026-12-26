# mugsun

mugsun 是一套可私有化部署的企业级中后台开源平台，涵盖业务后端、管理后台、行为埋点 SDK 与跨端组件库。

各模块以独立仓库维护，默认全部部署在自有服务器上，不依赖公有云服务。

[文档](https://docs.mugsun.com/) | [English](https://docs.mugsun.com/en/) | [快速开始](https://docs.mugsun.com/guide/getting-started)

![管理后台的埋点数据概览页](https://docs.mugsun.com/readme/track-overview.png)

## 试用

装好 Docker 后执行下面三条命令，后端、管理后台、数据库和 Redis 都在容器里一键启动：

```bash
git clone https://github.com/mugsun/mugsun-boot.git && cd mugsun-boot
docker compose -f docker-compose.full.yml up -d --build
docker compose -f docker-compose.full.yml run --rm init show
```

最后一条命令打印管理员口令。打开 <http://127.0.0.1:8088>，用 `admin` 登录。

## 开源仓库（v1.0.0）

```mermaid
flowchart LR
    U["浏览器"]
    BIZ["你的业务页面<br/>@mugsun/track-web"]
    PC["mugsun-pc<br/>管理后台"]
    BOOT["mugsun-boot<br/>后端，模块化单体"]
    PG[("PostgreSQL / MySQL / 国产库")]
    REDIS[("Redis")]

    U --> PC
    PC -->|"/api"| BOOT
    BIZ -->|"/track/collect"| BOOT
    BOOT --> PG
    BOOT --> REDIS
```

| 仓库 | 说明 |
| --- | --- |
| [mugsun-boot](https://github.com/mugsun/mugsun-boot) | 模块化单体后端（JDK 21 / Spring Boot 4 / Jackson 3），自带 RBAC、多租户、六方言迁移、工作流、国密加密与可选 AI / GIS / 埋点模块 |
| [mugsun-pc](https://github.com/mugsun/mugsun-pc) | PC 管理后台，基于 Vue 3 + TypeScript + Vite + Element Plus |
| [mugsun-core](https://github.com/mugsun/mugsun-core) | 公共内核与 BOM（含 16 个 Spring Boot 4 Starter），已发布至 Maven Central |
| [mugsun-track](https://github.com/mugsun/mugsun-track) | Web 行为埋点与会话回放 SDK，npm 包名为 `@mugsun/track-web` |
| [mugsun-uniappx-ui](https://github.com/mugsun/mugsun-uniappx-ui) | uni-app x 蒸汽模式跨端 UI 组件库（151 个组件，覆盖 Android / iOS / HarmonyOS / 小程序 / Web） |
| [mugsun-docs](https://github.com/mugsun/mugsun-docs) | 官方中英双语文档站 [docs.mugsun.com](https://docs.mugsun.com/) 源码 |
| [mugsun-skills](https://github.com/mugsun/mugsun-skills) | 官方 AI 编程助手工程技能集 |

以上开源仓库均采用 MIT 许可证。

## 适合什么项目

| 适合 | 不适合 |
| --- | --- |
| 需要私有化交付、数据不出内网的企业级中后台项目 | 纯拖拽无代码建站平台 |
| 需要一体化管理后台 + 行为分析 / AI / GIS 扩展的项目 | 仅需静态前端模板、不需要后端的项目 |
| 需要国产数据库（达梦、openGauss、人大金仓）或国密算法的项目 | 一次性临时脚本项目 |

## 参与贡献

贡献指南、安全漏洞报告方式与 Issue 模板见 [mugsun/.github](https://github.com/mugsun/.github)。
