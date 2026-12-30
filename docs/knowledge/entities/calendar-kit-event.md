# Calendar API 的日程对象 Event

## 实体概念

`Event` 是 Calendar API 对外的日程对象，C++ 结构体，ArkTS 侧以对象字面量传给 `Calendar` 的 `addEvent`、`addEvents`、`updateEvent`、`updateEvents`、`editEvent`。一个 `Event` 对应 `Events` 表的一行，`attendee`、`reminderTime` 数组的每个元素各对应一张子表的一行。

## 上下文与场景

- 入口：应用取得 `Calendar` 对象后，把 `Event` 传给日程的增删改方法；日程的查询方法返回 `Event` 对象。
- 典型流程：新增日程时先插入 `Events` 表，再插入参与人，最后逐条插入提醒。更新日程时先更新 `Events` 表，再删除该日程原有的全部参与人和提醒，然后按传入的对象重新插入。
- 异常路径：必填字段缺失或类型不符时返回错误码 23900001，日程不写入。

## 数据模型

| 字段 | 必填 | 含义 |
| --- | --- | --- |
| `type` | 是 | 日程类型，`NORMAL` 或 `IMPORTANT` |
| `startTime` | 是 | 开始时间 |
| `endTime` | 是 | 结束时间 |
| `id` | 否 | 日程 id，`updateEvent` 时必须带 |
| `title` | 否 | 标题。新增时未传写空串，更新时未传不修改 |
| `isAllDay` | 否 | 是否全天日程 |
| `timeZone` | 否 | 日程的时区 |
| `description` | 否 | 日程的描述 |
| `location` | 否 | 地点，含位置名称、经度、纬度 |
| `service` | 否 | 一键服务，含 `type`、`uri`、`description` |
| `attendee` | 否 | 参与人数组，每个元素写入 `Attendees` 表一行 |
| `reminderTime` | 否 | 提醒分钟数数组，写入前先排序、去重 |
| `identifier` | 否 | 日程标识 |
| `recurrenceRule` | 否 | 重复规则，写入 `rrule` 和 `exdate` 两列 |
| `instanceStartTime`、`instanceEndTime` | 否 | 实例的开始和结束时间，只在 `queryEventInstances` 的结果里出现 |

## 规格与约束

- 必填字段缺失或类型不符时返回错误码 23900001；`updateEvent` 不带 `id` 时也返回 23900001。可选字段不传或类型不符时取空值，不报错。
- `getEvents` 不指定返回字段时，返回的日程不含 `recurrenceRule`。需要时在 `eventKey` 里指定 `recurrenceRule`。

## 知识关联

- `attendee`、`reminderTime` 对应的子表，以及日程表的读写规则，见[数据表](data-tables.md)。
- `recurrenceRule` 与 `rrule` 字符串的对应关系见[Calendar API 的重复规则 RecurrenceRule](calendar-kit-recurrence-rule.md)。
- 数据读写的通道见[Calendar API 访问 DataShare](../technologies/calendar-api-datashare.md)，可调用的方法见[Calendar API 分层与对外接口](../technologies/calendar-api-overview.md)。

## 代码与符号

| 符号 | 位置 | 作用 |
| --- | --- | --- |
| `Event` 结构体 | `calendarmanager/common/calendar_define.h` | ArkTS 侧和 CJ 侧共用的数据结构定义 |
| `Event` 的参数解析和结果转换 | `calendarmanager/napi` | JS 对象与 `Event` 结构体互转 |
