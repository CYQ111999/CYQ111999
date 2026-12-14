<div align="center">

# Liwei · CYQ111999

**Go 后端开发 | Web API · 中间件 · 分布式系统实践**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
[![Followers](https://img.shields.io/github/followers/CYQ111999?style=flat-square&label=followers)](https://github.com/CYQ111999?tab=followers)

[About](#about--简介) · [Capabilities](#core-competencies--核心能力) · [Selected Work](#selected-work--代表项目) · [Impact](#impact--影响力)

</div>

---

## About / 简介

- 聚焦 **Go 后端**：Web API 分层架构、Gin/GORM、MySQL/Redis、JWT 鉴权与事务一致性。
- 正在把 **IM 微服务**（基于 OpenIM Server v3.8 二次开发）从「可运行」推进到「可解释、可压测、可运维」。
- 同时维护 **浏览器自动化工具**，面向课程场景提供离线依赖、题库与提交保护；该项目是当前 stars 最高的原创仓库。
- 关注云原生存储与可观测性，向 `rook`、`seaweed-block`、`OpsiMate`、`fillprompt` 等上游项目提交过 PR。

## Core Competencies / 核心能力

| 领域 | 能力 | 项目依据 |
| --- | --- | --- |
| Go Web 后端 | API → Service → DAO → Model 分层；Gin 路由与中间件；GORM；参数校验 | `gin-mall`、`bluebell` |
| 数据存储 | MySQL 事务与库存原子扣减；Redis Pipeline / 有序集合 / 单机登录 token；雪花 ID | `gin-mall`、`bluebell` |
| 认证与安全 | JWT 无状态鉴权；Bearer Token；地址与购物车接口的 `user_id` 越权防护 | `gin-mall`、`bluebell` |
| 微服务与消息 | gRPC/Protobuf、Kafka、WebSocket 长连接、MongoDB 持久化、Redis + 本地缓存分层 | `IM-Server`（OpenIM v3.8 二次开发） |
| 工程化 | Docker Compose、Mage、Makefile、Swagger、Zap、Air 热重载 | `IM-Server`、`bluebell` |
| 自动化 | Python + Playwright；离线依赖打包；题库匹配与提交次数保护 | `mooc-shuake-assistant` |

## Selected Work / 代表项目

| 项目 | 说明 | 技术栈 | Stars |
| --- | --- | --- | --- |
| [mooc-shuake-assistant](https://github.com/CYQ111999/mooc-shuake-assistant) | 中国大学 MOOC 数据结构与算法课程自动化工具；双击即用，内置题库、离线依赖与提交保护 | Python · Playwright | [![stars](https://img.shields.io/github/stars/CYQ111999/mooc-shuake-assistant?style=flat-square&label=stars)](https://github.com/CYQ111999/mooc-shuake-assistant/stargazers) |
| [IM-Server](https://github.com/CYQ111999/IM-Server) | 基于 OpenIM Server v3.8 的即时通讯服务端二次开发；保留 Apache-2.0 归属，完成模块剥离、注释中文化与中文文档重构 | Go · gRPC · Kafka · MongoDB · Redis · WebSocket | [![stars](https://img.shields.io/github/stars/CYQ111999/IM-Server?style=flat-square&label=stars)](https://github.com/CYQ111999/IM-Server/stargazers) |
| [gin-mall](https://github.com/CYQ111999/gin-mall) | 从零手写的电商后端 API；覆盖用户、商品、购物车、地址与订单模块，实践事务、库存扣减与幂等支付 | Go · Gin · GORM · MySQL · JWT | [![stars](https://img.shields.io/github/stars/CYQ111999/gin-mall?style=flat-square&label=stars)](https://github.com/CYQ111999/gin-mall/stargazers) |
| [bluebell](https://github.com/CYQ111999/bluebell) | 社区/博客类后端；注册登录、发帖浏览与投票，含 JWT、Redis 有序集合热度、雪花 ID 与统一响应码 | Go · Gin · MySQL · Redis · JWT | [![stars](https://img.shields.io/github/stars/CYQ111999/bluebell?style=flat-square&label=stars)](https://github.com/CYQ111999/bluebell/stargazers) |
| [go-](https://github.com/CYQ111999/go-) | 早期 Go 学习项目：基于 TCP 的命令行聊天室，练习并发连接与 Redis 连接池 | Go · TCP · Redis | [![stars](https://img.shields.io/github/stars/CYQ111999/go-?style=flat-square&label=stars)](https://github.com/CYQ111999/go-/stargazers) |

## Impact / 影响力

- 原创项目仓库 **5** 个（不含个人资料仓库）；各项目实时 stars 见上表徽章，本次复核合计 **19 stars**（2026-12-14：`mooc-shuake-assistant` 7 / `gin-mall` 4 / `go-` 3 / `IM-Server` 3 / `bluebell` 2）。
- **5 followers**（页首徽章为动态数据）。
- 上游 PR：**7 个**——`rook` 2、`seaweed-block` 1、`fillprompt` 3、`OpsiMate` 1；核实到 `4 open / 3 closed`，合并状态待补充。
- GitHub Achievements：待补充（当前成就页未显示可核实的已获得徽章）。

## To Be Added / 待补充

- 邮箱、个人站点、所在地、公司/学校：GitHub 公开资料为空，待本人确认后补充。
- GitHub Achievements 徽章：未核实到已获得徽章。
- 上游 PR 合并状态：仅核实到 open/closed，未核实 merged。
- 实习经历细节：`IM-Server` 仓库描述写有「实习项目改造」，具体公司与时间未核实，暂不展示。

---

数据截至 **2026-12-14**。本页只陈述可从公开资料与仓库源码核实的内容。
