# GEOFlow Wiki 首页

欢迎来到 GEOFlow Wiki。

GEOFlow 是一套面向 GEO 内容工程、AI 搜索适配、多站点分发与自动化内容运营的开源系统。它不是简单的 CMS，也不是单纯的 AI 写作工具。它更像一套内容操作系统：把模型、企业知识库、素材、任务、审核、发布、数据分析、GEOFlow Agent / WordPress REST / 通用 HTTP API 分发，以及 Skill / CLI / API 协同能力串成一条完整链路。

当前正式版：[GEOFlow v3.1.0](https://github.com/yaojingang/GEOFlow/releases/tag/v3.1.0)，配套 [Updater v0.4.0](https://github.com/yaojingang/geoflow-updater/releases/tag/v0.4.0)，发布于 2026 年 9 月 9 日。已有实例请先阅读 [3.1 升级教程](v3.1.0-升级教程)。

[仓库文档中心](https://github.com/yaojingang/GEOFlow/blob/main/docs/README.md) · [更新日志](更新日志)

配套双架构镜像和签名更新源已公开，11 项正式候选验收全部通过。本次 3.0.0 到 3.1.0 升级及首次蓝绿布局转换需要维护窗口；已受管旧站先升级 Updater，再通过宿主机 CLI 确认维护计划。

[蓝绿部署与自动迁移教程](蓝绿部署与自动迁移教程) · [English tutorial](Blue-Green-Deployment-and-Automatic-Migrations)：首次签名安装、旧站接管、计划升级、备份和恢复。执行前请核对教程中的发布版本前提。

## 界面预览

<table>
  <tr>
    <td width="34%" rowspan="3"><img src="https://raw.githubusercontent.com/yaojingang/GEOFlow/main/docs/images/screenshots/analytics.png" alt="GEOFlow 中文数据分析" /><br /><sub>数据分析</sub></td>
    <td width="33%" rowspan="2"><img src="https://raw.githubusercontent.com/yaojingang/GEOFlow/main/docs/images/screenshots/site-settings.png" alt="GEOFlow 中文网站设置" /><br /><sub>网站设置</sub></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/yaojingang/GEOFlow/main/docs/images/screenshots/home.png" alt="GEOFlow 中文后台首页" /><br /><sub>后台首页</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="https://raw.githubusercontent.com/yaojingang/GEOFlow/main/docs/images/screenshots/task-management.png" alt="GEOFlow 中文任务管理" /><br /><sub>任务管理</sub></td>
  </tr>
  <tr>
    <td width="33%"><img src="https://raw.githubusercontent.com/yaojingang/GEOFlow/main/docs/images/screenshots/ai-config.png" alt="GEOFlow 中文 AI 模型配置" /><br /><sub>AI 模型配置</sub></td>
    <td width="33%"><img src="https://raw.githubusercontent.com/yaojingang/GEOFlow/main/docs/images/screenshots/materials.png" alt="GEOFlow 中文素材管理" /><br /><sub>素材管理</sub></td>
  </tr>
</table>

这个 Wiki 主要回答 6 类问题：

- GEOFlow 到底是什么
- 它适合什么团队和场景
- 它的底层方法论是什么
- 它的内容边界和使用底线是什么
- 应该如何部署、分发和逐步采用
- 未来会往哪里继续演进

推荐阅读顺序：

1. [什么是 GEOFlow](什么是-GEOFlow)
2. [GEOFlow 方法论](GEOFlow-方法论)
3. [使用边界与内容底线](使用边界与内容底线)
4. [适用场景](适用场景)
5. [场景部署与使用方式](场景部署与使用方式)
6. [核心能力总览](核心能力总览)
7. [模型接入指南](模型接入指南)
8. [AI 知识库教程](AI知识库教程)
9. [知识库切片与 RAG](知识库切片与RAG)
10. [分发管理与目标站点](分发管理与目标站点)
11. [数据分析与日志](数据分析与日志)
12. [模板与主题工作流](模板与主题工作流)
13. [更新日志](更新日志)
14. [推荐采用路径](推荐采用路径)
15. [Skill / CLI / API 生态](Skill-CLI-API-生态)
16. [路线图](路线图)
17. [作者与项目](作者与项目)
18. [快速上手](快速上手)
19. [常见问题](常见问题)
20. [部署指南](部署指南)
21. [部署脚本使用指南](部署脚本使用指南)
22. [部署检查清单](部署检查清单)

如果只用一句话描述 GEOFlow：

> 它是一套把“知识资产建设、AI 内容生成、审核发布、数据分析、多站点分发和自动化协同”工程化的内容系统。

当前已经可用的核心能力包括：

- 多模型接入与配置，支持 OpenAI-compatible Provider 和 Gemini 原生接口
- chat / embedding 模型类型、Provider URL 适配与连接测试
- 素材库统一管理
- 作者库、知识库语义切片规划、企业知识库草稿生成与向量化状态预览
- 任务调度、队列、Worker 执行
- 草稿、审核、发布工作流，以及本地 / 渠道 / 本地加渠道的发布范围控制
- 面向搜索和 AI 引用的前台输出
- GFM Markdown 文章渲染和历史图片路径兼容
- 模板预览、主题切换、主题在线编辑与主题包机制
- 分发管理、GEOFlow Agent 目标站点包、WordPress REST 渠道和通用 HTTP API 渠道
- 静态首页、详情页、sitemap、`llms.txt` 和 TXT 地图生成
- 系统总览、单站运营、多站分发、访问日志和 AI 爬虫数据分析
- 后台多语言、版本更新提醒、管理员管理
- Skill / CLI / API 协同能力

这套系统的目标不是扩大信息噪音，而是帮助团队更高效地维护真实、优质、可持续更新的知识内容。
