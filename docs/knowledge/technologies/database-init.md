# 数据库的打开与初始化

数据库由 DataShare 入口触发打开，见 [datashare.md](datashare.md)。

## 解决的问题

数据保存在应用内部的关系型数据库里，使用前要建好表和触发器，并保证默认日历存在。

## 原理

- 数据库在第一次收到请求时打开，之后复用已有的连接。
- 打开数据库的配置只有文件名和安全级别，没有版本号。表结构靠每次打开时重新执行建表语句来补齐，建表语句都带 `IF NOT EXISTS`。
- 表之间没有外键，关联数据的清理由触发器完成，应用代码不做级联删除。

### 触发器

| 触发器 | 触发时机 | 作用 |
| -- | -- | -- |
| `events_cleanup_delete` | 删除日程 | 删除 `Instances`、`Reminders`、`CalendarAlerts` 中与这条日程关联的记录 |
| `calendar_cleanup` | 删除日历 | 删除这个日历下的全部日程 |

### 默认日历

- 数据库打开后插入默认日历，它的 `account_name` 是 `phone`，`account_type` 是 `local`。默认日历已存在时不再插入。
- 默认日历不能被删除。低权限调用方查询日历时能查到默认日历，见 [datashare.md](datashare.md)。

## 使用方式

- 初始化不需要手动触发：入口收到第一次请求时打开数据库并完成初始化，之后复用连接。
- 新增表时，在 `CalendarDataHelper` 中登记建表语句，语句带 `IF NOT EXISTS`，见[编码铁律](../coding-standards.md)第 1 条。
- 新增触发器时，在 `CalendarDataHelper` 中登记创建语句。创建语句不带 `IF NOT EXISTS`，名字重复时创建失败，只记录日志。

新增表的建表语句示例（示意代码）：

```ts
// 语句带 IF NOT EXISTS，每次打开数据库时都会重新执行
const CREATE_EXAMPLE_TABLE = `CREATE TABLE IF NOT EXISTS Example (
  _id INTEGER PRIMARY KEY,
  name TEXT
) `;
```

## 代码关联

| 代码 | 作用 |
| -- | -- |
| `CalendarDataHelper`，在 `datamanager/src/main/ets/utils/` | 建表语句、触发器、默认日历的插入 |
| `entry` 模块的 `DataShareExtAbility` | 在收到第一次请求时触发数据库打开 |

## 约束与限制

- 触发器的创建语句不带 `IF NOT EXISTS`，创建出错时只记录日志。
- 打开数据库依赖扩展能力创建时写入的上下文，没有这个上下文时数据库无法打开。
- 默认日历插入失败不影响初始化结果。
