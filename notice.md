# Notice 通知栏

> 用于循环播放展示一组消息通知

## 基本用法

通过 `text` 属性设置通知栏的内容

```vue
<template>
  <view>
    <m-notice text="这是一条通知消息" />
  </view>
</template>
```

## 滚动播放

通知栏的内容长度溢出时会自动开启滚动播放

```vue
<template>
  <m-notice text="这是一条很长的通知消息，当文字内容超出通知栏宽度时，会自动开启滚动播放" />
</template>
```

## 多行展示

文字较长时，可以通过设置 `wrapable` 属性来开启多行展示

```vue
<template>
  <m-notice 
    wrapable
    text="这是一条很长的通知消息，当文字内容超出通知栏宽度时，可以开启多行展示"
  />
</template>
```

## 通知栏模式

通过 `mode` 属性设置通知栏模式

```vue
<template>
  <view>
    <!-- 默认模式 -->
    <m-notice text="默认模式的通知栏" />
    
    <!-- 可关闭模式 -->
    <m-notice 
      mode="closeable" 
      text="可关闭模式的通知栏"
      @close="onClose"
    />
    
    <!-- 链接模式 -->
    <m-notice 
      mode="link" 
      text="链接模式的通知栏"
      @click="onClick"
    />
  </view>
</template>

<script>
export default {
  methods: {
    onClose() {
      console.log('通知栏关闭')
    },
    onClick() {
      console.log('通知栏点击')
    }
  }
}
</script>
```

## 自定义样式

通过 `color` 和 `background` 属性设置文字颜色和背景色

```vue
<template>
  <view>
    <m-notice 
      text="自定义颜色的通知栏"
      color="#1989fa"
      background="#ecf9ff"
    />
  </view>
</template>
```

## 自定义图标

通过 `left-icon` 属性设置左侧图标

```vue
<template>
  <view>
    <m-notice 
      text="带图标的通知栏"
      left-icon="volume-o"
    />
    
    <m-notice 
      text="自定义图标颜色"
      left-icon="info-o"
      color="#1989fa"
    />
  </view>
</template>
```

## 垂直滚动

搭配 NoticeBar 的 `scrollable` 属性，可以实现垂直滚动的效果

```vue
<template>
  <m-notice 
    :scrollable="false"
    :text="text"
  >
    <view class="notice-swipe">
      <swiper 
        :autoplay="true"
        :interval="3000"
        :duration="500"
        vertical
        circular
      >
        <swiper-item v-for="(item, index) in list" :key="index">
          <view class="swipe-item">{{ item }}</view>
        </swiper-item>
      </swiper>
    </view>
  </m-notice>
</template>

<script>
export default {
  data() {
    return {
      list: [
        '通知内容 1',
        '通知内容 2',
        '通知内容 3'
      ]
    }
  }
}
</script>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| mode | 通知栏模式 | String | - |
| text | 通知文本内容 | String | - |
| color | 通知文本颜色 | String | #ed6a0c |
| background | 滚动条背景 | String | #fffbe8 |
| left-icon | 左侧图标名称 | String | - |
| delay | 动画延迟时间 (s) | Number | 1 |
| speed | 滚动速率 (px/s) | Number | 60 |
| scrollable | 是否开启滚动播放 | Boolean | - |
| wrapable | 是否开启文本换行 | Boolean | false |

### mode 可选值

| 值 | 说明 |
|------|------|
| closeable | 可关闭 |
| link | 链接 |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击通知栏时触发 | event: Event |
| close | 关闭通知栏时触发 | event: Event |
| replay | 每当滚动栏重新开始滚动时触发 | - |

### Slots

| 名称 | 说明 |
|------|------|
| default | 通知文本内容 |
| left-icon | 自定义左侧图标 |
| right-icon | 自定义右侧图标 |