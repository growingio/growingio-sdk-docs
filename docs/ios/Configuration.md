---
sidebar_position: 2
title: 初始化配置
---

在初始化过程中，SDK 会接收一个由用户传入的默认配置 `Configuration`，配置相关说明如下表：

### 配置表格

| Config                       | 参数类型 | 是否必填 | 默认值 | 说明 | 其它 | 版本 |
| :-------------------------   | :------   | :----:  |:------  |:------| :---: | --------------------------   |
| `accountId`                  | `String`  | 是      | `nil`   | 项目 ID(AccountID)，每个应用对应唯一值 | - |  |
| `dataSourceId`            | `String`  | 是      | `nil`   | 应用的 DataSourceId，唯一值 | - |  |
| `dataCollectionServerHost`| `String`  | 否      | `napi.growingio.com`   | 服务端部署后的  ServerHost | - |  |
| `debugEnabled`            | `Bool` | 否      | `false`  | 调试模式，会打印 SDK log，抛出错误异常，在线上环境请关闭 | - |  |
| `cellularDataLimit`       | `UInt`     | 否      | `10`     | 每天发送数据的流量限制，单位 MB | - |  |
| `dataUploadInterval`      | `TimeInterval`     | 否      | `15`     | 数据发送的间隔，单位秒 | - |  |
| `sessionInterval`         | `TimeInterval`     | 否      | `30`     | 会话后台留存时长，单位秒 | - |  |
| `dataCollectionEnabled`   | `Bool` | 否      | `true`   | 是否采集数据 | - |  |
| `excludeEvent`            | `UInt`     | 否      | `0`      | 设置事件过滤 | - |  |
| `ignoreField`             | `UInt`     | 否      | `0`      | 设置事件属性过滤 | - |  |
| `idMappingEnabled` | `Bool` | 否 | `false` | 是否开启多用户身份上报 | - |  |
| `urlScheme` | `String` | 否 | 您在 Info.plist 配置的 GrowingIO URL Scheme | 自定义 URL Scheme | - |  |
| `encryptEnabled` | `Bool` | 否 | `false` | 是否开启网络传输加密 | - |  |
| `compressEnabled` | `Bool` | 否 | `false` | 是否开启网络传输压缩 | - | >=4.3.0 |
| `useProtobuf` | `Bool` | 否 | `true` | 是否采用 Protobuf 格式保存和上传事件数据 | - |  |
| `autotrackEnabled` | `Bool` | 否 | `true` | 是否开启无埋点采集 | <font color='red'>无埋点独有</font> |  |
| `autotrackAllPages` | `Bool` | 否 | `false` | 是否开启页面自动采集 | <font color='red'>无埋点独有</font> | >=4.2.0 |
| `dataValidityPeriod`         | `NSUInteger`     | 否      | `7`     | 本地未上报的事件数据有效时长，单位天 | - | >=4.3.0 |
| `customEventWithPath`         | `Bool`     | 否      | `false`     | 自定义埋点事件是否自动关联上一个页面 | - | >=4.4.0 |
| `customEventWithReferralPath` | `Bool`     | 否      | `false`     | 自定义埋点事件是否自动携带来源页面 | - | >=4.15.0 |
| `forceLogin`                  | `Bool`     | 否      | `false`     | 是否开启强制登录模式 | - | >=4.15.0 |

### 详细说明

#### 1. **accountId**， **dataSourceId**， **dataCollectionServerHost**

这些为必传参数，若不清楚具体数值请询问相关服务端对接的开发同事。

**dataCollectionServerHost** 默认域名为 SaaS 收数地址，若是 OP 客户，需要设置自己的 ServerHost。

#### 2. **debugEnabled**

默认不开启，开启后会输出 SDK Log 日志。

#### 3. **cellularDataLimit**

为每日在 4G/5G 环境下的流量限制，默认为 10M。WIFI 环境下则不计流量。

#### 4. **dataUploadInterval**

上报间隔，GrowingIO SDK 会先将事件存入数据库中，然后以每隔默认时间 15 秒的情况下向服务器发送事件包（最大 500 条事件）。

#### 5. **sessionInterval**

设置会话后台留存时长，指当前会话在应用进入后台后的最大留存时间，默认为 30 秒。另外，其他情况下也会重新生成一个新的会话，如设置用户 ID 等核心信息，重新打开数据收集等。

#### 6. **dataCollectionEnabled**

