# Tag 标签

> 用于标记关键词和概括主要内容

## 基本用法

通过 `type` 属性控制标签颜色

```vue
<template>
  <view>
    <m-tag type="primary">标签</m-tag>
    <m-tag type="success">标签</m-tag>
    <m-tag type="danger">标签</m-tag>
    <m-tag type="warning">标签</m-tag>
  </view>
</template>
```

## 空心样式

设置 `plain` 属性设置为空心样式

```vue
<template>
  <view>
    <m-tag plain type="primary">标签</m-tag>
    <m-tag plain type="success">标签</m-tag>
    <m-tag plain type="danger">标签</m-tag>
    <m-tag plain type="warning">标签</m-tag>
  </view>
</template>
```

## 圆角样式

通过 `round` 设置为圆角样式

```vue
<template>
  <view>
    <m-tag round type="primary">标签</m-tag>
    <m-tag round type="success">标签</m-tag>
    <m-tag round type="danger">标签</m-tag>
    <m-tag round type="warning">标签</m-tag>
  </view>
</template>
```

## 标记样式

通过 `mark` 设置为标记样式(半圆角)

```vue
<template>
  <view>
    <m-tag mark type="primary">标签</m-tag>
    <m-tag mark type="success">标签</m-tag>
    <m-tag mark type="danger">标签</m-tag>
    <m-tag mark type="warning">标签</m-tag>
  </view>
</template>
```

## 可关闭标签

添加 `closeable` 属性表示标签是可关闭的，关闭标签时会触发 `close` 事件，在 `close` 事件的回调函数中，可以执行隐藏标签的逻辑

```vue
<template>
  <view>
    <m-tag 
      v-if="show.primary"
      closeable 
      size="medium" 
      type="primary"
      @close="close('primary')"
    >
      标签
    </m-tag>
    <m-tag 
      v-if="show.success"
      closeable 
      size="medium" 
      type="success"
      @close="close('success')"
    >
      标签
    </m-tag>
  </view>
</template>

<script>
export default {
  data() {
    return {
      show: {
        primary: true,
        success: true
      }
    }
  },
  methods: {
    close(type) {
      this.show[type] = false
    }
  }
}
</script>
```

## 标签大小

通过 `size` 属性调整标签大小

```vue
<template>
  <view>
    <m-tag type="primary">标签</m-tag>
    <m-tag type="primary" size="medium">标签</m-tag>
    <m-tag type="primary" size="large">标签</m-tag>
  </view>
</template>
```

## 自定义颜色

通过 `color` 和 `text-color` 属性设置标签颜色

```vue
<template>
  <view>
    <m-tag color="#7232dd">标签</m-tag>
    <m-tag color="#ffe1e1" text-color="#ad0000">标签</m-tag>
    <m-tag color="#7232dd" plain>标签</m-tag>
  </view>
</template>
```

## 点击事件

通过 `click` 事件可以监听到标签点击

```vue
<template>
  <view>
    <m-tag type="primary" @click="onClick">标签</m-tag>
  </view>
</template>

<script>
export default {
  methods: {
    onClick() {
      console.log('标签被点击')
    }
  }
}
</script>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| type | 类型，可选值为 `primary` `success` `danger` `warning` | String | default |
| size | 大小，可选值为 `large` `medium` | String | - |
| color | 标签颜色 | String | - |
| plain | 是否为空心样式 | Boolean | false |
| round | 是否为圆角样式 | Boolean | false |
| mark | 是否为标记样式 | Boolean | false |
| text-color | 文本颜色，优先级高于 `color` 属性 | String | white |
| closeable | 是否为可关闭标签 | Boolean | false |

### Slots

| 名称 | 说明 |
|------|------|
| default | 标签显示内容 |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击时触发 | event: Event |
| close | 关闭标签时触发 | - |