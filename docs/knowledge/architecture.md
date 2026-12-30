# 架构设计及约束

## 逻辑架构

hvigor 工程里，`entry` 依赖 `dataprovider` 和 `datamanager`，`dataprovider` 依赖 `datamanager`，`datamanager` 依赖 `datastructure` 和 `rrule`。`entry`、`dataprovider`、`datamanager`、`rrule` 都依赖 `common`。`datastructure` 和 `common` 不依赖其余模块，`rrule` 只依赖 `common`。`calendarmanager` 由 GN 单独构建，不在 hvigor 工程里，它的结构见下文「Calendar API 的架构」。

```plantuml
@startuml
package "entry（HAP）" {
  [DataShareExtAbility]
}
package "dataprovider（HAR）" {
  [DataShareAbilityAuthenticateProxy]
  [DataShareAbilityDelegate]
}
package "datamanager（HAR）" {
  [Processor]
  [CalendarDataHelper]
}
package "datastructure / rrule / common（HAR）" {
  [列常量、数据类、Parser]
  [RecurrenceSet]
}

[DataShareExtAbility] --> [DataShareAbilityAuthenticateProxy]
[DataShareAbilityAuthenticateProxy] --> [DataShareAbilityDelegate]
[DataShareAbilityDelegate] --> [Processor]
[Processor] --> [CalendarDataHelper]
[DataShareAbilityDelegate] ..> [列常量、数据类、Parser]
[Processor] ..> [列常量、数据类、Parser]
[Processor] ..> [RecurrenceSet]
@enduml
```

## Calendar API 的架构

Calendar API 的代码在 `calendarmanager/` 目录，编译成一个供 ArkTS 侧使用的共享库和一个供 CJ 侧使用的共享库。共享库和接口中转层 `editor.js` 都加载到使用 Calendar API 的应用进程里运行。Calendar API 自己不保存数据，通过 DataShare 跨进程访问日历存储应用 CalendarData。

ArkTS 侧和 CJ 侧各自有一套绑定代码和业务实现。两侧共用两类代码。一类是定义：数据结构（如 `Event`、`CalendarAccount`、`RecurrenceRule`）、枚举和错误码定义在 `calendarmanager/common/calendar_define.h`，日志宏定义在 `calendarmanager/common/calendar_log.h`。另一类是 `native` 目录下的环境判断和过滤器实现（`calendar_env.cpp`、`event_filter.cpp`），CJ 侧构建时一并编译。两侧都通过 DataShareHelper 访问日历数据，自己不打开数据库。

```plantuml
@startuml
top to bottom direction
skinparam packageStyle rectangle

actor "三方应用（ArkTS）" as app_ts
actor "三方应用（CJ）" as app_cj

package "calendarmanager：加载到三方应用进程" {
  package "接口层" {
    [editor.js] as js
    [FFI 函数] as ffi
  }
  package "绑定层" {
    [napi 绑定：JS 对象与 Calendar API 数据结构互转] as napi
    [NapiQueue：切到工作线程执行] as queue
    [CJ 包装：CJ 结构体与 Calendar API 数据结构互转] as cj_wrap
  }
  package "业务层" {
    [native：业务逻辑，Calendar API 数据结构与 ValuesBucket、ResultSet 互转] as native
    [CJ 业务实现：业务逻辑，Calendar API 数据结构与 ValuesBucket、ResultSet 互转] as cj_native
  }
  package "数据访问层" {
    [DataShareHelperManager] as helper
    [CJDataShareHelperManager] as cj_helper
  }
}

package "CalendarData 进程" {
  [DataShareExtAbility] as entry
  database "数据库" as db
}

app_ts --> js
js --> napi
napi --> queue
queue --> native
native --> helper
app_cj --> ffi
ffi --> cj_wrap
cj_wrap --> cj_native
cj_native --> cj_helper
helper --> entry : DataShare 跨进程
cj_helper --> entry : DataShare 跨进程
entry --> db
@enduml
```

