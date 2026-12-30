# Calendar API 的日历账户 CalendarAccount 与 CalendarConfig

## 实体概念

| 对象 | 含义 |
| --- | --- |
| `CalendarAccount` | Calendar API 对外的日历账户对象，对应 `Calendars` 表的一行，作为 `createCalendar`、`getCalendar` 的参数 |
| `CalendarConfig` | 日历的配置对象，通过 `Calendar` 的 `getConfig`、`setConfig` 读写 |
| `Calendar` | 创建或查询日历后得到的对象，带 `id` 属性。日程的增删改查和配置的读写都通过它进行 |

## 上下文与场景

- 入口：应用用 `CalendarManager` 的 `createCalendar` 创建日历，或用 `getCalendar` 查询日历，两种方式都得到 `Calendar` 对象。
- 典型流程：取得 `Calendar` 对象后，用 `getConfig` 读取配置，用 `setConfig` 修改配置。
- 异常路径：`name` 和 `type` 缺失或类型不符时返回错误码 23900001。

## 数据模型

`CalendarAccount` 的字段：

| 字段 | 必填 | 含义 |
| --- | --- | --- |
| `name` | 是 | 账户名 |
| `type` | 是 | 账户类型，本地日历为 `local` |
| `displayName` | 否 | 显示名称，长度上限 64 |

`CalendarConfig` 的字段：

| 字段 | 必填 | 含义 |
| --- | --- | --- |
| `enableReminder` | 否 | 是否开启提醒 |
| `color` | 否 | 日历颜色，可传 `#` 加 6 位或 8 位十六进制的字符串，也可传数值；未传时取默认色 |

## 规格与约束

- `name` 和 `type` 必填，缺失或类型不符时返回错误码 23900001。
- `getCalendar(account)` 按账户名和账户类型查询日历。不传参数时查询默认日历，即 `name` 为 `phone`、`type` 为 `local` 的日历。

## 知识关联

- 日历表的读写规则见[数据表](data-tables.md)。
- `Calendar` 对象操作的日程对象见[Calendar API 的日程对象 Event](calendar-kit-event.md)。
- 数据读写的通道见[Calendar API 访问 DataShare](../technologies/calendar-api-datashare.md)。

## 代码与符号

| 符号 | 位置 | 作用 |
| --- | --- | --- |
| `CalendarAccount`、`CalendarConfig` 结构体 | `calendarmanager/common/calendar_define.h` | ArkTS 侧和 CJ 侧共用的数据结构定义 |
| `Calendar` 类 | `calendarmanager/native` | ArkTS 侧的日历对象，承载日程和配置的操作 |
