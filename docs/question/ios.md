---
sidebar_position: 3
title: Apple 常见问题
---

### 1. App 一开始禁止了 `IDFA` 权限，后续允许了 `IDFA` 权限，数据会有什么变化？

A：对于`IDFA`，App生命周期内，`IDFA` 只会获取一次，就算后续 IDFA 权限打开了，也不会再获取，可以在下一次 App 启动后生效。对于 设备标识，仅且在 App 第一次启动时生成，后续不再改变，优先级为 `IDFA`> `IDFV` > 随机字符串，如果 `IDFA` 无法获取，则会使用`IDFV` 且不再变动，会存入`Keychain`，卸载也无法修改。如果要设备标识 和 `IDFA` 绑定，则需要在用户同意 `IDFA`权限之后进行第一次SDK初始化操作。

### 2. 延迟初始化之后，发现丢掉了部分事件，为什么？
**A：** 对于SDK初始化之前，或者开启数据采集之前发生的事件，一概丢弃。

### 3. 集成SDK后，为什么接收不到数据？
**A：**
* dataCollectionServerHost、accountId 、dataSourceId 配置错误
* 服务端网络环境是否可访问

### 4. SDK如何支持合规，以及GDPR（欧盟《一般数据保护条例》）？
**A：** 参考[Apple SDK合规说明](/knowledge/compliance/iosCompliance)

