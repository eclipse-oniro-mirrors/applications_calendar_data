# Calendar API 分层与对外接口

Calendar API 为外部应用提供一套不写 SQL 的对象化接口，用来读写日历数据。数据访问方式见 [calendar-api-datashare.md](calendar-api-datashare.md)，各对象的字段见 [Calendar API 的日程对象 Event](../entities/calendar-kit-event.md) 和 [日历账户对象](../entities/calendar-kit-calendar-account.md)。

## 解决的问题

应用不直接写 SQL 就能增删改查日历和日程。接口有 ArkTS 和 CJ 两套绑定，最终都经 DataShareHelper 访问日历数据提供方。

## 原理

### 分层

| 层 | 职责 |
| -- | -- |
| common | 数据结构、错误码、`Result<T>` |
| native | 业务实现：拼装 DataShare 的条件和值、读写数据、对象转换 |
| napi | ArkTS 绑定：注册模块、解析参数、调度异步任务 |
| cj | CJ 绑定：FFI 函数，C 结构体与 native 对象互转。日历、日程、DataShareHelper 的管理另有一套实现，与 ArkTS 侧共用 common 和 native 中的过滤器、环境部分 |
| `editor.js` | 包装 napi 模块，对外导出 `getCalendarManager` 和各类名。由使用 Calendar API 的应用加载，只做接口的中转 |

### 调用形式

| 侧 | 调用方向 | 调用形式 |
| -- | -- | -- |
| ArkTS | 应用 → napi 层 → native 层 → `DataShareHelperManager` → 数据提供方 | 异步，回调或 Promise |
| CJ | 应用 → FFI 函数 → 包装类 → 实现类 → `CJDataShareHelperManager` → 数据提供方 | 同步返回 |

ArkTS 侧的每个异步方法分三段：在 JS 线程解析参数，在工作线程调用 native 层，回到 JS 线程交付结果。最后一个参数是函数时按回调形式处理，否则返回 Promise。成功时向回调传入 `undefined` 和数据，或 resolve 数据；失败时传入或 reject 一个带 `code` 和 `message` 的 `Error` 对象。

### 对外接口

| 类或模块 | 接口 |
| -- | -- |
| 模块 | `getCalendarManager` |
| `CalendarManager` | `createCalendar`、`deleteCalendar`、`getCalendar`、`getAllCalendars`、`editEvent` |
| `Calendar` | `addEvent`、`addEvents`、`deleteEvent`、`deleteEvents`、`updateEvent`、`updateEvents`、`getEvents`、`queryEventInstances`、`openEventEditPage`、`getConfig`、`setConfig`、`getAccount` |
| `EventFilter` | `filterById`、`filterByTime`、`filterByTitle` |
| 枚举 | `EventType`、`RecurrenceFrequency`、`AttendeeRole`、`AttendeeStatus`、`AttendeeType`、`CalendarType`、`ServiceType` |

- ArkTS 侧只有 `getConfig`、`getAccount` 和三个类的构造函数是同步的，其余方法都是异步的。CJ 侧的接口是 18 个以 `Ffi` 开头的同步 FFI 函数，除 `updateEvents`、`queryEventInstances`、`openEventEditPage` 外与 ArkTS 侧的方法对应，错误码经 `errcode` 出参带回。

### 两侧差异

| 项目 | ArkTS 侧 | CJ 侧 |
| -- | -- | -- |
| 接口范围 | 有 `updateEvents`、`queryEventInstances`、`openEventEditPage` | 没有这三个接口 |
| 错误码 | Calendar API 的错误码 | `CJ_OK` 0、`CJ_ERR_ILLEGAL_INSTANCE` -1、`CJ_ERR_OUT_OF_MEMORY` -2、`CJ_ERR_NULL_PTR` -3 |
| DataShare 权限判定 | 读、写操作分别校验读、写高权限 | 只校验读高权限 |
| 调用打点 | 有 | 没有 |
| 出参内存 | 不涉及 | 字符串和数组由调用方调用释放函数释放 |
| 创建日历 | 写入默认颜色 | 不写 `calendar_color` |

### 错误码

| 错误码 | 含义 |
| -- | -- |
| 201（`PERMISSION_FAILED`） | 权限校验失败 |
| 401（`PARAMETER_INVALID`） | 参数的数量或类型不正确 |
| 801（`DEVICE_NOT_SUPPORT`） | 设备不支持 |
| 23900001（`PARAMETER_VALUE_OUTRANGE`） | 参数值不正确 |
| 23900002（`PARAMETER_STRLEN_OUTRANGE`） | 字符串长度超出范围 |
| 23900003（`QUERY_RESULT_EMPTY`） | 未找到指定的账户 |
| 23900004（`INTERNAL_ERROR`） | 程序内部错误 |
| 23900005（`EDIT_NOT_SUPPORT`） | 对应的日程不能编辑 |

## 使用方式

| 侧 | 接入方式 | 调用形式 |
| -- | -- | -- |
| ArkTS | 通过模块名 `calendarManager` 取得 `getCalendarManager` | 异步，回调或 Promise |
| CJ | 调用以 `Ffi` 开头的 FFI 函数 | 同步返回，错误码经 `errcode` 出参带回 |

ArkTS 侧新增一条日程示例（示意代码）：

```ts
const manager = getCalendarManager(context);
const calendar = await manager.getCalendar();   // 不传参数时得到默认日历
await calendar.addEvent({
  type: EventType.NORMAL,
  startTime: 1700000000000,
  endTime: 1700003600000,
  title: '示例日程'
});
```

## 代码关联

| 目录或文件 | 内容 |
| -- | -- |
| `calendarmanager/js` | 接口中转层 `editor.js` |
| `calendarmanager/napi` | ArkTS 侧的绑定代码 |
| `calendarmanager/native` | ArkTS 侧的业务实现 |
| `calendarmanager/cj` | CJ 侧的绑定代码和业务实现 |
| `calendarmanager/common` | 数据结构、错误码、日志宏 |
| `calendarmanager/libcalendarmanager.map` | 登记导出符号的版本脚本 |

## 约束与限制

- Calendar API 在 ArkTS 侧有调用打点，CJ 侧没有。
- 传入的上下文不是 Stage 模型上下文时，之后的数据操作返回错误码 201。三个类的构造函数参数个数不符时抛出 JS 异常。
- 日程编辑页只对账户类型为 `local` 的日历、类型为普通日程的日程开放，其余返回错误码 23900005。
