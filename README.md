# OpenHarmony Contributions

2023-10 至 2025-05 期间向 OpenHarmony 社区（Gitee 上游）提交并被合并的 **44 个 Pull Request** 代码存档。

## 这里是什么

本仓库按**原始时间线**完整重放了这 44 个 PR 的提交序列：

- 每个提交均为**真实代码 diff**（从 Gitee 官方 `format-patch` 导出，基于上游 pre-image 三方重放）
- 所有提交保留**原始作者与原始提交时间**，提交说明尾部 `Original: <sha>` 可与 Gitee 原始 commit 一一对应
- PR 内协作者的提交也一并重放以保证 diff 可应用（作者信息原样保留）
- 个别因上下文冲突无法独立重放的提交，以完整补丁形式归档在 `patches/` 目录

涉及折叠屏适配、电源管理、PIP（画中画）SDK、窗口生命周期等系统级开发。

## 44 个已合并 PR 一览

| 日期 | 仓库 | PR | 标题 |
|---|---|---|---|
| 2025-05-29 | interface_sdk-js | [#21204](https://gitee.com/openharmony/interface_sdk-js/pulls/21204) | add pip ani |
| 2025-05-12 | xts_acts_arkts1.2 | [#139](https://gitee.com/chris1766/xts_acts_arkts1.2/pulls/139) | add pip ani xts |
| 2025-05-07 | interface_sdk-js | [#20175](https://gitee.com/openharmony/interface_sdk-js/pulls/20175) | add pip ani |
| 2025-05-07 | window_window_manager | [#14142](https://gitee.com/openharmony/window_window_manager/pulls/14142) | add pip ani |
| 2024-07-15 | window_window_manager | [#7442](https://gitee.com/openharmony/window_window_manager/pulls/7442) | support vma cache |
| 2024-05-17 | window_window_manager | [#6353](https://gitee.com/openharmony/window_window_manager/pulls/6353) | 修复重启后亮度调节失效 |
| 2024-04-30 | window_window_manager | [#6081](https://gitee.com/openharmony/window_window_manager/pulls/6081) | 修改lem上下电逻辑 |
| 2024-04-29 | window_window_manager | [#6048](https://gitee.com/openharmony/window_window_manager/pulls/6048) | 开合上下电修改为使用电源上下电并屏蔽通知锁屏 |
| 2024-04-15 | window_window_manager | [#5716](https://gitee.com/openharmony/window_window_manager/pulls/5716) | 补dt用例 |
| 2024-04-07 | window_window_manager | [#5588](https://gitee.com/openharmony/window_window_manager/pulls/5588) | 取消防重复机制 |
| 2024-04-05 | window_window_manager | [#5571](https://gitee.com/openharmony/window_window_manager/pulls/5571) | sensor宏隔离 |
| 2024-04-02 | window_window_manager | [#5551](https://gitee.com/openharmony/window_window_manager/pulls/5551) | 回退保障手机性能 |
| 2024-04-01 | window_window_manager | [#5524](https://gitee.com/openharmony/window_window_manager/pulls/5524) | 灭屏去注册posture，亮屏重新注册posture |
| 2024-02-02 | window_window_manager | [#4987](https://gitee.com/openharmony/window_window_manager/pulls/4987) | 整改foladstatus判断逻辑，增加trace日志 |
| 2024-01-23 | window_window_manager | [#4819](https://gitee.com/openharmony/window_window_manager/pulls/4819) | 修改OnNotifyScreenLockEvent为异步 |
| 2024-01-21 | window_window_manager | [#4807](https://gitee.com/openharmony/window_window_manager/pulls/4807) | 预览器添加避让区域 |
| 2024-01-19 | window_window_manager | [#4800](https://gitee.com/openharmony/window_window_manager/pulls/4800) | 增加开机posture上报通道未打开前的错误判断 |
| 2024-01-19 | window_window_manager | [#4798](https://gitee.com/openharmony/window_window_manager/pulls/4798) | 折叠开合测维日志整改 |
| 2024-01-10 | window_window_manager | [#4711](https://gitee.com/openharmony/window_window_manager/pulls/4711) | UnRegisterDisplayListenerWithType补充类型 |
| 2024-01-09 | window_window_manager | [#4703](https://gitee.com/openharmony/window_window_manager/pulls/4703) | 修复ets侧foldstatus枚举类型不可用 |
| 2024-01-08 | window_window_manager | [#4696](https://gitee.com/openharmony/window_window_manager/pulls/4696) | displayInfoMutex_锁与wakeupdevices冲突 |
| 2024-01-06 | window_window_manager | [#4677](https://gitee.com/openharmony/window_window_manager/pulls/4677) | 新增折叠屏大小角度切屏 |
| 2024-01-05 | window_window_manager | [#4659](https://gitee.com/openharmony/window_window_manager/pulls/4659) | 修复折叠开合15s后熄屏 |
| 2024-01-05 | window_window_manager | [#4653](https://gitee.com/openharmony/window_window_manager/pulls/4653) | 折叠态开机外屏logo清不掉 |
| 2024-01-03 | window_window_manager | [#4630](https://gitee.com/openharmony/window_window_manager/pulls/4630) | 修改开机下电为假下电 |
| 2023-12-30 | window_window_manager | [#4619](https://gitee.com/openharmony/window_window_manager/pulls/4619) | 修复aod场景折叠内屏不下电 |
| 2023-12-27 | window_window_manager | [#4595](https://gitee.com/openharmony/window_window_manager/pulls/4595) | add inner sdk of the display in scenebord |
| 2023-12-20 | window_window_manager | [#4523](https://gitee.com/openharmony/window_window_manager/pulls/4523) | 修复灭屏折叠数据误统计导致亮屏折叠完成时延值偏大 |
| 2023-12-19 | interface_sdk-js | [#8378](https://gitee.com/openharmony/interface_sdk-js/pulls/8378) | 新增setFoldStatusLocked对外接口 |
| 2023-12-15 | window_window_manager | [#4456](https://gitee.com/openharmony/window_window_manager/pulls/4456) | 修复折叠态aod场景展开亮屏慢 |
| 2023-12-05 | window_window_manager | [#4332](https://gitee.com/openharmony/window_window_manager/pulls/4332) | 适配元能力新接口，注册监听，调试模式屏蔽检测 |
| 2023-12-04 | arkui_ace_engine | [#23005](https://gitee.com/openharmony/arkui_ace_engine/pulls/23005) | 适配元能力新接口，注册监听，调试模式屏蔽检测 |
| 2023-12-02 | window_window_manager | [#4318](https://gitee.com/openharmony/window_window_manager/pulls/4318) | 增加mission/session接口tdd用例 |
| 2023-12-02 | window_window_manager | [#4317](https://gitee.com/openharmony/window_window_manager/pulls/4317) | 修复折叠态息屏后展开亮屏 |
| 2023-12-02 | window_window_manager | [#4309](https://gitee.com/openharmony/window_window_manager/pulls/4309) | SetVirtualMirrorScreenBufferRotation旧接口删除 |
| 2023-11-30 | window_window_manager | [#4283](https://gitee.com/openharmony/window_window_manager/pulls/4283) | 折叠态获取避让区域 |
| 2023-11-30 | window_window_manager | [#4279](https://gitee.com/openharmony/window_window_manager/pulls/4279) | 修复折叠屏七八十度不切屏 |
| 2023-11-27 | window_window_manager | [#4231](https://gitee.com/openharmony/window_window_manager/pulls/4231) | SetVirtualMirrorScreenBufferRotation接口更名为SetVirtualMirrorScreenCanvasRotation |
| 2023-11-20 | window_window_manager | [#4133](https://gitee.com/openharmony/window_window_manager/pulls/4133) | 修复避让区域数值错误 |
| 2023-11-20 | window_window_manager | [#4129](https://gitee.com/openharmony/window_window_manager/pulls/4129) | missionManager接口对接 |
| 2023-11-16 | window_window_manager | [#4091](https://gitee.com/openharmony/window_window_manager/pulls/4091) | 折叠屏API接口折叠屏避让区域获取不到 |
| 2023-11-01 | window_window_manager | [#3983](https://gitee.com/openharmony/window_window_manager/pulls/3983) | ide_previewer display三个接口 |
| 2023-10-30 | window_window_manager | [#3952](https://gitee.com/openharmony/window_window_manager/pulls/3952) | 修复展开态重启后，滑动外屏，内屏桌面有概率也会动的bug |
| 2023-10-23 | window_window_manager | [#3914](https://gitee.com/openharmony/window_window_manager/pulls/3914) | 修复从开机动画到桌面会闪一次的bug |

> 分支历史即原始工作时间线；每条 PR 的改动文件与 diff 内容见对应 commit。
