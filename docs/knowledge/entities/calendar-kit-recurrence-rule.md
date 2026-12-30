# Calendar API 的重复规则 RecurrenceRule

## 实体概念

`RecurrenceRule` 是 Calendar API 对外的重复规则对象，C++ 结构体。写入日程时，规则对象拼成字符串存入 `Events` 表的 `rrule` 和 `exdate` 两列；读取日程时，再解析回对象。存储侧不解析这个字符串，见[重复规则](../technologies/rrule.md)。

## 上下文与场景

- 入口：ArkTS 侧以对象字面量放在 `Event.recurrenceRule` 里传入，见[Calendar API 的日程对象 Event](calendar-kit-event.md)。
- 典型流程：应用传入规则对象，Calendar API 把它拼成 rrule 字符串并写入日程；查询日程时，在 `eventKey` 里指定 `recurrenceRule` 才会返回解析后的重复规则对象。
- 异常路径：未传 `recurrenceFrequency` 时，写入的 `rrule` 是空字符串。

## 数据模型

除 `recurrenceFrequency` 外，其余字段都是可选的，不传就不写入字符串。

| 字段 | 含义 |
| --- | --- |
| `recurrenceFrequency` | 频率，`YEARLY`、`MONTHLY`、`WEEKLY`、`DAILY` |
| `expire` | 重复的截止时间 |
| `count` | 重复的次数 |
| `interval` | 重复的间隔 |
| `excludedDates` | 排除的时间点数组，写入 `exdate` |
| `daysOfWeek` | 每周的星期，取值 1 到 7，依次对应 `MO` 到 `SU` |
| `daysOfMonth` | 每月的第几天，取值 1 到 31 |
| `daysOfYear` | 每年的第几天，取值 1 到 366 |
| `weeksOfMonth` | 每月的第几周，取值 1 到 5 |
| `weeksOfYear` | 每年的第几周，取值 1 到 53 |
| `monthsOfYear` | 月份，取值 1 到 12 |

rrule 字符串的格式：

- 只有 `recurrenceFrequency` 决定规则是否成立。未传 `recurrenceFrequency` 时，写入的 `rrule` 是空字符串。传入时，字符串以 `FREQ=<频率>` 开头，后面依次是公共部分、`;WKST=SU` 和按频率追加的部分。
- `FREQ` 的取值是 `DAILY`、`WEEKLY`、`MONTHLY`、`YEARLY` 之一。
- 公共部分中，`expire`、`count`、`interval` 的值为正时，分别写成 `;UNTIL=<时间>`、`;COUNT=<数值>`、`;INTERVAL=<数值>`。
- 按频率追加的部分由 `BYDAY`、`BYMONTHDAY`、`BYMONTH`、`BYYEARDAY`、`BYWEEKNO` 子句组成，取值来自上表中与该频率相关的字段。
- 时间字符串的格式是 `YYYYMMDDTHHMMSSZ`，按 UTC 生成。`exdate` 是若干个这样的时间字符串，用逗号连接。

## 规格与约束

- 查询日程时，只有在 `eventKey` 里指定了 `recurrenceRule`，才会返回解析后的重复规则对象。

## 知识关联

- 字符串的拼装和解析规则见[重复规则](../technologies/rrule.md)。
- 带重复规则的日程如何生成实例，见[实例展开](../technologies/instance-expansion.md)。

## 代码与符号

| 符号 | 位置 | 作用 |
| --- | --- | --- |
| `RecurrenceRule` 结构体 | `calendarmanager/common/calendar_define.h` | ArkTS 侧和 CJ 侧共用的数据结构定义 |
| `GetRule`、`SetRRuleValue` | `calendarmanager` 的 `native`、`cj` 目录 | 对象与 rrule 字符串的互转 |
