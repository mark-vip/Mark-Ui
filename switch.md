# Switch 开关

表示两种相互对立的状态间的切换，多用于触发「开/关」。

## 功能特点

- 支持自定义开关颜色
- 支持自定义开关文字
- 支持多种尺寸
- 支持自定义开关值
- 支持禁用状态
- 平滑的动画效果

## 基础用法

绑定 `v-model` 到一个 `Boolean` 类型的变量。

```vue
<template>
  <view>
    <m-switch v-model="value" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: false
    }
  }
}
</script>
```

## 文字描述

使用 `active-text` 属性与 `inactive-text` 属性来设置开关的文字描述。

```vue
<template>
  <view>
    <m-switch 
      v-model="value" 
      active-text="开启" 
      inactive-text="关闭"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: false
    }
  }
}
</script>
```

## 自定义颜色

使用 `active-color` 属性与 `inactive-color` 属性来设置开关的背景色。

```vue
<template>
  <view>
    <m-switch 
      v-model="value" 
      active-color="#13ce66" 
      inactive-color="#ff4949"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: false
    }
  }
}
</script>
```

## 扩展的 value 类型

设置 `active-value` 和 `inactive-value` 属性，接受 `Boolean`、`String` 或 `Number` 类型的值。

```vue
<template>
  <view>
    <m-switch 
      v-model="value" 
      active-value="100" 
      inactive-value="0"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: '0'
    }
  }
}
</script>
```

## 不同尺寸

使用 `size` 属性来设置开关的尺寸。

```vue
<template>
  <view>
    <m-switch v-model="value" size="small" />
    <m-switch v-model="value" size="medium" />
    <m-switch v-model="value" size="large" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: false
    }
  }
}
</script>
```

## 自定义宽度

使用 `width` 属性来设置开关的宽度。

```vue
<template>
  <view>
    <m-switch v-model="value" :width="60" />
    <m-switch v-model="value" :width="100" />
    <m-switch v-model="value" :width="120" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: false
    }
  }
}
</script>
```

## 禁用状态

设置 `disabled` 属性，接受一个 `Boolean`，设置 `true` 即可禁用。

```vue
<template>
  <view>
    <m-switch v-model="value" disabled />
    <m-switch v-model="value2" disabled />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: true,
      value2: false
    }
  }
}
</script>
```

## 带文字的开关

可以在开关内部显示文字。

```vue
<template>
  <view>
    <m-switch 
      v-model="value" 
      active-text="ON" 
      inactive-text="OFF"
      :width="120"
    />
    
    <m-switch 
      v-model="value2" 
      active-text="是" 
      inactive-text="否"
      :width="100"
      active-color="#13ce66"
      inactive-color="#ff4949"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: true,
      value2: false
    }
  }
}
</script>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 | 可选值 |
|------|------|------|--------|--------|
| value / v-model | 绑定值 | Boolean | false | - |
| disabled | 是否禁用 | Boolean | false | - |
| width | 开关的宽度 | String/Number | 80 | - |
| active-color | 激活时的颜色 | String | #1890ff | - |
| inactive-color | 未激活时的颜色 | String | #ddd | - |
| active-text | 激活时的文字 | String | - | - |
| inactive-text | 未激活时的文字 | String | - | - |
| active-value | 激活时的值 | Boolean/String/Number | true | - |
| inactive-value | 未激活时的值 | Boolean/String/Number | false | - |
| size | 开关的大小 | String | medium | small/medium/large |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| change | 开关状态发生变化时的回调函数 | 新状态的值 |

## 样式变量

```scss
// 开关高度
$switch-height-small: 36rpx;
$switch-height-medium: 44rpx;
$switch-height-large: 52rpx;

// 按钮尺寸
$switch-button-small: 28rpx;
$switch-button-medium: 36rpx;
$switch-button-large: 44rpx;

// 文字大小
$switch-text-small: 20rpx;
$switch-text-medium: 24rpx;
$switch-text-large: 28rpx;

// 默认颜色
$switch-active-color: #1890ff;
$switch-inactive-color: #ddd;
$switch-disabled-color: #f5f5f5;
```

## 注意事项

1. 开关的宽度应该根据内容文字长度合理设置
2. 带文字的开关建议使用较大的宽度以确保文字显示完整
3. 禁用状态下开关不可点击且样式会变灰
4. 开关值可以是布尔值、字符串或数字类型
5. 动画效果使用 CSS transition 实现，确保流畅的用户体验