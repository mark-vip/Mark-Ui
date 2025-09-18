# Countdown 倒计时

> 用于实时展示倒计时数值，支持毫秒精度

## 基本用法

通过 `time` 属性设置倒计时时长，单位为毫秒

```vue
<template>
  <view>
    <m-countdown :time="time" @finish="onFinish" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      time: 30 * 60 * 60 * 1000 // 30小时
    }
  },
  methods: {
    onFinish() {
      console.log('倒计时结束')
    }
  }
}
</script>
```

## 自定义格式

通过 `format` 属性设置倒计时文本的内容

```vue
<template>
  <view>
    <!-- 显示天数 -->
    <m-countdown :time="time" format="DD 天 HH 时 mm 分 ss 秒" />
    
    <!-- 显示小时 -->
    <m-countdown :time="time" format="HH:mm:ss" />
    
    <!-- 显示毫秒 -->
    <m-countdown :time="time" format="mm:ss:SSS" />
  </view>
</template>
```

## 毫秒级渲染

倒计时默认每秒渲染一次，设置 `millisecond` 属性可以开启毫秒级渲染

```vue
<template>
  <m-countdown 
    :time="time" 
    millisecond 
    format="HH:mm:ss:SSS" 
  />
</template>
```

## 自定义样式

通过 `custom-style` 属性设置自定义样式

```vue
<template>
  <m-countdown 
    :time="time"
    :custom-style="{
      color: '#ff6900',
      fontSize: '20px',
      fontWeight: 'bold'
    }"
  />
</template>
```

## 手动控制

通过 ref 获取到组件实例，可以调用 `start`、`pause`、`reset` 方法

```vue
<template>
  <view>
    <m-countdown 
      ref="countdown"
      :time="time" 
      :auto-start="false"
      format="mm:ss"
    />
    <button @click="start">开始</button>
    <button @click="pause">暂停</button>
    <button @click="reset">重置</button>
  </view>
</template>

<script>
export default {
  data() {
    return {
      time: 3 * 1000
    }
  },
  methods: {
    start() {
      this.$refs.countdown.start()
    },
    pause() {
      this.$refs.countdown.pause()
    },
    reset() {
      this.$refs.countdown.reset()
    }
  }
}
</script>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| time | 倒计时时长，单位毫秒 | Number | 0 |
| format | 时间格式 | String | HH:mm:ss |
| auto-start | 是否自动开始倒计时 | Boolean | true |
| millisecond | 是否开启毫秒级渲染 | Boolean | false |
| custom-style | 自定义样式 | Object | - |

### format 格式

| 格式 | 说明 |
|------|------|
| DD | 天数 |
| HH | 小时 |
| mm | 分钟 |
| ss | 秒数 |
| SSS | 毫秒 |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| finish | 倒计时结束时触发 | - |
| change | 倒计时变化时触发 | timeData: Object |

### Methods

| 方法名 | 说明 | 参数 |
|--------|------|------|
| start | 开始倒计时 | - |
| pause | 暂停倒计时 | - |
| reset | 重置倒计时 | - |