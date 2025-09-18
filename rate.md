# Rate 评分

> 用于对事物进行评级操作

## 基本用法

通过 `v-model` 来绑定当前评分值

```vue
<template>
  <view>
    <m-rate v-model="value" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: 3
    }
  }
}
</script>
```

## 自定义图标

通过 `icon` 属性设置选中时的图标，`void-icon` 属性设置未选中时的图标

```vue
<template>
  <view>
    <m-rate 
      v-model="value" 
      icon="like" 
      void-icon="like-o"
    />
  </view>
</template>
```

## 自定义样式

通过 `size` 属性设置图标大小，`color` 属性设置选中时的颜色，`void-color` 属性设置未选中时的颜色

```vue
<template>
  <view>
    <m-rate 
      v-model="value"
      :size="25"
      color="#ffd21e"
      void-icon="star"
      void-color="#eee"
    />
  </view>
</template>
```

## 半星

设置 `allow-half` 属性后可以选中半星

```vue
<template>
  <m-rate 
    v-model="value" 
    allow-half
  />
</template>

<script>
export default {
  data() {
    return {
      value: 2.5
    }
  }
}
</script>
```

## 自定义数量

通过 `count` 属性设置评分总数

```vue
<template>
  <m-rate 
    v-model="value" 
    :count="6"
  />
</template>
```

## 禁用状态

通过 `disabled` 属性来禁用评分

```vue
<template>
  <m-rate 
    v-model="value" 
    disabled
  />
</template>
```

## 只读状态

通过 `readonly` 属性将评分设置为只读状态

```vue
<template>
  <m-rate 
    v-model="value" 
    readonly
  />
</template>
```

## 只读状态显示小数

设置 `readonly` 和 `allow-half` 属性后，Rate 组件可以展示任意小数结果

```vue
<template>
  <m-rate 
    v-model="value" 
    readonly 
    allow-half
  />
</template>

<script>
export default {
  data() {
    return {
      value: 3.3
    }
  }
}
</script>
```

## 自定义颜色

可以通过传入数组的方式来定义图标选中时的颜色

```vue
<template>
  <m-rate 
    v-model="value"
    :colors="['#ffd21e', '#ff6034', '#ee0a24']"
  />
</template>
```

## 监听 change 事件

评分变化时，会触发 `change` 事件

```vue
<template>
  <m-rate 
    v-model="value" 
    @change="onChange"
  />
</template>

<script>
export default {
  data() {
    return {
      value: 3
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

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| v-model | 当前分值 | Number | - |
| count | 图标总数 | Number | 5 |
| size | 图标大小，默认单位为 px | Number / String | 20px |
| gutter | 图标间距，默认单位为 px | Number / String | 4px |
| color | 选中时的颜色 | String | #ee0a24 |
| void-color | 未选中时的颜色 | String | #c8c9cc |
| disabled-color | 禁用时的颜色 | String | #c8c9cc |
| icon | 选中时的图标名称 | String | star |
| void-icon | 未选中时的图标名称 | String | star-o |
| icon-prefix | 图标类名前缀 | String | van-icon |
| allow-half | 是否允许半选 | Boolean | false |
| readonly | 是否为只读状态 | Boolean | false |
| disabled | 是否禁用评分 | Boolean | false |
| touchable | 是否可以通过滑动手势选择评分 | Boolean | true |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| change | 当前分值变化时触发的事件 | 当前分值 |