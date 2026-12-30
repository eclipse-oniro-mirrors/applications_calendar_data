# DataShare 访问入口

外部应用经 DataShare 读写本应用的数据库。请求按表名分派给处理器，处理器在写入成功后通知提醒模块重算，见 [alerts.md](alerts.md)。数据库的打开见 [database-init.md](database-init.md)。

## 解决的问题

数据库在应用内部打开，外部应用不能直接读写。DataShare 扩展能力对外提供插入、批量插入、更新、删除、查询五种操作，并限定低权限调用方的数据范围。

## 核心概念与术语

| 术语 | 含义 |
| -- | -- |
| 表 URI | 外部应用访问一张表时使用的地址 |
| 表路径 | 表 URI 中用来确定表名的那一段路径 |
| 处理器 | 按表名处理增删改查的对象 |
| 高、低权限 | 两种数据范围，见[术语表](../glossary.md) |

## 原理

### URI 格式

- 表 URI 的格式是 `datashare:///calendardata/<表路径>`，后面可以带查询串。
- 表路径是前缀之后、查询串之前的路径段，用来映射到表名。能识别的表路径共 15 个。
- 查询串带 `bundleName` 和 `tokenId` 两个参数，标识调用方。
- 入口模块登记的 URI 是 `datashare://calendardata`，与前缀的斜杠数量不同。

### 处理链

1. 入口确认数据库已经初始化。
2. 代理对象按入口传入的权限常量区分高、低权限。
3. 被代理对象按 URI 取表名，从工厂取处理器并调用，结果经回调返回调用方。

### 高、低权限

- 区分的依据是入口传入的权限常量。本仓入口的五个处理方法只传低权限常量，高权限分支不被调用。
- 调用方的权限由 DataShare 框架校验。
- 低权限调用方只能操作自己创建的数据，查询、更新、删除都只作用于自己创建的记录。查询日历时还能查到默认日历。

## 使用方式

| 项目 | 说明 |
| -- | -- |
| 接入条件 | 调用方持有对应的读写权限，由 DataShare 框架校验 |
| 访问入口 | 表 URI `datashare:///calendardata/<表路径>`，六张核心表的表路径与表名相同 |
| 查询串 | 带 `bundleName` 和 `tokenId` 两个参数 |
| 支持的操作 | 插入、批量插入、更新、删除、查询 |

查询日程表示例（示意代码）：

```ts
const uri = 'datashare:///calendardata/Events?bundleName=com.example.app&tokenId=1';
const helper = dataShare.createDataHelper(context, uri);
const resultSet = await helper.query(predicates, ['_id', 'title']);
```

## 代码关联

| 代码 | 作用 |
| -- | -- |
| `entry` 模块的 `DataShareExtAbility` | 接收请求，确认数据库已经初始化 |
| `dataprovider` 模块的 `DataShareAbilityAuthenticateProxy`、`DataShareAbilityDelegate` | 区分高、低权限，按表名分派请求 |
| 下表中的处理器 | 各表的增删改查 |

| 表名 | 处理器 |
| -- | -- |
| `Calendars` | `CalendarsProcessor` |
| `Events` | `EventsProcessor` |
| `Instances` | `InstancesProcessor` |
| `Reminders` | `RemindersProcessor` |
| `CalendarAlerts` | `AlertsProcessor` |
| 其余表名，包括无法识别的表名 | `DefaultProcessor` |

## 约束与限制

- 默认日历不能被删除。
- `Instances` 表只允许查询，单条插入、更新、删除都会被拒绝。
- 批量插入一律使用默认处理器。批量插入 `Events` 时不检查所属日历，也不生成实例。
- 单条插入日程、提醒设置、日程提醒记录前，先检查所属的日历或日程，不通过时数据不写入。
- 写入成功后发送该表的数据变更通知，见 [alerts.md](alerts.md)。
