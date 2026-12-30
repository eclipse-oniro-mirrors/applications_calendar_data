# 实例的展开与查询

带重复规则的日程也只生成一条实例，见 [rrule.md](rrule.md)。

## 解决的问题

按时间范围查日程时，需要先知道每条日程在时间轴上的起止位置。实例把 `Events` 表的日程换算成 `Instances` 表的记录，查询时两张表关联。

## 原理

### 生成时机

| 触发点 | 行为 |
| -- | -- |
| 日程插入成功 | 为这条日程生成实例，并发送 `Instances` 表的变更通知 |
| 日程更新成功，且更新数据含有 `dtstart`、`dtend`、`duration`、`eventTimezone`、`rrule`、`rdate`、`exrule`、`exdate` 之一 | 删除这条日程的实例后重新生成 |
| 查询 `Instances` 且带有效的时间范围 | 查询前先展开请求范围内全部日程的实例 |
| 重算提醒 | 先展开提醒时间窗内的实例，见 [alerts.md](alerts.md) |

- 单条日程的展开只在已展开范围内进行，日程与已展开范围没有交集时不生成实例。
- 全量展开只按 `dtstart` 筛选日程。开始时间不在范围内、但持续时间跨越范围的日程不会生成实例。

### 已展开范围

- 已展开范围是一对时间值，表示这个范围内日程的实例已经生成。
- 范围保存在 `CalendarMetaData` 表中。
- 进程第一次读取时把范围加载到缓存，之后以缓存为准。更新时先改缓存，再异步写回数据库。
- 请求的范围落在已展开范围内时不再展开，超出时只补展开超出的部分。

### 实例查询

- 查询条件不使用调用方传入的条件对象，全部来自 URI 的查询串。
- 查询串的参数是 `begin`、`end`（时间范围），`searchText`（关键字），`orderByAsc`、`orderByDesc`（排序列）。
- `searchText` 非空，或 `begin`、`end` 有效，两者满足其一才是有效查询，否则向调用方回调参数错误。时间范围有效的要求是 `end` 不小于 0 且 `begin` 小于 `end`。
- 查询时 `Instances` 与 `Events` 按实例的 `event_id` 等于日程的 `_id` 关联，只返回与时间范围重叠的记录。带 `searchText` 时，还要求 `title`、`description`、`eventLocation` 任一包含关键字。低权限查询只返回调用方自己创建的实例。

## 使用方式

| 项目 | 说明 |
| -- | -- |
| 接入条件 | 通过 DataShare 访问 `Instances` 表，表路径是 `Instances` |
| 查询条件 | 全部来自 URI 的查询串：`begin`、`end` 指定时间范围，`searchText` 指定关键字，`orderByAsc`、`orderByDesc` 指定排序 |
| 生成实例 | 调用方不需要操作，插入或更新日程后由本仓生成 |

按时间范围查询实例示例（示意代码）：

```ts
// 条件写在查询串里，传入的条件对象不参与查询
const uri = 'datashare:///calendardata/Instances?begin=1700000000000&end=1700086400000';
const helper = dataShare.createDataHelper(context, uri);
const resultSet = await helper.query(predicates, ['event_id', 'begin', 'end']);
```

## 代码关联

| 代码 | 作用 |
| -- | -- |
| `InstancesProcessor` | 实例的生成、展开和查询 |
| `CalendarMetaData` 表 | 保存已展开的范围 |

## 约束与限制

- `Instances` 表只允许查询，对它做插入、更新、删除都会被拒绝。
- 已展开范围读取失败时保持为初始值，下次读取时再从数据库加载。
