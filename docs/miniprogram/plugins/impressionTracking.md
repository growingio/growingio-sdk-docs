---
sidebar_position: 2
title: 半自动埋点浏览
---

## 简介（gioImpressionTracking）

用户标记一个元素并提供埋点事件，SDK 负责监控指定元素，当此元素出现在屏幕可视区域中时发送用户配置的埋点事件。因此您同样需要参考[埋点事件](/docs/miniprogram/commonlyApi#6埋点事件track)在平台上进行事件类型和变量的预定义。

### 曝光逻辑

**always：**元素进入屏幕可见区域并满足可见比例与连续停留时长（`stayDuration`）条件后上报一次；离开可视区后再次进入、切换页面或 App 切后台再回到前台时可重新上报。(默认值)

**once：**满足曝光条件后，按唯一节点 `id` 在插件生命周期内跨页仅上报一次。

关闭所有实例的数据采集（`dataCollect: false`）时，插件会暂停观察器并取消停留计时，且不消耗 `once` 去重记录。

## 兼容性

微信小程序、阿里(支付宝)小程序(基础库>=2.7.0)、百度小程序、抖音小程序、QQ 小程序、淘宝小程序(基础库>=2.7.0)、快手小程序、京东小程序。

快应用不支持。

## 集成

### 1、引入

#### 下载集成引入

- 下载插件包并复制至项目中：
  **<font size="3">[https://assets.giocdn.com/sdk/minip/4.6.2/plugins/gioImpressionTracking.js](https://assets.giocdn.com/sdk/minip/4.6.2/plugins/gioImpressionTracking.js)</font>**<br/>
  **<font size="2">(如果您点击链接在浏览器中直接打开了文件并不是下载文件，请尝试右键点击链接，选择 `链接存储为...` 即可正常触发下载)</font>**

```js
import gioImpressionTracking from './utils/plugins/gioImpressionTracking';
```

#### npm 集成引入

```js
import gioImpressionTracking from 'gio-miniprogram-sdk/plugins/gioImpressionTracking';
```

### 2、注册

```js
gdp('registerPlugins', [gioImpressionTracking]);
// 如需在插件注册时覆盖曝光配置（>= 4.6.2 支持）：
// gdp('registerPlugins', [{ ...gioImpressionTracking, options: { impressionScale: 0.5, stayDuration: 1 } }]);
gdp('init', xxxx);
```

## 使用方法

**1、** 在需要标记的元素上添加 **`growing_collect_imp`** 样式名。

**2、** 在节点上添加 `data-gio-imp-track`、`data-gio-imp-attrs`属性，并分别对应 `track` 方法中的参数进行设置，参数规则参考[埋点事件](/docs/miniprogram/commonlyApi#6埋点事件track)。

#### 使用对象变量或 JSON 字符串赋值

```js
Page({
  data: {
    impAttrs: JSON.stringify({ type: 'hjh', name: 'yue' }),
  },
});
```

```html
<view
  class="growing_collect_imp"
  data-gio-imp-track="imp_picture_var"
  data-gio-imp-attrs="{{ impAttrs }}"
>
  监听的元素，必须有内容或额外样式来让节点有实际大小
</view>
<!-- or -->
<view
  class="growing_collect_imp"
  data-gio-imp-track="imp_picture_var"
  data-gio-imp-attrs='{ "type": "hjh", "name": "yue" }'
>
  监听的元素，必须有内容或额外样式来让节点有实际大小
</view>
```

提示：部分框架如 uniapp 编译时可能会将单引号编译成双引号导致编译失败

对应产生的`CUSTOM`事件相当于： ↓↓↓

```js
gdp('track', 'imp_picture_var', { type: 'hjh', name: 'yue' });
```

**3、** 如果您的曝光事件只需要统计一次或触发过于频繁导致曝光事件量过大，可以在节点上添加`data-gio-imp-type="once"`并设置唯一的`节点id`，来使得曝光逻辑变为单次上报。

```html
<view
  class="growing_collect_imp"
  id="imp_1"
  data-gio-imp-type="once"
  data-gio-imp-track="imp_picture_var"
  ...
>
  监听的元素，必须有内容或额外样式来让节点有实际大小
</view>
```

**4、** **`>= 4.6.2` 版本**推荐为同作用域下的曝光节点设置唯一 `id` 或 `data-gio-imp-key`，以启用稳定节点的轮次去重与 `stayDuration` 停留计时；未设置唯一标识的匿名节点在 `stayDuration > 0` 时无法计时会被跳过。如需将曝光事件复制到其他实例，可通过 `data-gio-imp-sendto="g1,g2"` 指定目标实例。

## 在自定义组件中使用曝光事件

在页面引用自定义组件中需要使用曝光事件时，请为自定义组件添加 **`growing_collect_imp_component`** 样式名。

#### 示例

```html
<!-- Page -->
<view>
  <my-component class="growing_collect_imp_component"></my-component>
</view>

<!-- Component -->
<view
  class="growing_collect_imp"
  data-gio-imp-track="imp_picture_var"
  data-gio-imp-attrs='{ "type": "hjh", "name": "yue" }'
  data-gio-imp-items='{ "key": "order_id", "id": "12345" }'
>
  自定义组件内的元素
</view>
```

## 手动更新半自动埋点监听

当您需要添加半自动埋点的节点是动态渲染时（例如根据接口数据渲染不同的内容），SDK 可能会因为无法感知节点渲染时机而失去对标记节点的监听。此时，您需要调用 `updateImpression` 手动更新 SDK 的监听来保证您的动态渲染节点能够被监听到。

#### 示例

```js
const { gdp } = global;
Page({
  data: {
    impData: [],
  },
  onShow() {
    // 这里通过一个Promise来模拟调用接口
    const getData = new Promise((resolve) => {
      setTimeout(() => {
        resolve({ name: 'Lily', age: 18 });
      }, 3000);
    });
    getData.then((result) => {
      this.setData({ impData: result }, () => {
        // 在setData回调中调用 updateImpression 即可
        gdp('updateImpression');
      });
    });
  },
});
```

**<font color="#FC5F3A">注意：</font>如果您是在自定义组件中为自定义组件更新曝光监听，请传入 `this`对象。**

#### 示例

```js
const { gdp } = global;
Component({
  lifetimes: {
    attached: function () {
      gdp('updateImpression', this);
    },
  },
});
```

## 曝光配置（比例与停留时长）

您可以在 `init` 的 `impressionTracking` 或注册插件时的 `options` 中配置以下参数（[参考文档](/docs/miniprogram/initSettings#impressiontracking)）：

- **`impressionScale`**：可见面积比例，取值 `0 ~ 1`，默认 `0`（出现正面积即可见；`1` 表示需完整可见）。
- **`stayDuration`**：最小连续可见停留时长，单位秒，默认 `0`。

```js
gdp('init', accountId, dataSourceId, appId, {
  impressionTracking: {
    impressionScale: 0.5,
    stayDuration: 1,
  },
});
```

**<font color="#FC5F3A">注意：</font>`impressionTracking` 及 `stayDuration` 需 SDK 与插件版本 >= 4.6.2 支持；旧版根级 `impressionScale`（>= 4.3.1）继续兼容，逐字段优先级为插件 `options` > `init.impressionTracking` > 旧根级 `impressionScale` > 默认值。**

## 注意

1、`data-gio-imp-attrs`允许接受一个 Object 或者 JSON.stringify 后的 Object 字符串，SDK 会自动尝试进行格式化，格式化失败时默认返回空对象。

2、被标记的节点必须有实际的大小，一个没有内容和样式的节点标记可能不会触发事件。

3、请勿在同一页面中大量标记半自动埋点浏览事件（如商品列表），可能会严重影响页面性能导致卡顿。
