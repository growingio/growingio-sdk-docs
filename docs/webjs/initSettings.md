---
sidebar_position: 2
title: 初始化配置
---

## 配置一览表

下表中列出了所有WebJS SDK的配置项，请按需设置。如您不确定是否需要，请咨询我们。

> <b>提示：所有的配置项均为非必填。</b>

| **字段名**        | **参数取值**            | **默认值**                   | **说明**                                    |
| ----------------- | ----------------------- | ---------------------------- | ------------------------------------------- |
| `appId`           | `string`                | `-`                          | 指定打通的小程序appId                       |
| `cookieDomain`    | `string`                | `当前站点的一级域名`         | 自定义cookie存储的域                        |
| `dataCollect`     | `boolean`               | `true`                       | 是否开启数据采集                            |
| `debug`           | `boolean`               | `false`                      | 是否开启调试模式                            |
| `embeddedAdapter` | `object`                | `{}`                         | 与小程序打通时的配置项                      |
| `extraUA`         | `boolean`               | `true`                       | 是否开启增强型UA                            |
| `forceLogin`      | `boolean`               | `false`                      | 是否开启强制登录                            |
| `idMapping`       | `boolean`               | `false`                      | 是否开启多用户身份上报                      |
| `hashtag`         | `boolean`               | `false`                      | 是否开启hash解析                            |
| `ignoreFields`    | `string[]`              | `[]`                         | 上报忽略字段                                |
| `impressionScale` | `number`                | `0`                          | 曝光比例（小数，推荐使用 `impressionTracking`） |
| `impressionTracking` | `object`             | `{}`                         | 半自动曝光全局配置（比例、停留时长、检查间隔） |
| `originalSource`  | `boolean`               | `true`                       | 访问事件是否使用原始进入数据                |
| `packageName`     | `string`                | `-`                          | 指定打通的移动端包名                        |
| `platform`        | `取值见表`              | `Web`                        | 平台类型                                    |
| `requestTimeout`  | `number`                | `5000`                       | 请求超时时长（毫秒）                        |
| `rewriteQuery`    | `boolean`               | `true`                       | 与小程序做打通操作时是否自动删除gioInfo参数 |
| `sendType`        | `string`                | `beacon`                     | 数据上报优先方式                            |
| `serverUrl`       | `string`                | `https://napi.growingio.com` | 数据上报的服务端地址                        |
| `storageType`     | `cookie / localStorage` | `cookie`                     | SDK信息的持久化存储的类型                   |
| `trackBot`        | `boolean`               | `true`                       | 是否采集爬虫环境数据                        |
| `trackPage`       | `boolean`               | `true`                       | 是否自动采集页面访问事件                    |
| `version`         | `string`                | `1.0.0`                      | 应用版本号                                  |

## 配置项详解

### appId

当您的站点是作为一个H5内嵌在小程序中时，默认webview环境是互相隔离的。如果您想让H5页面作为小程序的一部分，即打通用户访问信息时，需要在配置项中指定打通的小程序appId供SDK判断切换模式。同时，您还需要确保集成了 `gioEmbeddedAdapter` 插件。具体使用方式请[参考文档](/docs/webjs/plugins/embeddedAdapter)。

### cookieDomain

默认情况下，SDK的用户信息（deviceId、userId、sessionId等）都是存储在您站点的主域名下，子域名都集成SDK时会共享用户信息。但如果您需要进行区分，配置此项并指定为当前的子域名即可区分用户信息进行数据隔离。

例：您有`a.growingio.com`和`b.growingio.com`两个或多个子域名，通常情况下都集成SDK访问时会共享用户信息，即视为同一个用户。如果您希望进行区分和数据隔离，指定`cookieDomain`为各自的完整子域名即可。

