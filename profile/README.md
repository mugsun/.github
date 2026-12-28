<div align="center">
  <a href="https://docs.mugsun.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://docs.mugsun.com/logo-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://docs.mugsun.com/logo.svg" />
      <img src="https://docs.mugsun.com/logo.svg" alt="Mugsun" width="240" />
    </picture>
  </a>

  <p><strong>可私有化部署的企业级全栈开源平台 —— Spring Boot 4 后端、Vue 3 管理后台、Maven 公共基座、行为埋点 SDK、uni-app x 五端组件库、双语文档站与 11 套 AI 工程技能包。</strong></p>

  <p>Self-hosted enterprise open-source platform — Spring Boot 4 backend, Vue 3 admin console, Maven core starters, web analytics SDK, uni-app x Vapor UI, bilingual docs &amp; 11 AI Agent Skills.</p>

  <p>
    <a href="https://docs.mugsun.com/">文档</a> |
    <a href="https://docs.mugsun.com/en/">English</a> |
    <a href="https://docs.mugsun.com/guide/getting-started">快速开始</a> |
    <a href="https://docs.mugsun.com/demo">在线演示</a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://docs.mugsun.com/screenshots/track/track-overview-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://docs.mugsun.com/readme/track-overview.png" />
    <img src="https://docs.mugsun.com/readme/track-overview.png" alt="Mugsun 管理后台数据概览（亮暗双主题）" width="100%" />
  </picture>
</p>

各模块以独立仓库维护，默认全部部署在自有服务器上，不依赖公有云服务；所有开源仓库均采用 MIT 许可证，无加密包、无商业墙。

## 试用

装好 Docker 后执行下面三条命令，后端、管理后台、数据库和 Redis 都在容器里一键启动：

```bash
git clone https://github.com/mugsun/mugsun-boot.git && cd mugsun-boot
docker compose -f docker-compose.full.yml up -d --build
docker compose -f docker-compose.full.yml run --rm init show
```

最后一条命令打印管理员口令。打开 <http://127.0.0.1:8088>，用 `admin` 登录。

## 开源仓库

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

| 仓库 | 版本 | 定位 |
| --- | --- | --- |
| [mugsun-boot](https://github.com/mugsun/mugsun-boot) | `v1.0.0` | Spring Boot 4 模块化后端（权限、多租户、工作流、埋点、GIS、AI，六库方言） |
| [mugsun-pc](https://github.com/mugsun/mugsun-pc) | `v1.0.0` | Vue 3.5 + Vite 7 + Element Plus 管理后台，动态菜单权限与亮暗双主题 |
| [mugsun-core](https://github.com/mugsun/mugsun-core) | `v1.0.0` | Maven Central 公共基座（BOM + 零 Spring 工具包 + 16 个 Spring Boot 4 Starter） |
| [mugsun-track](https://github.com/mugsun/mugsun-track) | `v1.0.0` | 自托管浏览器埋点 SDK（`@mugsun/track-web`，行为、Web Vitals、错误与会话回放） |
| [mugsun-uniappx-ui](https://github.com/mugsun/mugsun-uniappx-ui) | `v1.0.3` | 原生 uni-app x 蒸汽模式五端 UI 组件库（151 个组件 + 9 套场景模板） |
| [mugsun-docs](https://github.com/mugsun/mugsun-docs) | `v1.0.0` | 双语文档站 [docs.mugsun.com](https://docs.mugsun.com/) 与 `llms.txt` 源码 |
| [mugsun-skills](https://github.com/mugsun/mugsun-skills) | `v1.0.0` | 11 套 Agent Skills 工程化协作技能包（规划、设计、多库迁移、TDD、巡检与审查） |

## 适合什么项目

| 适合 | 不适合 |
| --- | --- |
| 需要私有化交付、数据不出内网的企业级中后台项目 | 纯拖拽无代码建站平台 |
| 需要一体化管理后台 + 行为分析 / AI / GIS 扩展的项目 | 仅需静态前端模板、不需要后端的项目 |
| 需要国产数据库（达梦、openGauss、人大金仓）或国密算法的项目 | 一次性临时脚本项目 |

## 参与贡献

贡献指南见 [CONTRIBUTING.md](https://github.com/mugsun/.github/blob/main/CONTRIBUTING.md)（[English](https://github.com/mugsun/.github/blob/main/CONTRIBUTING_EN.md)），安全漏洞报告方式与 Issue 模板见 [SECURITY.md](https://github.com/mugsun/.github/blob/main/SECURITY.md) 与 [mugsun/.github](https://github.com/mugsun/.github)。

## 社区致谢

感谢 [LINUX DO](https://linux.do/) 社区的技术交流与支持。
