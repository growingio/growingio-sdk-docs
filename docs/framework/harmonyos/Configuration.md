---
sidebar_position: 3
title: 初始化配置
---

在初始化过程中，SDK 会接收一个由用户传入的默认配置 `Config`，配置相关说明如下表：

### 配置表格

| 配置项                         | 参数类型 | 默认值 | 说明                                                         |
| ------------------------------ | -------- | ------ | ------------------------------------------------------------ |
| accountId                      | string   | -      | 项目 ID (AccountID)，每个应用对应唯一值                      |
| dataSourceId                   | string   | -      | 应用的 DataSourceId，唯一值                                  |
| urlScheme                      | string   | -      | 自定义 URL Scheme                                            |
| dataCollectionServerHost       | string   | -      | 服务端部署后的 ServerHost，默认值为 https://napi.growingio.com |
| debugEnabled                   | boolean  | false  | 调试模式，开启后会输出 SDK 日志，在线上环境请关闭            |
| sessionInterval                | number   | 30     | 设置会话后台留存时长，指当前会话在应用进入后台后的最大留存时间，默认为 30 秒。另外，其他情况下也会重新生成一个新的会话，如设置用户 ID 等核心信息，重新打开数据收集等 |
| dataUploadInterval             | number   | 15     | 数据发送的间隔，默认为 15 秒。SDK 会先将事件存入数据库中，然后以每隔默认时间 15 秒向服务器发送事件包 |
| dataCollectionEnabled          | boolean  | true   | 数据收集，当数据收集关闭时，SDK 将不会再产生事件和上报事件   |
| idMappingEnabled               | boolean  | false  | 是否开启多用户身份上报                                       |
| forceLogin                     | boolean  | false  | 强制登录模式（自 2.11.0 起），开启后事件照常采集入库，但在调用 `identify` 设置访问用户 ID 前暂停上报，详见[强制登录模式](#强制登录模式) |
| autotrackEnabled               | boolean  | false  | 是否开启无埋点采集，详见[无埋点](/docs/framework/harmonyos/Autotrack) |
| autotrackAllPages              | boolean  | false  | 是否开启页面浏览事件自动埋点，详见[无埋点](/docs/framework/harmonyos/Autotrack#开启页面浏览事件自动埋点) |
| viewImpressionEnabled          | boolean  | true   | 元素曝光采集开关（自 2.11.0 起）；`autotrackEnabled` 为 `false` 时曝光同样不采集，详见[元素曝光](/docs/framework/harmonyos/Autotrack#元素曝光) |
| viewImpressionConfig           | GrowingImpressionConfig | impressionScale = 0, stayDuration = 0 | 全局元素曝光条件（可见面积占比、最小可见时长，自 2.11.0 起），详见[元素曝光](/docs/framework/harmonyos/Autotrack#曝光条件) |
| viewImpressionCheckInterval    | number   | 0.5    | 元素曝光检测间隔，单位秒，默认 0.5，最小 0.1（自 2.11.0 起） |
| customEventWithPath            | boolean  | false  | 自定义埋点事件（原生及 Flutter）是否自动关联最近一次原生页面浏览事件的页面路径 `path`（无页面记录时为 `/`，自 2.11.0 起） |
| customEventWithReferralPath    | boolean  | false  | 自定义埋点事件是否自动携带来源页面 `referralPage`（自 2.11.0 起） |
| requestOptions.connectTimeout  | number   | 30     | 事件请求尝试建立连接的最大等待时间，默认为 30 秒             |
| requestOptions.transferTimeout | number   | 30     | 事件请求允许传输数据的最大等待时间，默认为 30 秒             |
| dataValidityPeriod             | number   | 7      | 本地未上报的事件数据有效时长，默认为 7 天                    |
| useProtobuf                    | boolean  | true   | 事件请求是否采用 Protobuf 数据格式                           |
| encryptEnabled                 | boolean  | true   | 事件请求是否开启加密传输，加密上报时，不会明文显示           |
| compressEnabled                | boolean  | true   | 事件请求是否开启压缩传输 (snappy)                            |
| ignoreField                    | number   | 0      | 可配置事件基础属性中的个人信息相关属性是否进行采集，默认采集；可选择过滤网络类型 (NetworkState)、屏幕分辨率及方向 (ScreenSize)、操作系统版本 (PlatformVersion)、设备型号 (DeviceModel) 等等事件基础属性 |

### 强制登录模式

自 SDK 2.11.0 起支持强制登录模式。默认情况下，SDK 会自动生成访问用户 ID（`deviceId`）；当业务需要使用自有或登录后获取的稳定标识作为访问用户 ID 时，可在初始化配置中设置 `config.forceLogin = true`：

```typescript
let config = new GrowingConfig().NewSaaS(
  'Your AccountId',
  'Your DataSourceId',
  'Your UrlScheme',
  'Your DataCollectionServerHost<Optional>'
)
config.forceLogin = true
GrowingAnalytics.configure(config)
GrowingAnalytics.startAnalytics(this.context)

// 获取到业务访问用户 ID 后调用，解除本次启动的上报阻塞
GrowingAnalytics.identify('visitor_001')
```

- 开启后事件照常采集入库，但在调用 [`GrowingAnalytics.identify`](/docs/framework/harmonyos/api#设置访问用户-id强制登录) 设置有效的访问用户 ID 前暂停上报
- 每次以强制登录模式启动应用均需调用一次 `identify`；访问用户 ID 持久化保存，但上报解锁状态不跨启动保留
- 多实例采集场景下，强制登录仅由主实例的 `forceLogin` 配置决定，子实例跟随主实例统一阻塞与解锁

### 自定义事件携带页面属性

自 SDK 2.11.0 起，支持为自定义埋点事件自动关联最近一次原生页面浏览事件的页面路径与来源页面（原生页面浏览事件由无埋点生成，需开启 `autotrackEnabled`）：

```typescript
let config = new GrowingConfig().NewSaaS(
  'Your AccountId',
  'Your DataSourceId',
  'Your UrlScheme',
  'Your DataCollectionServerHost<Optional>'
)
config.autotrackEnabled = true
config.customEventWithPath = true
config.customEventWithReferralPath = true
GrowingAnalytics.configure(config)
```

- `customEventWithPath = true`：原生及 Flutter 自定义事件携带最近一次原生页面浏览事件的 `path`，尚无原生页面浏览事件时兜底为 `/`
- `customEventWithReferralPath = true`：原生及 Flutter 自定义事件携带最近一次原生页面浏览事件的 `referralPage`（无来源页面时不携带）
- H5 内嵌页通过 Hybrid 打通上报的自定义事件默认携带 H5 页面 `path`，且自 2.11.0 起在存在非空来源页面时自动携带 `referralPage`，不受上述两个配置开关影响