| 层 | ArkTS 侧 | CJ 侧 |
| -- | -- | -- |
| 接口层 | `editor.js` | FFI 函数 |
| 绑定层 | napi 绑定：`CalendarManagerNapi`、`CalendarNapi`、`EventFilterNapi`；`NapiQueue` 负责切到工作线程 | CJ 包装：`CJCalendarManager`、`CJCalendar`、`CJEventFilter` |
| 业务层 | native：`CalendarManager`、`Calendar`、`EventFilter` | CJ 业务实现：`CJNativeCalendarManager`、`CJNativeCalendar` |
| 数据访问层 | `DataShareHelperManager` | `CJDataShareHelperManager` |

## 外部调用 Calendar API 的时序

以三方应用通过 ArkTS 侧新增一条日程为例。ArkTS 侧的接口是异步的：参数在 JS 线程解析，数据访问在工作线程执行，结果再回到 JS 线程。调用方传入回调时调用回调，否则返回 Promise。

```plantuml
@startuml
participant "三方应用（ArkTS）" as app
participant "editor.js" as js
participant "napi 绑定层" as napi
participant "工作线程" as worker
participant "native 业务层" as native
participant "DataShareHelperManager" as helper
participant "DataShare 框架" as ds
participant "CalendarData" as provider

autonumber
app -> js : addEvent(event, callback)
js -> napi : Calendar 的 addEvent
napi -> napi : 解析参数并校验类型
napi -> worker : 通过 NapiQueue 提交任务
activate worker
worker -> native : Calendar::AddEvent(event)
native -> helper : 插入日程
helper -> helper : 校验调用方权限
helper -> helper : 按权限选择 URI
helper -> ds : DataShareHelper 的插入操作
ds -> provider : DataShare 跨进程请求
provider --> ds : 处理结果
ds --> helper : 处理结果
helper --> native : 结果或错误码
native --> worker : 结果或错误码
deactivate worker
worker --> napi : 回到 JS 线程并转换结果
alt 传入了回调
  napi --> app : callback(错误, 日程 id)
else 没有传入回调
  napi --> app : 返回 Promise，成功时 resolve，失败时 reject
end
@enduml
```

## 模块职责

本仓的模块分两种构建方式：`entry`、`dataprovider`、`datamanager`、`datastructure`、`rrule`、`common` 是 hvigor 工程的模块，`calendarmanager` 由 GN 构建。

| 模块 | 类型 | 职责 |
| -- | -- | -- |
| entry | HAP | 注册 DataShare 扩展能力 `DataShareExtAbility`，收到数据请求时按需初始化数据库。 |
| dataprovider | HAR | 按传入的权限常量区分高、低权限，按 URI 取表名并分派给对应的 Processor。 |
| datamanager | HAR | 建库建表，按表处理增删改查，发送变更通知，定义错误码。 |
| datastructure | HAR | 定义各表的列名常量、数据类和读取查询结果的 Parser。 |
| rrule | HAR | 重复规则模块，`hasRecurrence()` 固定返回 `false`。 |
| common | HAR | 提供日志、全局上下文、公共事件发送、时间换算、URI 解析等工具。 |
| calendarmanager | 共享库 | Calendar API 的实现，`native` 放业务实现，`napi`、`cj` 放 ArkTS 和 CJ 的绑定代码，`common` 放数据结构、错误码和日志宏，`js` 放接口中转层 `editor.js`。 |

## 架构约束

- 外部数据访问只通过 DataShare 扩展能力 `DataShareExtAbility`，数据库只在本应用内部打开。
- 数据库没有版本号，每次打开都执行 `CREATE TABLE IF NOT EXISTS` 建表。
- `Instances` 表只允许查询，实例由 `InstancesProcessor` 在日程插入、更新和查询时生成。
- ArkTS 侧的共享库只导出 `calendarmanager/libcalendarmanager.map` 中登记的符号，CJ 侧的共享库只导出 `calendarmanager/cj/libcj_calendar_manager_ffi.map` 中登记的符号。新增导出符号时，要修改对应共享库的版本脚本。
