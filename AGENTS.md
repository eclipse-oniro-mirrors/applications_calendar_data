# AGENTS.md

本文件为 AI 编码 Agent 提供 applications_calendar_data 仓库的工作指引。

## 仓库范围

- 日历存储应用：hvigor 工程的 6 个模块 `entry`、`dataprovider`、`datamanager`、`datastructure`、`rrule`、`common`，见 `build-profile.json5`。
- Calendar API：`calendarmanager/` 目录，由 GN 单独构建，见 `calendarmanager/BUILD.gn`。单元测试在 `calendarmanager/test/unittest`，由 GN 目标 `calendarmanager_test` 构建。新增测试源文件时，要把文件路径加入 `calendarmanager/test/BUILD.gn` 的 `sources`，否则这个文件不会被编译。
- 编译方法见 `README_zh.md` 的「使用说明」。

## 必须遵守的编码规则

修改代码前必须遵守 `docs/knowledge/coding-standards.md` 中的编码规则。

## 构建与验证

- IDE 构建：用 DevEco Studio 打开工程，选择 Build → Build Haps(s)/APP(s) → Build Hap(s)。产物在工程目录的 `build/outputs` 下，未配置签名时只生成未签名的包。
- 版本构建：在 OpenHarmony 源码目录下执行 `./build.sh --product-name <产品名> --ccache --build-target calendar_data`。
- 安装：执行 `hdc_std install "<hap 包路径>"`。

## 分支与提交

- 主干是保护分支，不能直接推送，改动要通过合并请求评审后才能合入。
- 提交说明要写明改动针对的问题或目的、根因和解决方案。

## 知识库索引

结构化知识位于 `docs/knowledge/`，优先查阅知识库，再查阅其余文档。

| 类别 | 知识文件 | 说明 |
| -- | -- | -- |
| 术语 | [glossary.md](docs/knowledge/glossary.md) | 术语表 |
| 背景 | [business-context.md](docs/knowledge/business-context.md) | 应用定位、职责边界、外部系统 |
| 架构 | [architecture.md](docs/knowledge/architecture.md) | 逻辑架构、Calendar API 的架构图和调用时序图、模块职责、架构约束 |
| 编码 | [coding-standards.md](docs/knowledge/coding-standards.md) | 编码规则 |
| 实体 | [entities/data-tables.md](docs/knowledge/entities/data-tables.md) | 日历、日程、实例、提醒、日程提醒、参与者 6 张表的规则 |
| 实体 | [entities/calendar-kit-event.md](docs/knowledge/entities/calendar-kit-event.md) | Calendar API 的日程对象 `Event` |
| 实体 | [entities/calendar-kit-calendar-account.md](docs/knowledge/entities/calendar-kit-calendar-account.md) | Calendar API 的 `CalendarAccount` 和 `CalendarConfig` |
| 实体 | [entities/calendar-kit-recurrence-rule.md](docs/knowledge/entities/calendar-kit-recurrence-rule.md) | Calendar API 的重复规则 `RecurrenceRule` |
| 技术 | [technologies/datashare.md](docs/knowledge/technologies/datashare.md) | DataShare 访问入口、低权限的数据范围、请求的分派 |
| 技术 | [technologies/database-init.md](docs/knowledge/technologies/database-init.md) | 数据库的打开与初始化 |
| 技术 | [technologies/instance-expansion.md](docs/knowledge/technologies/instance-expansion.md) | 实例的展开与查询 |
| 技术 | [technologies/alerts.md](docs/knowledge/technologies/alerts.md) | 提醒的生成、公共事件通知 |
| 技术 | [technologies/rrule.md](docs/knowledge/technologies/rrule.md) | 重复规则 |
| 技术 | [technologies/calendar-api-overview.md](docs/knowledge/technologies/calendar-api-overview.md) | Calendar API 的分层、对外接口、ArkTS 侧与 CJ 侧的差异 |
| 技术 | [technologies/calendar-api-datashare.md](docs/knowledge/technologies/calendar-api-datashare.md) | Calendar API 访问数据的方式、权限、过滤条件 |
