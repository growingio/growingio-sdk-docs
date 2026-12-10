---
title: 版本记录
sidebar_position: 0
---

## [4.15.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.14.0...4.15.0) (2026-12-10)

### Features

* 新增强制登录模式（`forceLogin` 配置与 `identify:` 接口），开启后在首次有效标识访问用户 ID 前暂缓事件上报并在确认后统一替换 `deviceId` ([#380](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/380))
* 新增 `customEventWithReferralPath` 配置，支持自定义事件（含 Hybrid 自定义事件）携带来源页面 `referralPage` ([#381](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/381))

### Bug Fixes

* 适配 iOS 27，改用 `UIWindowScene` 获取界面方向以替换废弃的状态栏方向接口 ([#382](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/382))

## [4.14.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.13.0...4.14.0) (2026-10-29)


### Features

* 新增 ViewImpression 元素曝光模块，支持按可见比例和停留时长配置曝光条件 ([#372](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/372))

## [4.13.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.12.0...4.13.0) (2026-09-29)


### Features

* AB 测试支持按登录用户身份分流，并加密上传 userId/userKey ([#366](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/366))

## [4.12.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.11.0...4.12.0) (2026-07-10)


### Features

* Swift Package 新增 GrowingModule_Flutter 库 ([#362](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/362))

## [4.11.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.10.0...4.11.0) (2026-02-04)


### Bug Fixes

* 修复 CTTelephonyNetworkInfo 阻塞主线程的问题 ([#358](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/358))


### Features

* 添加新接口 flushEvents()，用于强制将事件发送至服务端 ([#360](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/360))

## [4.10.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.9.1...4.10.0) (2025-11-12)


### Features

* 页面浏览事件新增页面来源属性上报 ([#354](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/354)) ([b3cac0a](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/b3cac0a822af8205b1fb252cf5cfdd673141906c))


## [4.9.1](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.9.0...4.9.1) (2025-09-18)


### Bug Fixes

* 补充基于 SwiftPM 集成方式的 setPageTitle 接口 ([#353](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/353)) ([ae05ad6](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/ae05ad6496a97364660bc91caed6c878c86f14a1))

## [4.9.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.8.0...4.9.0) (2025-09-17)


### Features

* 新增 setPageTitle 接口，用于手动设置页面标题 ([#350](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/350)) ([3260d24](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/3260d2488d132c222f2244896829a851a56c3229))

## [4.8.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.7.0...4.8.0) (2025-07-10)


### Features

* 新增初始化配置项 sceneDelegateClass，适配更多 UIScene-based 应用场景 ([#348](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/348)) ([7affb64](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/7affb64fdb27384875a4e7999ed9d69ce2cc1dab))


## [4.7.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.6.0...4.7.0) (2025-06-05)


### Bug Fixes

* GitHub Workflow 升级至 Xcode 16 ([#342](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/342)) ([00a3755](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/00a3755b31aaa172ffdb34c54370af33eded2399))
* VIEW_CLICK 事件忽略 TextInputUI 下的私有组件 ([#346](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/346)) ([128520f](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/128520f693a48bc194924459188495bfcb153a32))
* 移除使用 GrowingUtils 中已废弃的接口 ([#347](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/347)) ([2394f11](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/2394f11104cb1bc05a7a545decc465e62555dfd9))


### Features

* 改用系统通知来监听 VIEW_CHANGE 事件 ([#344](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/344)) ([81283c0](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/81283c0e7ec7d921227f5712a29b64cc60df80d5))

## [4.6.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.5.0...4.6.0) (2025-02-13)


### Features

* **ABTesting:** 分流请求添加新设备参数 ([#340](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/340)) ([2518804](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/2518804dde8fb34ae9d1a6fa256b80fc6a9b093c))

## [4.5.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.4.0...4.5.0) (2024-11-18)


### Bug Fixes

* 替换 swift-protobuf 已废弃接口 ([#332](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/332)) ([2311e91](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/2311e9190eceb38693a695b29c166b80f393a4dd))


### Features

* **ads:** 支持 CAID 归因分析 ([#336](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/336)) ([4c5bbba](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/4c5bbba765794b26636f2f30a610f00b974fc4f1))

## [4.4.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.3.2...4.4.0) (2024-09-29)


### Features

* **ABTesting:** AB实验新增预置属性 ([#326](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/326)) ([1fbfb4c](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/1fbfb4ca0aeeab2920d8a3688b878f4677dafe05))
* 埋点事件新增path属性 ([#329](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/329)) ([05a01a8](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/05a01a8872117612a4f8a8ae85f2f1d7ec5f4813))

## [4.3.2](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.3.1...4.3.2) (2024-07-26)


### Bug Fixes

* 移除编译产物中的 NSLog 符号 ([074e9cd](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/074e9cd020b0f956c2fdd22803e499265cedc707))
* 在 Flutter 应用中，当 Session 状态未处于 active 时，不发送 PAGE 事件 ([de4b5bc](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/de4b5bc015a194c4f84ae1b70f8c11b88e349cfb))

## [4.3.1](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.3.0...4.3.1) (2024-05-31)


### Bug Fixes

* visionOS 平台使用 Cocoapods 集成支持，以及稳定性优化 ([#317](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/317)) ([9ab87ec](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/9ab87ec8fc3710e2d7574afd84aa8ccd214a1116))


## [4.3.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.2.0...4.3.0) (2024-05-07)


### Bug Fixes

* 优化事件发送逻辑 ([#304](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/304)) ([d54bef0](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/d54bef0b7a7646973f2730fe84efc9ac41353367))
* 添加 privacy manifest (watchOS/tvOS/visionOS 平台) ([#303](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/303)) ([3ce88fc](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/3ce88fc237eb13a4ec90432dba27899d2a836115))
* **autotrack:** 当配置 autotrackAllPages 为 true 时，忽略 GioKit 页面 ([#302](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/302)) ([59e5cdd](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/59e5cdd29b1decaf0ce229a72066f06ee053f1d6))
* **perf:** 优化函数 growingHelper_beautifulJsonString 造成的性能损失 ([#312](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/312)) ([f8150cb](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/f8150cb4955f0b015c6bb5f17e4d81a1170f66f2))
* 修复 UICollectionView/UITableView 点击监听 bug ([#316](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/316)) ([0ec1ab0](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/0ec1ab088dfcaf4e8ade23a096d1934c432cad46))
* **v2Adapter:** 兼容更多老 SaaS 的属性值的类型 ([#307](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/307)) ([f2f032b](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/f2f032bdd1569454378abac615a65b61815b496a))


### Features

* 新增动态通用属性接口 ([#308](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/308)) ([bec7290](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/bec729034d12467fa97fa101e5bb3e32cb133021))
* 新增配置项 dataValidityPeriod ([#310](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/310)) ([a52fefa](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/a52fefa7a7bf7a3590c49c501f193449aa94f631))
* 新增 watchOS/tvOS/visionOS/SwiftUI 支持 ([#300](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/300)) ([0ef1b26](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/0ef1b260915febb12b080edac0f5b13e08b1e592))

## [4.2.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.1.0...4.2.0) (2024-03-14)


### Features

* **autotrack:** 新增配置项 autotrackAllPages ([#301](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/301)) ([5cb409b](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/5cb409b7fbabf6256a91670a1bd5db4843f8b1ac))


## [4.1.0](https://github.com/growingio/growingio-sdk-ios-autotracker/compare/4.0.0...4.1.0) (2024-01-25)


### Features

* 新增 App Extension 支持 ([#296](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/296)) ([4a9d038](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/4a9d038323b68393dd62f9edffd39955a3d85e45))
* 更新 Flutter 模块逻辑 ([#295](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/295)) ([a52bc94](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/a52bc94c31048920ce701edfc13f177e4aa1f14b))

## [4.0.0](https://github.com/growingio/growingio-sdk-ios-autotracker/tree/4.0.0) (2023-12-25)

### Features

* 新增 AB 实验模块 ([#281](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/281)) ([2d3950f](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/2d3950f0844fde3af1dc26862392bb825c299bef))
* 新增通用属性相关接口 ([#286](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/286)) ([e60f1fa](https://github.com/growingio/growingio-sdk-ios-autotracker/commit/e60f1faaf9e50920c5cf5524d4e900fc54d90b3f))
* 无埋点重构 ([#268](https://github.com/growingio/growingio-sdk-ios-autotracker/issues/268))

---
## 更多发布细节请参考 [SDK Releases in Github](https://github.com/growingio/growingio-sdk-ios-autotracker/releases)