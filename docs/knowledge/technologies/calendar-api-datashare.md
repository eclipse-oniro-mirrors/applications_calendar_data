# Calendar API 访问日历数据

Calendar API 自身不保存日历数据，读写都经 DataShareHelper 跨进程交给日历数据提供方完成。数据提供方处理请求的方式见 [datashare.md](datashare.md)。

## 解决的问题

调用方有高、低两种权限，能访问的数据范围不同。Calendar API 把全部数据访问收口到一个管理类，由它完成权限判定、DataShareHelper 的创建和销毁、错误码转换。

## 原理

### URI

| 种类 | URI | 用途 |
| -- | -- | -- |
| 表 URI | `datashare:///calendardata/<表名>` | 具体的增删改查 |
| 权限 URI，高权限 | `datashare:///calendardata_whole` | 创建高权限的 DataShareHelper |
| 权限 URI，低权限 | `datashare:///calendardata` | 创建低权限的 DataShareHelper |

- 权限 URI 在创建 DataShareHelper 时传入，决定这个 helper 的数据范围。管理类缓存高、低权限两个 helper。
- 表 URI 后面带查询串 `bundleName=<包名>&tokenId=<tokenId>`。包名和 tokenId 在 `Calendar`、`CalendarManager` 对象构造时确定，之后不变。

### 每次操作前的权限校验

1. 读操作检查 `ohos.permission.READ_WHOLE_CALENDAR`，写操作检查 `ohos.permission.WRITE_WHOLE_CALENDAR`。
2. 用调用方的 tokenId 校验。通过时用高权限 helper，不通过时用低权限 helper，不拒绝调用。
3. 这一层不检查低权限的读、写权限。只有查询是读操作，其余接口都按写操作校验。

### 查询日程的过滤条件

`EventFilter` 的三个静态方法各生成一组作用于 `Events` 表的查询条件，交给 `Calendar.getEvents` 使用。CJ 侧的对应接口是 `FfiOHOSEventFilterFilterById`、`FfiOHOSEventFilterFilterByTime`、`FfiOHOSEventFilterFilterByTitle`。

| 方法 | 生成的查询条件 |
| -- | -- |
| `filterById(ids)` | `_id` 等于数组中任一 id |
| `filterByTime(start, end)` | `dtstart` 和 `dtend` 都在 `start` 到 `end` 之间，与范围只有部分重叠的日程不会被查出 |
| `filterByTitle(title)` | `title` 包含传入的字符串，不对 `%`、`_` 做转义 |

- 查询日程时总是追加所属日历的条件。
- `queryEventInstances` 不接收 `EventFilter`，直接接收起止时间和日程 id 数组。

## 使用方式

这一层由 Calendar API 内部使用，应用不直接调用，应用只需调用 [Calendar API 的对外接口](calendar-api-overview.md)。

| 项目 | 说明 |
| -- | -- |
| 创建 DataShareHelper | 高权限用 `datashare:///calendardata_whole`，低权限用 `datashare:///calendardata` |
| 访问某张表 | 表 URI `datashare:///calendardata/<表名>`，后面带查询串 `bundleName=<包名>&tokenId=<tokenId>` |
| 查询日程 | 用 `EventFilter` 生成查询条件，交给 `Calendar.getEvents` |

访问日程表的表 URI 示例：

```ts
const uri = 'datashare:///calendardata/Events?bundleName=com.example.app&tokenId=1';
```

## 代码关联

| 代码 | 作用 |
| -- | -- |
| `DataShareHelperManager` | ArkTS 侧：权限判定、DataShareHelper 的创建和缓存、错误码转换 |
| `CJDataShareHelperManager` | CJ 侧的同类管理类 |
| `EventFilter` | 生成查询日程的条件 |

## 约束与限制

- 不能把多个 `EventFilter` 的查询条件合并。
- DataShare 返回的错误会转换成 Calendar API 的错误码：取不到上下文是 201，增删改失败是 23900004，更新时日程没有 `id` 或影响了 0 行是 23900001，`eventKeys` 含无法识别的属性名是 401。