```js
gdp('init', accountId, datasourceId, {
  cookieDomain: 'test.growingio.com',
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>使用多实例能力时，仅主实例设值生效，子实例设值无效且与主实例表现一致。**

### dataCollect

默认情况下，数据采集开关默认开启。如果您需要初始化时暂时关闭数据采集（例如隐私协议的场景），可以通过指定 `dataCollect: false` 关闭。
需要开启数据采集时再通过调用动态修改配置接口来修改它。[参考文档](/docs/webjs/commonlyApi#动态修改配置接口setoption)

初始化关闭数据采集后，至您打开数据采集之前都不会采集数据和上报。

```js
gdp('init', accountId, datasourceId, {
  dataCollect: false,
  ...其他配置项,
});
```

隐私合规相关内容（隐私协议的实现）请[参考文档](/knowledge/compliance/webCompliance#合规步骤)

### debug

在开发时设置 `debug: true`，打开开发者工具控制台，即可看到实时采集的数据。注意正式上线时关闭它，尤其是开启了数据加密时。

```js
gdp('init', accountId, datasourceId, {
  debug: true,
  ...其他配置项,
});
```

您也可以通过调用动态修改配置接口来修改它。[参考文档](/docs/webjs/commonlyApi#动态修改配置接口setoption)

**<font color="#FC5F3A">注意：</font>使用多实例能力时，仅主实例设值生效，子实例设值无效且与主实例表现一致。**

### embeddedAdapter

与小程序打通时的配置项。在私部客户项目中需要作为小程序圈选的一部分时需要配置。其他信息请[参考文档](/docs/webjs/plugins/embeddedAdapter)。

```js
gdp('init', accountId, datasourceId, {
  embeddedAdapter: {
    circleServerUrl: '',
    rewriteQuery: true,
    strict: false,
  },
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>SDK版本 >= 4.3.0 支持。Saas客户不需要做配置circleServerUrl。**

### extraUA

开启增强型UA后，能够相对更准确地识别 Windows 11 系统和浏览器版本，默认开启。会在所有的事件中自动添加 `$userAgent` 属性，可能会少量增加上报的数据大小，注意自定义属性时请不要与我们的字段冲突。

```js
gdp('init', accountId, datasourceId, {
  extraUA: false, // 默认开启，可以选择关闭
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>**<br/>
**<font>1、SDK版本 >= 4.3.1 支持。</font>**<br/>
**<font>2、请在定义全局属性、页面属性和埋点事件属性时不要与预定义的属性冲突。</font>**<br/>
**<font>3、仅支持 `Chromium` 基础开发的浏览器，例如 Microsoft Edge、Opera、360等。IE 和 Safari 无法支持。</font>**

### forceLogin

默认情况下，SDK 会自动生成访问用户 ID 来标识访问用户。如您是在微信公众号H5中集成且需要使用 openId 或 unionId 标识访问用户，可以通过指定 `forceLogin: true` 来打开强制登录模式。

```js
gdp('init', accountId, dataSourceId, appId, {
  forceLogin: true,
  ...其他配置项,
});
```

强制登录模式适用于打开站点就在公众号H5中调用[网页授权](https://developers.weixin.qq.com/doc/offiaccount/OA_Web_Apps/Wechat_webpage_authorization.html) 之后获取 openId 或 unionId 的微信公众号H5或内嵌页。 开启此模式并调用 `identify` 上报 openId 或 unionId，会将上报的 Id 作为访问用户 ID，有助于访问用户数据关联性分析。

设置`forceLogin`为`true`后，SDK 会暂停上报数据，待调用网页授权后获取 openId 或 unionId，调用 `identify` 方法后开始数据上报。**调用 `identify` 会替换事件数据的 deviceId 为设定值（一般是 openId 或 unionId），包括调用`identify`之前触发的事件。**

```js
gdp('identify', openId / unionId);
```

**<font color="#FC5F3A">注意：</font>**<br/>
**<font>1、非微信公众号H5的站点慎用，可能会导致你的站点没有数据上报。</font>**<br/>
**<font>2、使用多实例能力时，仅主实例设值生效，子实例设值无效且与主实例表现一致。当且仅当主实例调用 `identify` 后，所有实例才会开始发数。</font>**

### idMapping

多用户身份上报，是否开启多用户身份上报，默认不开启。需要上报 userkey 时开启，开启后，调用设置登录用户ID接口时，设置 userKey，服务端调用用户身份融合API时，可将不同的登录用户ID识别为同一用户。开启多用户身份上报后，需要在设置登录用户ID时设置userKey。[参考文档](/docs/webjs/commonlyApi#4设置登录用户idsetuserid)

```js
gdp('init', accountId, datasourceId, {
  idMapping: true,
  ...其他配置项,
});
```

### hashtag

GrowingIO 默认不会把hash识别成页面URL的一部分。对于使用hash进行页面转跳的单页面网站应用来说，可以启用hashtag作为标识页面的一部分。

```js
gdp('init', accountId, datasourceId, {
  hashtag: true,
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>使用多实例能力时，仅主实例设值生效，子实例设值无效且与主实例表现一致。**

### ignoreFields

默认情况下，SDK会上报设备的相关信息。如果您不需要这些数据，可以通过指定 `ignoreFields: [xxx,xxx]` 来忽略指定字段的上报。
您可以指定一项或多项字段，但均需为数组格式进行设置。支持字段如下：

```text
screenHeight      屏幕高度
screenWidth       屏幕宽度
```

```js
gdp('init', accountId, datasourceId, {
  ignoreFields: ['screenHeight', 'screenWidth'],
  ...其他配置项,
});
```

### impressionScale

设置曝光内容的曝光比例，与曝光插件结合使用。曝光比例是指当一个需要曝光的元素出现在屏幕可见范围的部分占据自身尺寸的比例。值为 0 表示只要出现（哪怕只有一条边）即产生曝光事件，若设为 1 则表示需要整个元素完整地出现在屏幕可见范围才产生曝光事件。配置全局生效，所有的曝光内容都会按此比例执行。使用该配置项时，应当**确保已集成半自动埋点浏览插件**。[参考文档](/docs/webjs/plugins/impressionTracking)

**取值范围：0 ~ 1 之间的任意小数；默认 0。**

```js
gdp('init', accountId, dataSourceId, {
  impressionScale: 0.5, // 元素一半的面积出现在屏幕可见范围中才触发曝光事件
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>SDK、插件版本 >= 4.2.3 支持；>= 4.4.3 版本推荐使用 `impressionTracking.impressionScale` 或插件 `options` 配置，旧根级 `impressionScale` 继续兼容。**

### impressionTracking

半自动曝光插件的全局配置项，用于统一配置可见面积比例、连续停留时长和常规检查间隔。使用该配置项时，应当**确保已集成全量 SDK 或已注册半自动埋点浏览插件**。[参考文档](/docs/webjs/plugins/impressionTracking)

| **子字段**        | **参数类型** | **默认值** | **说明**                                                 |
| ----------------- | ------------ | ---------- | -------------------------------------------------------- |
| `impressionScale` | `number`     | `0`        | 可见面积比例，取值范围 `0 ~ 1`                           |
| `stayDuration`    | `number`     | `0`        | 最小连续可见停留时长（单位：秒，>= 0）                   |
| `checkInterval`   | `number`     | `0.5`      | 常规检查间隔（单位：秒，>= 0；`0` 表示按渲染帧检查）     |

```js
gdp('init', accountId, dataSourceId, {
  impressionTracking: {
    impressionScale: 0.5, // 元素至少 50% 可见
    stayDuration: 1, // 连续可见满 1 秒后上报
    checkInterval: 0.5, // 常规检查间隔 0.5 秒
  },
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>**<br/>
**1、SDK、插件版本 >= 4.4.3 支持。**<br/>
**2、逐字段优先级为：插件 `options` > `init.impressionTracking` > 旧根级 `impressionScale` > 默认值。**<br/>
**3、使用多实例能力时，仅主实例设值生效，子实例与主实例保持一致。**

### originalSource

默认情况下，SDK发送访问事件（VISIT）时，会使用用户初始进入站点时的`path`和`query`信息，以保证能正确上报utm参数等进入信息。但是需要注意的点是，当您的站点不是在用户进入的页面发送访问事件时，会导致VISIT事件和PAGE事件上报的path和query不一致，从而平台的页面跳出率数据会异常。

举例：如果您的站点在进入时关闭了数据采集，用户进入P1页面，操作后跳转进入P2页面，然后您打开了采集开关。此时，发送的VISIT事件中的path和query是P1页面的，而PAGE事件的path和query则是P2页面的，这就会导致跳出率异常。

如果您不是上述场景，维持默认值即可；如果您是上述场景，不考虑utm相关信息丢失的问题且想保证跳出率准确，那么可以关闭该配置项。

```js
gdp('init', accountId, datasourceId, {
  originalSource: false,
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>使用多实例能力时，仅主实例设值生效，子实例设值无效且与主实例表现一致。**

### packageName

当您的站点是作为一个H5内嵌在移动端中时，默认webview环境是互相隔离的。如果您想让H5页面作为移动端的一部分，即打通用户访问信息时，需要在配置项中指定打通的移动端packageName供SDK判断切换模式。同时，您还需要确保集成了 `gioHybridAdapter` 插件。具体使用方式请[参考文档](/docs/webjs/plugins/hybridAdapter)。

### platform

默认情况下，SDK的平台取值为`Web`，当您的站点为微信内嵌页等其他场景时，可指定平台。

| **取值** | **对应端**               | **取值**  | **对应端**       |
| -------- | ------------------------ | --------- | ---------------- |
| Web      | PC/H5站点                | baidup    | 百度小程序内嵌页 |
| wxwv     | 微信公众号内嵌页         | qq        | QQ小程序内嵌页   |
| Android  | 安卓内嵌页               | bytedance | 头条小程序内嵌页 |
| iOS      | iOS内嵌页                | kuaishoup | 快手小程序内嵌页 |
| Minp     | 微信小程序内嵌页         | jdp       | 京东小程序内嵌页 |
| alip     | 阿里(支付宝)小程序内嵌页 |

```js
gdp('init', accountId, datasourceId, {
  platform: 'wxwv',
  ...其他配置项,
});
```

### requestTimeout

默认情况下，SDK的上报请求在`XHR`和`图片`的形式下超时时长为 5000毫秒（即5秒），超时即自动失败。当您需要控制数据上报请求超时时长时可修改。

**单位：毫秒；取值范围：整数大于0；默认值`5000`（即 5 秒）。**

```js
gdp('init', accountId, datasourceId, {
  requestTimeout: '3000',
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>该配置项仅在`XHR`和`图片`请求时生效，`beacon`请求无法控制。**

### rewriteQuery

默认情况下，SDK在与小程序做打通操作时，会自动删除携带的 gioInfo 参数，即默认值为 `true`。以保证不会干扰客户页面的正常地址和上报数据的准确性。如果您需要保留 gioInfo 参数，可以设置该配置项为 `false`。但同时您需要注意的是，gioInfo参数有点长，加上您的站点页面参数可能会超出浏览器限制，从而导致您的页面参数不正确。请注意检查整个url链接的长度。

```js
gdp('init', accountId, datasourceId, {
  rewriteQuery: false,
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>后续版本可能会废弃该配置项，请尽量避免使用。**

### sendType

默认情况下，SDK上报数据的请求方式为自动判断，优先使用`sendBeacon`进行上报；当sendBeacon无法支持或队列繁忙无法继续使用时，会自动降级为`XMLHttpRequest`异步请求；当XMLHttpRequest遇到问题发送失败时，会自动降级为`图片`请求继续上报。

如果您的站点对某些请求方式有特殊限制或更愿意使用其中某种方式时，可指定优先上报的方式，失败时依然会按上述优先级自动降级。

配置项取值：**`beacon`、`xhr`、`image`**，默认值`beacon`。

**<font color="#FC5F3A">注意：</font>在您修改默认的优先上报方式之前，请在网络上查阅相关资料以充分了解3种发送方式的区别及优缺点。**

```js
gdp('init', accountId, datasourceId, {
  sendType: 'xhr',
  ...其他配置项,
});
```

### serverUrl

Saas客户忽略此项配置；OP私有部署客户请填写此项，否则您的服务将无法收获行为数据上报。支持域名和IP地址。

```js
gdp('init', accountId, datasourceId, {
  serverUrl: 'your server url',
  ...其他配置项,
});
```

您也可以通过调用动态修改配置接口来修改它。[参考文档](/docs/webjs/commonlyApi#动态修改配置接口setoption)

**<font color="#FC5F3A">注意：</font>与3.x版本的SDK不同的是，您需要填写携带协议头的完整服务地址。**

### storageType

默认情况下，SDK使用 Cookie 来持久性地存储访问用户Id、SessionId等信息。但有的站点可能有较高的安全设置禁止使用 Cookie 或当前环境不支持 Cookie 时，可指定存储类型为 `localStorage`。

```js
gdp('init', accountId, datasourceId, {
  storageType: 'localStorage',
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>使用多实例能力时，仅主实例设值生效，子实例设值无效且与主实例表现一致。**

### trackBot

默认情况下，SDK会采集支持JavaScript的爬虫访问数据，包括会话信息和页面访问信息，但是不会收集页面的元素数据。你可以通过浏览器维度分辨出有多少是爬虫带来的数据，有多少是正常用户访问的数据。如果你希望不采集爬虫的数据，可关闭该配置项。

```js
gdp('init', accountId, datasourceId, {
  trackBot: false,
  ...其他配置项,
});
```

### trackPage

默认情况下，SDK会采集页面访问事件，包括页面跳转、查询参数变更、hash变更等场景。可以在平台上查看到页面访问时长，页面跳出率等分析数据。如果您确认不需要采集，或配合设置页面属性等特殊场景时可关闭该配置项。

```js
gdp('init', accountId, datasourceId, {
  trackPage: false,
  ...其他配置项,
});
```

**<font color="#FC5F3A">注意：</font>关闭该配置项，会导致页面访问时长，页面跳出率等与页面相关的分析数据异常，请充分了解影响后操作。**

### version

该字段的含义为当前客户站点的版本号，建议填写，可用于分析不同版本之间数据的对比。如不填写，默认值则为1.0.0。

```js
gdp('init', accountId, datasourceId, {
  version: 'your website version',
  ...其他配置项,
});
```
