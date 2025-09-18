# Slider 滑块

> 滑动输入条，用于在给定的范围内选择一个值

## 基本用法

```vue
<template>
  <view>
    <m-slider v-model="value" @change="onChange" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: 50
    }
  },
  methods: {
    onChange(value) {
      console.log('当前值：', value)
    }
  }
}
</script>
```

## 双滑块

添加 `range` 属性就可以开启双滑块模式，确保 `value` 的值是一个数组

```vue
<template>
  <view>
    <m-slider v-model="value" range @change="onChange" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: [10, 50]
    }
  },
  methods: {
    onChange(value) {
      console.log('当前值：', value)
    }
  }
}
</script>
```

## 指定选择范围

```vue
<template>
  <m-slider v-model="value" :min="-50" :max="50" />
</template>
```

## 禁用

```vue
<template>
  <m-slider v-model="value" disabled />
</template>
```

## 指定步长

```vue
<template>
  <m-slider v-model="value" :step="10" />
</template>
```

## 自定义样式

```vue
<template>
  <view>
    <m-slider
      v-model="value"
      bar-height="4px"
      button-size="20px"
      active-color="#ee0a24"
      inactive-color="#dcdee0"
    />
  </view>
</template>
```

## 自定义按钮

```vue
<template>
  <view>
    <m-slider v-model="value" active-color="#ee0a24">
      <template #button>
        <view class="custom-button">{{ value }}</view>
      </template>
    </m-slider>
  </view>
</template>

<style>
.custom-button {
  width: 26px;
  color: #fff;
  font-size: 10px;
  line-height: 18px;
  text-align: center;
  background-color: #ee0a24;
  border-radius: 100px;
}
</style>
```

## 垂直方向

设置 `vertical` 属性后，滑块会垂直展示，且高度为 100% 父元素高度

```vue
<template>
  <view style="height: 150px; padding-left: 30px;">
    <m-slider v-model="value" vertical @change="onChange" />
  </view>
</template>
```

## 显示刻度

设置 `marks` 属性可以在滑块上显示刻度

```vue
<template>
  <view>
    <m-slider 
      v-model="value" 
      :marks="marks"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: 60,
      marks: {
        0: '0°C',
        20: '20°C',
        40: '40°C',
        60: '60°C',
        80: '80°C',
        100: '100°C'
      }
    }
  }
}
</script>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| v-model | 当前进度百分比 | Number / Array | 0 |
| max | 最大值 | Number / String | 100 |
| min | 最小值 | Number / String | 0 |
| step | 步长 | Number / String | 1 |
| bar-height | 进度条高度，默认单位为 px | Number / String | 2px |
| button-size | 滑块按钮大小，默认单位为 px | Number / String | 24px |
| active-color | 进度条激活态颜色 | String | #1989fa |
| inactive-color | 进度条非激活态颜色 | String | #e5e5e5 |
| range | 是否开启双滑块模式 | Boolean | false |
| reverse | 是否将进度条反转 | Boolean | false |
| disabled | 是否禁用滑块 | Boolean | false |
| readonly | 是否为只读状态，只读状态下无法修改滑块的值 | Boolean | false |
| vertical | 是否垂直展示 | Boolean | false |
| marks | 刻度标示，key 的类型必须为 Number 且取值在闭区间 [min, max] 内 | Object | - |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| input | 进度变化且结束拖动后触发 | value: 当前进度 |
| change | 进度变化且结束拖动后触发 | value: 当前进度 |
| drag-start | 开始拖动时触发 | - |
| drag-end | 结束拖动时触发 | - |

### Slots

| 名称 | 说明 |
|------|------|
| button | 自定义滑动按钮 |