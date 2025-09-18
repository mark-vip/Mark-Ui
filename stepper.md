# Stepper 步进器

> 步进器由增加按钮、减少按钮和输入框组成，用于在一定范围内输入、调整数字

## 基本用法

通过 `v-model` 绑定输入值，可以通过 `change` 事件监听到输入值的变化

```vue
<template>
  <view>
    <m-stepper v-model="value" @change="onChange" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: 1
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

## 步长设置

通过 `step` 属性设置每次点击时改变的值，默认为 1

```vue
<template>
  <m-stepper v-model="value" step="2" />
</template>
```

## 限制输入范围

通过 `min` 和 `max` 属性限制输入值的范围

```vue
<template>
  <m-stepper v-model="value" min="5" max="40" />
</template>
```

## 限制输入整数

设置 `integer` 属性后，输入框将限制只能输入整数

```vue
<template>
  <m-stepper v-model="value" integer />
</template>
```

## 禁用状态

通过设置 `disabled` 属性来禁用步进器，禁用状态下无法点击按钮或修改输入框

```vue
<template>
  <m-stepper v-model="value" disabled />
</template>
```

## 禁用输入框

通过设置 `disable-input` 属性来禁用输入框，此时无法通过输入框输入内容

```vue
<template>
  <m-stepper v-model="value" disable-input />
</template>
```

## 固定小数位数

通过设置 `decimal-length` 属性可以保留固定的小数位数

```vue
<template>
  <m-stepper v-model="value" step="0.2" :decimal-length="1" />
</template>
```

## 自定义大小

通过 `input-width` 属性设置输入框宽度，通过 `button-size` 属性设置按钮大小和输入框高度

```vue
<template>
  <m-stepper 
    v-model="value" 
    input-width="40px" 
    button-size="32px" 
  />
</template>
```

## 异步变更

通过 `before-change` 属性可以在输入值变化前进行校验和拦截

```vue
<template>
  <view>
    <m-stepper 
      v-model="value" 
      :before-change="beforeChange"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: 1
    }
  },
  methods: {
    beforeChange(value) {
      uni.showModal({
        title: '提示',
        content: `是否将值修改为 ${value}`,
        success: (res) => {
          if (res.confirm) {
            this.value = value
          }
        }
      })
      return false
    }
  }
}
</script>
```

## 圆角风格

将 `theme` 设置为 `round` 来展示圆角风格的步进器

```vue
<template>
  <m-stepper v-model="value" theme="round" button-size="22" disable-input />
</template>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| v-model | 当前输入的值 | Number / String | - |
| min | 最小值 | Number / String | 1 |
| max | 最大值 | Number / String | - |
| default-value | 初始值，当 v-model 为空时生效 | Number / String | 1 |
| step | 步长，每次点击时改变的值 | Number / String | 1 |
| name | 标识符，可以在 change 事件回调参数中获取 | Number / String | - |
| integer | 是否只允许输入整数 | Boolean | false |
| disabled | 是否禁用步进器 | Boolean | false |
| disable-plus | 是否禁用增加按钮 | Boolean | false |
| disable-minus | 是否禁用减少按钮 | Boolean | false |
| disable-input | 是否禁用输入框 | Boolean | false |
| before-change | 输入值变化前的回调函数，返回 false 可阻止输入，支持返回 Promise | Function | - |
| button-size | 按钮大小以及输入框高度，默认单位为 px | Number / String | 28px |
| input-width | 输入框宽度，默认单位为 px | Number / String | 32px |
| decimal-length | 固定显示的小数位数 | Number / String | - |
| theme | 样式风格，可选值为 `round` | String | - |
| placeholder | 输入框占位提示文字 | String | - |
| allow-empty | 是否允许输入的值为空 | Boolean | false |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| change | 当绑定值变化时触发的事件 | value: 当前输入的值, detail: 额外信息，包含 name 的字段 |
| overlimit | 点击不可用的按钮时触发 | - |
| plus | 点击增加按钮时触发 | - |
| minus | 点击减少按钮时触发 | - |
| focus | 输入框聚焦时触发 | event: Event |
| blur | 输入框失焦时触发 | event: Event |