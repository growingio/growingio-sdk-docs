---
sidebar_position: 7
title: A/B测试模块
---

:::info
**使用时注意模块版本需要与采集 SDK 版本保持一致**
:::

:::note
自 4.13.0 起：

- 分流请求将按当前登录用户身份（userId/userKey，加密后上传）进行分流；实验缓存按用户身份隔离，切换登录用户后不再复用之前用户的分流结果
- 关闭数据采集（`dataCollectionEnabled`）后，不再发起分流网络请求，已缓存的实验结果仍可使用

自 4.15.0 起：

- 开启强制登录模式（`forceLogin = true`）且本次启动尚未调用 `identify` 前，`fetchExperiment` 直接回调 `nil`（不读取缓存、不发起分流请求、不重试、不上报入组事件）；调用 `identify` 后使用设置的访问用户 ID 作为设备标识参与分流与缓存隔离
:::

--------

### 模块集成

1. 添加 **GrowingModule_ABTesting** Package

<ImageLoader path="img/ios/add_package_ab_testing" width='50%'/>

2. 在 AppDelegate.swift 中导入 `import GrowingModule_ABTesting`

### 模块配置

模块中提供了相关配置：

| 配置接口              | 参数类型     | 是否必填 | 默认值 | 说明                                                         |
| :-------------------- | :----------- | :------: | :----- | :----------------------------------------------------------- |
| `abTestingRequestInterval`       | `UInt` |    否    | `5`    | 单个实验 TTL 时长，超出 TTL 时获取对应实验则重新请求；单位分钟 |
| `abTestingServerHost` | `String`   |    否     | `https://ab.growingio.com`  | 设置AB分流服务请求地址，SaaS取默认值            |
| `abTestingRequestTimeout`       | `TimeInterval` |    否    | `5`    | ABTesting 获取实验配置的请求超时时间；单位秒 |

```swift
let config = AutotrackConfig(accountId: "YourAccountId")
config?.dataCollectionServerHost = "YourServerHost"
config?.dataSourceId = "YourDatasourceId"
config?.urlScheme = "YourURLScheme"

// ABTesting 配置地址
config?.abTestingServerHost = "YourABTestingServerHost"
// 单个实验 TTL 时长
config?.abTestingRequestInterval = 5
// 获取实验配置的请求超时时间
let networkConfig = NetworkConfig()
networkConfig.abTestingRequestTimeout = 2.0
config?.networkConfig = networkConfig

Autotracker.start(config!, launchOptions: launchOptions)
```

### 获取实验配置

根据传入的 layerId，获取实验配置变量

```swift
ABTesting.fetchExperiment(_ layerId: String, completedBlock: (ABTExperiment?) -> Void)
```

| 参数             | 参数类型                                    | 是否必填 | 默认值 | 说明                                                         |
| :--------------- | :------------------------------------------ | :------: | :----- | :----------------------------------------------------------- |
| `layerId`        | `String`                                  |    是    | `nil`  | 实验层 id                                                    |
| `completedBlock` | `(ABTExperiment?) -> Void` |    否    | `nil`  | 根据返回的 experiment 判断，若 experiment 为 nil，则为请求失败，请按需重试；若 experiment.experimentId 或 experiment.strategyId 为 nil，则未命中实验 |

```swift
ABTesting.fetchExperiment("Put layerId here") { experiment in
    guard let exp = experiment else {
        return
    }
    
    if let experimentId = exp.experimentId, experimentId.count > 0,
       let strategyId = exp.strategyId, strategyId.count > 0 {
        // 命中实验
        // 获取实验配置参数
        let variables = exp.variables
    } else {
        // 未命中实验
    }
}
```
