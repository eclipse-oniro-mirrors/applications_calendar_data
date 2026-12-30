# 重复规则

日程的实例生成见 [instance-expansion.md](instance-expansion.md)，重复规则对象的字段见 [Calendar API 的重复规则对象](../entities/calendar-kit-recurrence-rule.md)。

## 解决的问题

应用用「每天」「每周几」「每月几号」这样的方式描述日程的重复。重复规则以字符串保存在 `Events` 表的 `rrule` 列，由 Calendar API 负责拼装和解析。ArkTS 存储侧不解析、不展开重复规则，只把字符串原样保存。

## 核心概念与术语

| 术语 | 含义 |
| -- | -- |
| rrule 字符串 | 保存在 `Events.rrule` 列的重复规则字符串 |
| `exdate` | `Events` 表的一列，保存重复规则中排除的时间点 |
| `RecurrenceRule` | Calendar API 对外的重复规则对象，写入时拼成 rrule 字符串 |

## 原理

### rrule 字符串的格式

- 以分号分隔的 `键=值` 列表，例如 `FREQ=WEEKLY;WKST=SU;BYDAY=MO`。没有重复规则时是空字符串。
- 开头是 `FREQ=` 加重复频率，`DAILY`、`WEEKLY`、`MONTHLY`、`YEARLY` 四种频率后面都带 `;WKST=SU`。
- `UNTIL`、`COUNT`、`INTERVAL` 只在有值且大于 0 时写入。`UNTIL` 的格式是 `YYYYMMDDTHHMMSSZ`。
- `WEEKLY` 追加 `BYDAY`，`MONTHLY` 追加 `BYDAY` 或 `BYMONTHDAY`，`YEARLY` 按 `daysOfYear`、`weeksOfYear`、`monthsOfYear` 等字段的组合追加对应的键，`DAILY` 不追加。没有设置对应的字段时，取日程开始时间所在的星期、日或月。

### 解析时识别的部分

| 键 | 填入的字段 |
| -- | -- |
| `FREQ` | `recurrenceFrequency` |
| `COUNT`、`INTERVAL` | `count`、`interval` |
| `UNTIL` | `expire` |
| `BYDAY` | `daysOfWeek`。项的前面带数字时，数字填入 `weeksOfMonth` |
| `BYWEEKNO`、`BYMONTHDAY`、`BYYEARDAY`、`BYMONTH` | `weeksOfYear`、`daysOfMonth`、`daysOfYear`、`monthsOfYear` |

## 使用方式

| 使用方 | 做法 |
| -- | -- |
| 应用侧 | 通过 Calendar API 的 `RecurrenceRule` 对象设置重复规则，放在 `Event.recurrenceRule` 里传入，不需要自己拼字符串 |
| 存储侧 | 把 `rrule`、`exdate` 当作普通字符串保存和返回，不解析 |

设置每周重复的日程示例（示意代码）：

```ts
await calendar.addEvent({
  type: EventType.NORMAL,
  startTime: 1700000000000,
  endTime: 1700003600000,
  title: '示例日程',
  recurrenceRule: { recurrenceFrequency: RecurrenceFrequency.WEEKLY, daysOfWeek: [1, 3] }
});
```

## 代码关联

| 代码 | 作用 |
| -- | -- |
| `calendarmanager` 的 `native`、`cj` 目录 | `GetRule` 把对象拼成 rrule 字符串，`SetRRuleValue` 等函数把字符串解析回对象 |
| `rrule` 模块 | `hasRecurrence()` 固定返回 `false`，不参与展开 |

## 约束与限制

- `WKST` 等上表没有列出的键在解析时被忽略。`FREQ` 不是四种频率之一，或字符串为空时，重复频率是 `NORULE`。
- 排除日期保存在 `exdate` 列，按逗号分隔。
- 拼装和解析在 ArkTS 侧与 CJ 侧各有一份实现，内容一致。
