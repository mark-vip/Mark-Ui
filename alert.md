# Alert 警告

用于页面中展示重要的提示信息。

## 基础用法

基础的警告提示，有四种不同的类型。

```vue
<template>
  <view>
    <m-alert title="成功提示" type="success"></m-alert>
    <m-alert title="消息提示" type="info"></m-alert>
    <m-alert title="警告提示" type="warning"></m-alert>
    <m-alert title="错误提示" type="error"></m-alert>
  </view>
</template>
```

## 带描述信息

除了必填的 `title` 属性，你可以设置 `description` 属性来帮助用户更好地理解警告的内容。

```vue
<template>
  <view>
    <m-alert
      title="成功提示"
      type="success"
      description="这是一条成功的提示信息"
    ></m-alert>
    
    <m-alert
      title="消息提示"
      type="info"
      description="这是一条普通的提示信息"
    ></m-alert>
    
    <m-alert
      title="警告提示"
      type="warning"
      description="这是一条警告的提示信息"
    ></m-alert>
    
    <m-alert
      title="错误提示"
      type="error"
      description="这是一条错误的提示信息"
    ></m-alert>
  </view>
</template>
```

## 可关闭的警告

通过设置 `closable` 属性，可以让警告支持关闭功能。

```vue
<template>
  <view>
    <m-alert
      title="可关闭的成功提示"
      type="success"
      description="这是一条可以关闭的成功提示信息"
      closable
      @close="handleClose"
    ></m-alert>
    
    <m-alert
      title="可关闭的警告提示"
      type="warning"
      description="这是一条可以关闭的警告提示信息"
      closable
    ></m-alert>
  </view>
</template>

<script>
export default {
  methods: {
    handleClose() {
      console.log('警告已关闭');
    }
  }
}
</script>
```

## 不显示图标

通过设置 `show-icon` 为 `false` 可以不显示图标。

```vue
<template>
  <view>
    <m-alert
      title="不显示图标"
      type="success"
      description="这是一条不显示图标的提示信息"
      :show-icon="false"
    ></m-alert>
  </view>
</template>
```

## 居中显示

通过设置 `center` 属性，可以让警告内容居中显示。

```vue
<template>
  <view>
    <m-alert
      title="居中显示的警告"
      type="warning"
      description="这是一条居中显示的警告信息"
      center
    ></m-alert>
  </view>
</template>
```

## 无背景样式

通过设置 `show-background` 为 `false` 可以去除背景色。

```vue
<template>
  <view>
    <m-alert
      title="无背景警告"
      type="info"
      description="这是一条无背景的提示信息"
      :show-background="false"
    ></m-alert>
  </view>
</template>
```

## 自定义内容

除了使用 `description` 属性，还可以通过默认插槽自定义警告内容。

```vue
<template>
  <view>
    <m-alert title="自定义内容" type="info">
      <view>
        <text>这是自定义的内容</text>
        <text style="color: #409eff;">可以包含富文本</text>
      </view>
    </m-alert>
  </view>
</template>
```

## API

### Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| title | 警告标题 | String | — | — |
| description | 警告描述 | String | — | — |
| type | 警告类型 | String | success/warning/error/info | info |
| show-icon | 是否显示图标 | Boolean | — | true |
| closable | 是否可关闭 | Boolean | — | false |
| visible | 是否显示 | Boolean | — | true |
| center | 是否居中显示 | Boolean | — | false |
| show-background | 是否显示背景 | Boolean | — | true |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| close | 关闭警告时触发 | — |

### Slots

| 名称 | 说明 |
|------|------|
| default | 自定义警告内容，会替代 description |

## 样式变量

组件提供了以下 CSS 变量，可用于自定义样式：

```css
:root {
  --m-alert-padding: 16rpx 20rpx;
  --m-alert-border-radius: 8rpx;
  --m-alert-font-size: 28rpx;
  --m-alert-line-height: 1.5;
  
  /* 成功样式 */
  --m-alert-success-color: #67c23a;
  --m-alert-success-background: #f0f9ff;
  --m-alert-success-border: #b3d8ff;
  
  /* 信息样式 */
  --m-alert-info-color: #909399;
  --m-alert-info-background: #f4f4f5;
  --m-alert-info-border: #d3d4d6;
  
  /* 警告样式 */
  --m-alert-warning-color: #e6a23c;
  --m-alert-warning-background: #fdf6ec;
  --m-alert-warning-border: #f5dab1;
  
  /* 错误样式 */
  --m-alert-error-color: #f56c6c;
  --m-alert-error-background: #fef0f0;
  --m-alert-error-border: #fbc4c4;
}
```

## 注意事项

1. 警告组件支持 v-model 双向绑定 visible 属性
2. 关闭按钮只有在 `closable` 为 true 时才会显示
3. 图标会根据不同的 type 自动显示对应的符号
4. 可以通过插槽完全自定义警告内容