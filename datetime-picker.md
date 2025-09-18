# DatetimePicker 日期时间选择器

> 用于选择日期和时间，支持多种选择模式

## 基本用法

通过 `v-model` 绑定当前选中的时间

```vue
<template>
  <view>
    <m-datetime-picker 
      v-model="currentDate"
      @confirm="onConfirm"
      @cancel="onCancel"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      currentDate: new Date()
    }
  },
  methods: {
    onConfirm(value) {
      console.log('选择的时间：', value)
    },
    onCancel() {
      console.log('取消选择')
    }
  }
}
</script>
```

## 选择器类型

通过 `type` 属性来设置选择器类型

```vue
<template>
  <view>
    <!-- 日期选择 -->
    <m-datetime-picker 
      v-model="date" 
      type="date"
      title="选择日期"
    />
    
    <!-- 时间选择 -->
    <m-datetime-picker 
      v-model="time" 
      type="time"
      title="选择时间"
    />
    
    <!-- 日期时间选择 -->
    <m-datetime-picker 
      v-model="datetime" 
      type="datetime"
      title="选择日期时间"
    />
    
    <!-- 年月选择 -->
    <m-datetime-picker 
      v-model="yearMonth" 
      type="year-month"
      title="选择年月"
    />
  </view>
</template>
```

## 自定义选项

可以通过 `min-date` 和 `max-date` 属性来设置可选的最小和最大时间

```vue
<template>
  <m-datetime-picker 
    v-model="currentDate"
    type="date"
    :min-date="minDate"
    :max-date="maxDate"
  />
</template>

<script>
export default {
  data() {
    return {
      currentDate: new Date(),
      minDate: new Date(2020, 0, 1),
      maxDate: new Date(2025, 11, 31)
    }
  }
}
</script>
```

## 自定义格式

通过 `formatter` 属性可以对选项的文字进行格式化

```vue
<template>
  <m-datetime-picker 
    v-model="currentDate"
    type="date"
    :formatter="formatter"
  />
</template>

<script>
export default {
  data() {
    return {
      currentDate: new Date()
    }
  },
  methods: {
    formatter(type, value) {
      if (type === 'year') {
        return `${value}年`
      }
      if (type === 'month') {
        return `${value}月`
      }
      if (type === 'day') {
        return `${value}日`
      }
      return value
    }
  }
}
</script>
```

## 过滤选项

通过 `filter` 属性可以过滤选项

```vue
<template>
  <m-datetime-picker 
    v-model="currentDate"
    type="time"
    :filter="filter"
  />
</template>

<script>
export default {
  data() {
    return {
      currentDate: new Date()
    }
  },
  methods: {
    filter(type, values) {
      if (type === 'minute') {
        return values.filter(value => value % 5 === 0)
      }
      return values
    }
  }
}
</script>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| v-model | 当前选中的时间 | Date | - |
| type | 选择器类型 | String | datetime |
| title | 顶部栏标题 | String | - |
| min-date | 可选的最小时间 | Date | 十年前 |
| max-date | 可选的最大时间 | Date | 十年后 |
| formatter | 选项格式化函数 | Function | - |
| filter | 选项过滤函数 | Function | - |
| show-toolbar | 是否显示顶部栏 | Boolean | true |
| confirm-button-text | 确认按钮文字 | String | 确认 |
| cancel-button-text | 取消按钮文字 | String | 取消 |

### type 可选值

| 值 | 说明 |
|------|------|
| date | 日期选择 |
| time | 时间选择 |
| datetime | 日期时间选择 |
| year-month | 年月选择 |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| confirm | 点击确认按钮时触发 | value: Date |
| cancel | 点击取消按钮时触发 | - |
| change | 选项改变时触发 | value: Date |

### Methods

| 方法名 | 说明 | 参数 |
|--------|------|------|
| getPicker | 获取选择器实例 | - |