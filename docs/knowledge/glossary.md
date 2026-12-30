# 术语表

| 词条 | 说明 |
| -- | -- |
| 日历存储应用 | OpenHarmony 中预置的日历存储应用（包名 `com.ohos.calendardata`），负责日程数据的存储和管理，数据保存在关系型数据库 `calendardata.db` 中。 |
| Calendar API | 为应用提供免 SQL 的对象化读写日历数据能力的接口层，实现在 `calendarmanager/` 目录，ArkTS 侧通过模块名 `calendarManager` 使用，CJ 侧通过 FFI 函数使用。 |
| CJ | Calendar API 的一套接口形态，以 FFI 函数对外提供，代码在 `calendarmanager/cj` 目录，编出共享库 `cj_calendar_manager_ffi`。文档中的「CJ 侧」指使用这套 FFI 函数的调用方和对应实现。 |
| 打点 | Calendar API 在接口被调用时上报调用行为的数据，用来统计接口的调用情况。ArkTS 侧在 napi 层记录每次调用的耗时，由 `calendarmanager/native/src/report_hievent_manager.cpp` 通过系统的 HiAppEvent 上报；CJ 侧没有打点。 |
| DataShare | 系统提供的跨进程数据访问方式。本仓注册 DataShare 扩展能力作为提供方，外部应用通过 URI 访问本仓数据库中的表，见 [datashare.md](technologies/datashare.md)。 |
| 日历 | 日程所属的账户，存储在 `Calendars` 表，每条日程通过 `calendar_id` 关联一个日历，数据库初始化时会插入一条本地默认日历。 |
| 日程 | 日历中的一条日程记录，存储在 `Events` 表，可按标题、描述、地点搜索。 |
| 实例 | 日程在时间轴上的一次出现，存储在 `Instances` 表，由本仓在日程插入、更新和查询时生成，不接受外部的单条写入。 |
| 提醒 | 日程的提醒设置，存储在 `Reminders` 表，记录提前的分钟数和提醒方式。 |
| 日程提醒 | 提醒到点时的状态记录，存储在 `CalendarAlerts` 表，由系统常驻的提醒代理读取并按时发送提醒通知。 |
| 参与者 | 日程的参与人，存储在 `Attendees` 表，通过 `event_id` 关联日程。 |
| 高权限与低权限 | DataShare 访问的两种权限级别，高权限对应 `READ_WHOLE_CALENDAR`、`WRITE_WHOLE_CALENDAR`，低权限对应 `READ_CALENDAR`、`WRITE_CALENDAR`。 |
| DataShare 访问入口 | entry 模块注册的 DataShare 扩展能力 `DataShareExtAbility`，外部应用通过 URI 前缀 `datashare:///calendardata` 加表路径访问对应的表。 |
| 重复规则 | 保存在 `Events.rrule` 列的重复规则字符串，由 Calendar API 按 `FREQ=DAILY`、`FREQ=WEEKLY`、`FREQ=MONTHLY`、`FREQ=YEARLY` 拼装。 |
| 公共事件 | 本仓对外发出的事件：数据增删改成功后发出 `calendardata.DATA_CHANGED`。 |
