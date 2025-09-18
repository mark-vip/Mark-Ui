# Steps 步骤条

> 用于展示操作流程的各个环节，让用户了解当前的操作在整体流程中的位置

## 基本用法

`active` 属性表示当前步骤的索引，从 0 开始计数

```vue
<template>
  <view>
    <m-steps :active="active">
      <m-step>买家下单</m-step>
      <m-step>商家接单</m-step>
      <m-step>买家提货</m-step>
      <m-step>交易完成</m-step>
    </m-steps>
  </view>
</template>

<script>
export default {
  data() {
    return {
      active: 1
    }
  }
}
</script>
```

## 自定义样式

可以通过 `active-icon` 和 `active-color` 属性设置激活状态下的图标和颜色

```vue
<template>
  <m-steps :active="active" active-icon="success" active-color="#38f">
    <m-step>买家下单</m-step>
    <m-step>商家接单</m-step>
    <m-step>买家提货</m-step>
    <m-step>交易完成</m-step>
  </m-steps>
</template>
```

## 竖向步骤条

可以通过设置 `direction` 属性来改变步骤条的显示方向

```vue
<template>
  <m-steps :active="active" direction="vertical">
    <m-step>
      <text>【城市】物流状态1</text>
      <text>2016-07-12 12:40</text>
    </m-step>
    <m-step>
      <text>【城市】物流状态2</text>
      <text>2016-07-11 10:00</text>
    </m-step>
    <m-step>
      <text>快件已发货</text>
      <text>2016-07-10 09:30</text>
    </m-step>
  </m-steps>
</template>
```

## 自定义图标

可以通过插槽来自定义图标

```vue
<template>
  <m-steps :active="active">
    <m-step>
      买家下单
      <template #active-icon>
        <m-icon name="service" />
      </template>
      <template #inactive-icon>
        <m-icon name="service-o" />
      </template>
    </m-step>
    <m-step>商家接单</m-step>
    <m-step>买家提货</m-step>
    <m-step>交易完成</m-step>
  </m-steps>
</template>
```

## 步骤状态

可以设置 `finish-icon` 属性来自定义已完成步骤对应的底部图标，也可以设置 `error-icon` 属性来自定义失败步骤对应的底部图标

```vue
<template>
  <m-steps :active="active" finish-icon="like-o">
    <m-step>买家下单</m-step>
    <m-step>商家接单</m-step>
    <m-step status="error">买家提货</m-step>
    <m-step>交易完成</m-step>
  </m-steps>
</template>
```

## 点击步骤

设置 `clickable` 属性后，点击步骤时会触发 `click-step` 事件

```vue
<template>
  <view>
    <m-steps :active="active" clickable @click-step="onClickStep">
      <m-step>买家下单</m-step>
      <m-step>商家接单</m-step>
      <m-step>买家提货</m-step>
      <m-step>交易完成</m-step>
    </m-steps>
  </view>
</template>

<script>
export default {
  data() {
    return {
      active: 1
    }
  },
  methods: {
    onClickStep(index) {
      this.active = index
    }
  }
}
</script>
```

## API

### Steps Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| active | 当前步骤对应的索引值 | Number / String | 0 |
| direction | 步骤条方向，可选值为 `vertical` | String | horizontal |
| active-color | 激活状态颜色 | String | #07c160 |
| inactive-color | 未激活状态颜色 | String | #969799 |
| active-icon | 激活状态底部图标 | String | checked |
| inactive-icon | 未激活状态底部图标 | String | - |
| finish-icon | 已完成步骤对应的底部图标，优先级高于 `inactive-icon` | String | - |
| error-icon | 失败步骤对应的底部图标，优先级高于 `inactive-icon` | String | - |
| clickable | 是否开启点击步骤的功能 | Boolean | false |

### Step Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| text | 流程步骤的描述信息 | String | - |
| icon | 自定义图标，优先级高于 `active-icon` | String | - |
| status | 当前步骤的状态，可选值为 `error` | String | - |

### Steps Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click-step | 点击步骤的标题或图标时触发 | index: 步骤对应的索引值 |

### Steps Slots

| 名称 | 说明 |
|------|------|
| default | 默认插槽 |

### Step Slots

| 名称 | 说明 |
|------|------|
| default | 步骤内容 |
| active-icon | 自定义激活状态图标 |
| inactive-icon | 自定义未激活状态图标 |