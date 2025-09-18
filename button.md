# Button 按钮

按钮用于触发一个操作，如提交表单。

## 基础用法

基础的按钮用法。

```vue
<template>
  <view>
    <m-button>默认按钮</m-button>
    <m-button type="primary">主要按钮</m-button>
    <m-button type="success">成功按钮</m-button>
    <m-button type="warning">警告按钮</m-button>
    <m-button type="danger">危险按钮</m-button>
    <m-button type="info">信息按钮</m-button>
  </view>
</template>
```

## 渐变按钮

通过 `gradient` 属性可以设置渐变背景效果。

```vue
<template>
  <view>
    <m-button type="primary" gradient>渐变主要</m-button>
    <m-button type="success" gradient>渐变成功</m-button>
    <m-button type="warning" gradient>渐变警告</m-button>
    <m-button type="danger" gradient>渐变危险</m-button>
    <m-button type="info" gradient>渐变信息</m-button>
  </view>
</template>
```

## 朴素按钮

朴素按钮同样设置了不同的 `type` 属性对应的样式（可与 `plain` 属性组合使用），按钮背景变为白色。

```vue
<template>
  <view>
    <m-button plain>朴素按钮</m-button>
    <m-button type="primary" plain>主要按钮</m-button>
    <m-button type="success" plain>成功按钮</m-button>
    <m-button type="warning" plain>警告按钮</m-button>
    <m-button type="danger" plain>危险按钮</m-button>
  </view>
</template>
```

## 圆角按钮

通过 `round` 属性来设置圆角按钮。

```vue
<template>
  <view>
    <m-button round>圆角按钮</m-button>
    <m-button type="primary" round>主要按钮</m-button>
    <m-button type="success" round>成功按钮</m-button>
  </view>
</template>
```

## 禁用状态

按钮不可用状态。

```vue
<template>
  <view>
    <m-button disabled>默认按钮</m-button>
    <m-button type="primary" disabled>主要按钮</m-button>
  </view>
</template>
```

## 加载中

点击按钮后进行数据加载操作，在按钮上显示加载状态。

```vue
<template>
  <view>
    <m-button loading>加载中</m-button>
    <m-button type="primary" loading>加载中</m-button>
  </view>
</template>
```

## 不同尺寸

通过 `size` 属性可以设置按钮的尺寸，支持四种尺寸。

```vue
<template>
  <view>
    <m-button size="mini">迷你按钮</m-button>
    <m-button size="small">小型按钮</m-button>
    <m-button size="medium">中等按钮</m-button>
    <m-button size="large">大型按钮</m-button>
  </view>
</template>
```

## 块级按钮

通过 `block` 属性可以将按钮的宽度调整为其父元素的宽度。

```vue
<template>
  <view>
    <m-button type="primary" block>块级按钮</m-button>
  </view>
</template>
```

## 带图标按钮

通过 `icon` 属性来为按钮添加图标。

```vue
<template>
  <view>
    <m-button icon="icon-search">搜索</m-button>
    <m-button type="primary" icon="icon-edit">编辑</m-button>
    <m-button type="success" icon="icon-check">确认</m-button>
  </view>
</template>
```

## API

### Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| type | 按钮类型 | String | default / primary / success / warning / danger / info | default |
| size | 按钮尺寸 | String | mini / small / medium / large | medium |
| disabled | 是否禁用 | Boolean | true / false | false |
| loading | 是否加载中 | Boolean | true / false | false |
| plain | 是否朴素按钮 | Boolean | true / false | false |
| round | 是否圆角按钮 | Boolean | true / false | false |
| gradient | 是否渐变按钮 | Boolean | true / false | false |
| block | 是否块级按钮 | Boolean | true / false | false |
| icon | 图标类名 | String | - | - |

### Events

| 事件名称 | 说明 | 回调参数 |
|----------|------|----------|
| click | 点击按钮时触发 | event |

### Slots

| 名称 | 说明 |
|------|------|
| default | 按钮内容 |