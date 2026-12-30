# 编码铁律

1. 新增可以通过 DataShare 访问的表时，要同时登记 `CalendarDataHelper` 的建表语句、`CalendarUriHelper` 的表路径映射和 `datastructure` 的列名常量。

   ```ts
   // ❌ 只写了建表语句，外部应用通过表路径找不到这张表，代码里也没有统一的列名
   const CREATE_EXAMPLE = 'CREATE TABLE IF NOT EXISTS Example (_id INTEGER PRIMARY KEY, name TEXT)';

   // ✅ 建表语句、表路径、列名常量三处同时登记
   const CREATE_EXAMPLE = 'CREATE TABLE IF NOT EXISTS Example (_id INTEGER PRIMARY KEY, name TEXT)';
   const EXAMPLE_PATH: string = 'Example';
   export class ExampleColumns {
     static readonly ID: string = '_id';
     static readonly NAME: string = 'name';
   }
   ```

2. 低权限的数据操作要使用 `DatabaseProcessorHelper` 中的处理函数，使低权限调用方只能操作自己创建的数据。

   ```ts
   // ❌ 低权限请求里自己拼查询条件，没有限定「只能查调用方自己创建的数据」
   const predicates = new dataSharePredicates.DataSharePredicates();
   predicates.equalTo('title', keyword);

   // ✅ 伪代码：条件交给 DatabaseProcessorHelper 中的处理函数生成，由它加上调用方的数据范围
   const predicates = DatabaseProcessorHelper中与查询对应的处理函数(调用方标识, 原始条件);
   ```

3. 不要直接对 `Instances` 表做插入、更新、删除，实例通过 `InstancesProcessor` 提供的展开方法维护。

   ```ts
   // ❌ 直接写 Instances 表，实例与日程不一致后无法自动纠正
   await store.executeSql('INSERT INTO Instances (event_id, begin, end) VALUES (?, ?, ?)', args);

   // ✅ 伪代码：调用 InstancesProcessor 提供的展开方法，由它生成实例
   await InstancesProcessor中与展开对应的方法(日程标识, 时间范围);
   ```

4. Calendar API 的 napi 方法通过 `NapiQueue::AsyncWork` 执行，参数校验使用校验宏。

   ```cpp
   // ❌ 在 JS 线程里直接做数据访问，阻塞界面线程
   static napi_value AddEvent(napi_env env, napi_callback_info info)
   {
       InsertEvent(env);  // 耗时操作直接执行
       return nullptr;
   }

   // ✅ 通过 NapiQueue::AsyncWork 切到工作线程，返回值用校验宏检查
   static napi_value AddEvent(napi_env env, napi_callback_info info)
   {
       return NapiQueue::AsyncWork(env, info, [](napi_env env, napi_value *argv, size_t argc) {
           Event event;
           napi_status status = NapiUtil::GetValue(env, argv[0], event);
           CHECK_RETURN((status == napi_ok), "invalid event", status);
           // 在工作线程里完成数据访问
       });
   }
   ```

5. C++ 侧日志里的参数要标注 `{public}` 或 `{private}`。

   ```cpp
   // ❌ 参数没有标注，日志里看不到内容，也无法区分公开和私有信息
   LOG_INFO("AddEvent id=%d title=%s", id, title.c_str());

   // ✅ 公开参数标 {public}，涉及用户内容的参数标 {private}
   LOG_INFO("AddEvent id=%{public}d", id);
   LOG_DEBUG("AddEvent title=%{private}s", title.c_str());
   ```

6. 新增需要对外导出的符号时，要修改对应的版本脚本：ArkTS 侧的共享库对应 `calendarmanager/libcalendarmanager.map`，CJ 侧的共享库对应 `calendarmanager/cj/libcj_calendar_manager_ffi.map`。

   ```
   # ❌ 新增了对外函数但没有登记，调用方在共享库里找不到这个符号
   # 版本脚本保持不变

   # ✅ 在对应共享库的版本脚本的 global 段登记后再对外提供
   # ArkTS 侧改 libcalendarmanager.map，CJ 侧改 libcj_calendar_manager_ffi.map
   {
     global:
       existing_exported_symbol;
       new_exported_symbol;
     local:
       *;
   };
   ```

7. 打点模块（`calendarmanager/native/src/report_hievent_manager.cpp`）里，修改上报线程的运行状态或停止标志时，要一直持有 `m_threadControlMutex`，不要先解锁、通知条件变量、再重新加锁。

   ```cpp
   // ❌ 解锁和重新加锁之间没有保护，其余线程可以在这段时间里改掉运行状态
   controlLock.unlock();
   reportCv.notify_one();
   controlLock.lock();

   // ✅ 修改运行状态的全过程都持有锁，通知条件变量不需要先解锁
   m_stopReporting.store(false);
   reportCv.notify_one();
   ```

以上示例均为示意代码，用于说明规则，不是仓库中的现有代码。
