# MoreDollRelics 0.9.1-beta

## [0.9.1-beta] - 2026-12-19

### Fixed

- 修复加载本模组时第二幕「药水快递员」事件异常及在「假商人」事件中投掷「污浊药水」崩溃的问题（改为挂钩 `Hook.ModifyNextEvent`，不再误挂钩 `EventSynchronizer.GetLocalEvent` / `GetEventForPlayer`）。
- 修正第二幕问号房玩偶室概率计算的去重键并补充 `VisitedEventIds` 判断，避免在同一房间内重复累加佛珠手链层数或重复掷骰。

### Removed

- 移除重复且同样误挂钩 `EventSynchronizer` 的 `JuzuBraceletDollRoomBuffPatch`，佛珠手链第二幕玩偶室概率加成统一由 `DollRoomSpawnPatch` 处理。
