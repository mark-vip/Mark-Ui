# Progress 进度条

> 用于展示操作进度，告知用户当前状态和预期

## 基本用法

进度条的默认样式

```vue
<template>
  <view>
    <m-progress :percentage="50" />
  </view>
</template>
```

## 线条粗细

通过 `stroke-width` 属性来设置进度条的高度

```vue
<template>
  <view>
    <m-progress :percentage="50" :stroke-width="6" />
    <m-progress :percentage="50" :stroke-width="8" />
    <m-progress :percentage="50" :stroke-width="10" />
  </view>
</template>
```

## 百分比内显

百分比不占用额外控件，适用于文件上传等场景

```vue
<template>
  <view>
    <m-progress :percentage="70" :text-inside="true" :stroke-width="18" />
    <m-progress :percentage="100" :text-inside="true" :stroke-width="18" />
  </view>
</template>
```

## 自定义颜色

可以通过 `color` 设置进度条的颜色，`color` 可以接受颜色字符串，函数和数组

```vue
<template>
  <view>
    <m-progress :percentage="percentage" :color="customColor" />
    <m-progress :percentage="percentage" :color="customColorMethod" />
    <m-progress :percentage="percentage" :color="customColors" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      percentage: 20,
      customColor: '#409eff',
      customColors: [
        {color: '#f56c6c', percentage: 20},
        {color: '#e6a23c', percentage: 40},
        {color: '#5cb87a', percentage: 60},
        {color: '#1989fa', percentage: 80},
        {color: '#6f7ad3', percentage: 100}
      ]
    }
  },
  computed: {
    customColorMethod() {
      return (percentage) => {
        if (percentage < 30) {
          return '#909399'
        } else if (percentage < 70) {
          return '#e6a23c'
        } else {
          return '#67c23a'
        }
      }
    }
  }
}
</script>
```

## 环形进度条

通过 `type` 属性来指定使用环形进度条

```vue
<template>
  <view>
    <m-progress type="circle" :percentage="0" />
    <m-progress type="circle" :percentage="25" />
    <m-progress type="circle" :percentage="100" color="#67c23a" />
  </view>
</template>
```

## 仪表盘形进度条

通过 `type` 属性来指定使用仪表盘形进度条

```vue
<template>
  <view>
    <m-progress 
      type="dashboard" 
      :percentage="percentage" 
      :color="colors"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      percentage: 80,
      colors: [
        {color: '#f56c6c', percentage: 20},
        {color: '#e6a23c', percentage: 40},
        {color: '#5cb87a', percentage: 60},
        {color: '#1989fa', percentage: 80},
        {color: '#6f7ad3', percentage: 100}
      ]
    }
  }
}
</script>
```

## 动画效果

设置 `show-animation` 属性开启动画效果

```vue
<template>
  <view>
    <m-progress 
      :percentage="percentage" 
      show-animation
    />
    <button @click="increase">增加</button>
    <button @click="decrease">减少</button>
  </view>
</template>

<script>
export default {
  data() {
    return {
      percentage: 20
    }
  },
  methods: {
    increase() {
      this.percentage += 10
      if (this.percentage > 100) {
        this.percentage = 100
      }
    },
    decrease() {
      this.percentage -= 10
      if (this.percentage < 0) {
        this.percentage = 0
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
| percentage | 百分比 | Number | 0 |
| type | 进度条类型 | String | line |
| stroke-width | 进度条的宽度，单位 px | Number | 6 |
| text-inside | 进度条显示文字内置在进度条内 | Boolean | false |
| status | 进度条当前状态 | String | - |
| color | 进度条背景色 | String/Function/Array | #409EFF |
| width | 环形进度条画布宽度 | Number | 126 |
| show-text | 是否显示进度数值或状态图标 | Boolean | true |
| stroke-linecap | circle/dashboard 类型路径两端的形状 | String | round |
| format | 指定进度条文字内容 | Function | - |
| show-animation | 是否开启动画 | Boolean | false |

### type 可选值

| 值 | 说明 |
|------|------|
| line | 线形进度条 |
| circle | 环形进度条 |
| dashboard | 仪表盘形进度条 |

### status 可选值

| 值 | 说明 |
|------|------|
| success | 成功 |
| exception | 异常 |
| warning | 警告 |

### stroke-linecap 可选值

| 值 | 说明 |
|------|------|
| butt | 直角 |
| round | 圆角 |
| square | 正方形 |