数据收集，当数据收集关闭时，SDK 将不会再获取设备信息，也不会产生事件和上报事件。

#### 7. **excludeEvent**

事件过滤，默认情况下，事件不会进行过滤。但若不想采集某些事件可以在此设置。事件类型可以参考 [GrowingEventFilter](https://github.com/growingio/growingio-sdk-ios-autotracker/blob/master/GrowingTrackerCore/Public/GrowingEventFilter.h)

#### 8. **ignoreField**

事件属性过滤，事件属性指上报事件中携带的属性参数。可过滤事件属性可以参考 [GrowingFieldsIgnore](https://github.com/growingio/growingio-sdk-ios-autotracker/blob/master/GrowingTrackerCore/Public/GrowingFieldsIgnore.h)

#### 9. **idMappingEnabled**

是否支持多用户身份上报, 默认不支持。
是否支持多用户身份上报, 与 API 接口`setLoginUserId:userKey:`对应，需要上报 userkey 时开启； 开启时，userKey会在每次上报数据时携带；关闭时，userKey不上报。

#### 10. **urlScheme**

自定义运行时 URL Scheme，如存在多环境配置，可基于不同环境进行自定义，需同时在 Info.plist 中添加各环境对应的 [URL Scheme](/docs/ios/Introduce#步骤-4-添加-url-scheme-ios-平台)

#### 11. **encryptEnabled**

设置为 true 时，网络传输内容将会加密，不会明文显示。

#### 12. **compressEnabled**

设置为 true 时，网络传输内容将会使用 LZ4 进行压缩。

#### 13. **useProtobuf**

是否使用 [Google Protobuf](https://developers.google.cn/protocol-buffers) 格式保存和上传事件数据，默认为 true，为 false 则采用 JSON 格式

#### 14. **autotrackEnabled**

当集成无埋点 SDK 时，设置为 false 将关闭无埋点功能和自动采集

#### 15. **autotrackAllPages**

当集成无埋点 SDK 时，设置为 true 将开启页面自动采集，alias 默认为 ViewController 的类名；通过调用 `autotrackPage` 接口所配置的 alias 将覆盖默认值

#### 16. **dataValidityPeriod**

每当 SDK 初始化时，将根据所配置的事件有效时长，清除本地已过期的事件数据

#### 17. **customEventWithPath**

设置为 true 时，自定义埋点事件将通过 path 字段，自动关联到埋点事件所在页面浏览事件上，默认为 false

#### 18. **customEventWithReferralPath**

设置为 true 时，自定义埋点事件（集成无埋点 SDK 时，包括原生与 Flutter 自定义事件）将通过 `referralPage` 字段自动携带最近一次页面浏览事件的来源页面，默认为 false。此外，自 4.15.0 起，H5 内嵌页通过 Hybrid 打通上报的自定义事件在存在非空来源页面时也会携带 `referralPage`。

#### 19. **forceLogin**

默认情况下，SDK 会自动生成访问用户 ID（`deviceId`）来标识访问用户。当业务需要使用自有或登录后获取的稳定标识作为访问用户 ID 时，可在初始化配置中设置 `forceLogin = true` 开启强制登录模式：

```swift
let config = AutotrackConfig(accountId: "YourAccountId")
config?.dataCollectionServerHost = "YourServerHost"
config?.dataSourceId = "YourDatasourceId"
config?.urlScheme = "YourURLScheme"
config?.forceLogin = true
Autotracker.start(config!, launchOptions: launchOptions)

// 获取到访问用户 ID 后调用，解除上报阻塞
Autotracker.identify("visitor_001")
```

开启强制登录模式后：
- 事件照常采集入库，但在本次启动调用 [`identify`](/docs/ios/api#5-设置访问用户-id强制登录) 设置有效的访问用户 ID 前暂停上报
- 首次有效调用 `identify` 后，SDK 会将待确认事件的 `deviceId` 统一更新为该访问用户 ID 并开始补发；后续新生成的事件直接使用该访问用户 ID
- 访问用户 ID 会持久化保存，后续启动在调用 `identify` 前，`deviceId()` 返回上次设置的值；但上报解锁状态不跨启动保留，每次以强制登录模式启动应用均需调用一次 `identify`
- 未上报的事件超过 `dataValidityPeriod`（默认 7 天）会被清理，请在获取到访问用户 ID 后及时调用 `identify`
