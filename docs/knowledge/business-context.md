# 业务背景

## 应用定位

本仓实现 OpenHarmony 中预置的日历存储应用（包名 `com.ohos.calendardata`），负责日程、日历、提醒等数据的存储和管理，外部应用通过 DataShare 访问入口和 Calendar API（ArkTS 侧和 CJ 侧）读写这些数据。

| 部分 | 职责 |
| -- | -- |
| Calendar | 内建基础应用，实现日月视图查看、日程创建查看等与用户交互相关的基础操作 |
| Calendar API | 提供免 SQL 的对象化数据读写访问能力 |
| CalendarData（本仓） | 负责日程管理、提醒管理以及数据管理等功能 |

## 职责边界

- 用户交互（日月视图查看、日程创建查看等）由 Calendar 应用负责。
- 重复规则的解析和重复实例的展开不在本仓实现，`rrule` 模块的 `hasRecurrence()` 固定返回 `false`。

## 外部系统

| 外部系统 | 与本仓的关系 |
| -- | -- |
| DataShare 调用方 | 通过 URI `datashare:///calendardata/<表路径>` 增删改查，本仓的入口只按低权限处理请求 |
| Calendar API 调用方 | 通过 Calendar API 读写日历数据，Calendar API 再通过 DataShare 访问本仓 |
| 日程编辑页 | Calendar API 的 `editEvent` 拉起名为 `EditorUIExtensionAbility` 的组件 |
| Calendar 应用 | 提供日历界面，与用户交互，通过 DataShare 访问本仓的数据 |
| DataShare 框架 | 校验 DataShare 调用方的读写权限 |
| 提醒代理 | 系统常驻服务，读取 `CalendarAlerts` 表的数据并按时发送提醒通知 |
