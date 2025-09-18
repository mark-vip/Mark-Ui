# Card 卡片

将信息聚合在卡片容器中展示。

## 基础用法

包含标题、内容和操作。

```vue
<template>
  <view>
    <m-card title="卡片标题">
      <text>卡片内容</text>
    </m-card>
  </view>
</template>
```

## 简单卡片

卡片可以只有内容区域。

```vue
<template>
  <view>
    <m-card>
      <text>卡片内容</text>
    </m-card>
  </view>
</template>
```

## 带图片

可以配置定义更丰富的内容。

```vue
<template>
  <view>
    <m-card 
      title="卡片标题" 
      subtitle="卡片副标题"
      thumb="/static/images/card-thumb.jpg"
    >
      <text>卡片内容区域，可以是很长的文字</text>
      <template #footer>
        <view style="display: flex; justify-content: space-between;">
          <button size="mini">操作按钮</button>
          <button size="mini" type="primary">主要操作</button>
        </view>
      </template>
    </m-card>
  </view>
</template>
```

## 卡片阴影

可以定义什么时候展示卡片的阴影效果。

```vue
<template>
  <view>
    <!-- 总是显示阴影 -->
    <m-card shadow="always" title="总是显示阴影">
      <text>卡片内容</text>
    </m-card>
    
    <!-- 鼠标悬浮时显示阴影 -->
    <m-card shadow="hover" title="悬浮时显示阴影">
      <text>卡片内容</text>
    </m-card>
    
    <!-- 从不显示阴影 -->
    <m-card shadow="never" title="从不显示阴影">
      <text>卡片内容</text>
    </m-card>
  </view>
</template>
```

## 可点击卡片

设置 `clickable` 属性可以让卡片变为可点击状态。

```vue
<template>
  <view>
    <m-card 
      title="可点击卡片" 
      clickable 
      @click="handleCardClick"
    >
      <text>点击这张卡片</text>
    </m-card>
  </view>
</template>

<script>
export default {
  methods: {
    handleCardClick() {
      uni.showToast({
        title: '卡片被点击了',
        icon: 'none'
      })
    }
  }
}
</script>
```

## 不同模式

卡片组件提供了三种不同的模式。

```vue
<template>
  <view>
    <!-- 基础模式 -->
    <m-card mode="basic" title="基础模式">
      <text>基础模式的卡片</text>
    </m-card>
    
    <!-- 样式模式 -->
    <m-card mode="style" title="样式模式">
      <view>样式模式的卡片，头部和底部有分割线。</view>
      <template #footer>
        <view>底部内容</view>
      </template>
    </m-card>
    
    <!-- 标题模式 -->
    <m-card mode="title" title="标题模式">
      <view>标题模式的卡片，标题有强调色下划线。</view>
    </m-card>
  </view>
</template>
```

## 阴影效果

通过 `shadow` 属性可以设置卡片的阴影效果。

```vue
<template>
  <view>
    <!-- 总是显示阴影 -->
    <m-card title="总是显示阴影" shadow="always">
      <view>这个卡片总是显示阴影效果。</view>
    </m-card>
    
    <!-- 悬浮时显示阴影 -->
    <m-card title="悬浮时显示阴影" shadow="hover">
      <view>这个卡片在鼠标悬浮时显示阴影效果。</view>
    </m-card>
    
    <!-- 从不显示阴影 -->
    <m-card title="无阴影" shadow="never">
      <view>这个卡片不显示阴影效果。</view>
    </m-card>
  </view>
</template>
```

## 可点击卡片

通过 `clickable` 属性可以让卡片支持点击，并监听 `click` 事件。

```vue
<template>
  <view>
    <m-card 
      title="可点击卡片" 
      clickable 
      shadow="hover"
      @click="handleClick"
    >
      <view>点击这个卡片会触发点击事件，并有悬浮动画效果。</view>
    </m-card>
  </view>
</template>

<script>
export default {
  methods: {
    handleClick() {
      console.log('卡片被点击了')
    }
  }
}
</script>
```

## 特殊状态

卡片支持禁用和加载状态。

```vue
<template>
  <view>
    <!-- 禁用状态 -->
    <m-card title="禁用状态" disabled>
      <view>这是一个禁用状态的卡片。</view>
    </m-card>
    
    <!-- 加载状态 -->
    <m-card title="加载状态" loading loading-text="数据加载中...">
      <view>这是一个加载状态的卡片。</view>
    </m-card>
  </view>
</template>
```

## 自定义样式

可以通过多个属性自定义卡片的外观。

```vue
<template>
  <view>
    <m-card 
      title="自定义样式" 
      bg-color="#f0f9ff"
      radius="16"
      padding="40"
      :border="false"
    >
      <view style="color: #0369a1;">这是一个自定义背景色、圆角和内边距的卡片。</view>
    </m-card>
  </view>
</template>
```

## 使用插槽

卡片提供了多个插槽来自定义不同区域的内容。

```vue
<template>
  <view>
    <m-card>
      <!-- 自定义头部 -->
      <template #header>
        <view class="custom-header">
          <m-icon name="star" color="#f39c12"></m-icon>
          <text>自定义头部</text>
        </view>
      </template>
      
      <!-- 默认内容区域 -->
      <view>这里是卡片的主要内容区域。</view>
      
      <!-- 自定义底部 -->
      <template #footer>
        <view class="custom-footer">
          <m-button size="small" type="primary">确认</m-button>
          <m-button size="small">取消</m-button>
        </view>
      </template>
    </m-card>
  </view>
</template>

<style>
.custom-header {
  display: flex;
  align-items: center;
  gap: 8px;
}

.custom-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
}
</style>
```

## API

### Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| title | 卡片标题 | String | - | - |
| subtitle | 卡片副标题 | String | - | - |
| thumb | 缩略图地址 | String | - | - |
| thumb-mode | 缩略图模式 | String | 见uni-app image组件mode属性 | aspectFill |
| mode | 卡片模式 | String | basic / style / title | basic |
| border | 是否显示边框 | Boolean | true / false | true |
| shadow | 阴影显示时机 | Boolean / String | auto / always / hover / never | auto |
| padding | 内边距 | String / Number | - | - |
| margin | 外边距 | String / Number | - | - |
| radius | 圆角大小 | String / Number | - | - |
| bg-color | 背景色 | String | - | - |
| clickable | 是否可点击 | Boolean | true / false | false |
| disabled | 是否禁用 | Boolean | true / false | false |
| loading | 是否显示加载状态 | Boolean | true / false | false |
| loading-text | 加载状态文本 | String | - | 加载中... |
| custom-style | 自定义样式 | Object | - | {} |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击卡片时触发（需要设置clickable为true） | (event: Event) |
| image-error | 缩略图加载失败时触发 | (event: Event) |

### Slots

| 名称 | 说明 |
|------|------|
| default | 卡片内容 |
| header | 卡片头部内容 |
| footer | 卡片底部内容 |

## 主题定制

### CSS 变量

组件提供了下列 CSS 变量，可用于自定义样式。

| 名称 | 默认值 | 描述 |
|------|--------|------|
| --card-bg-color | #ffffff | 卡片背景色 |
| --card-border-color | #ebeef5 | 卡片边框色 |
| --card-border-radius | 8rpx | 卡片圆角大小 |
| --card-shadow | 0 2px 12px 0 rgba(0, 0, 0, 0.1) | 卡片阴影 |
| --card-shadow-hover | 0 4px 20px 0 rgba(0, 0, 0, 0.15) | 悬浮时阴影 |
| --card-title-color | #303133 | 标题文字颜色 |
| --card-subtitle-color | #909399 | 副标题文字颜色 |
| --card-content-color | #606266 | 内容文字颜色 |
| --card-padding | 32rpx | 卡片内边距 |
| --card-header-padding | 32rpx 32rpx 0 | 头部内边距 |
| --card-content-padding | 32rpx | 内容区内边距 |
| --card-footer-padding | 0 32rpx 32rpx | 底部内边距 |
| --card-transition-duration | 0.3s | 过渡动画时长 |

### 预设样式类

组件提供了一些预设的样式类：

```vue
<template>
  <view>
    <!-- 预设阴影 -->
    <m-card class="m-card--shadow-light" title="浅阴影">内容</m-card>
    <m-card class="m-card--shadow-medium" title="中等阴影">内容</m-card>
    <m-card class="m-card--shadow-heavy" title="重阴影">内容</m-card>
    
    <!-- 预设圆角 -->
    <m-card class="m-card--radius-small" title="小圆角">内容</m-card>
    <m-card class="m-card--radius-large" title="大圆角">内容</m-card>
    <m-card class="m-card--radius-round" title="圆形">内容</m-card>
    
    <!-- 预设间距 -->
    <m-card class="m-card--padding-small" title="小间距">内容</m-card>
    <m-card class="m-card--padding-large" title="大间距">内容</m-card>
  </view>
</template>
```

## 最佳实践

### 1. 合理使用卡片模式

- `basic` 模式：适用于简单的信息展示
- `style` 模式：适用于需要明确区分头部、内容、底部的场景
- `title` 模式：适用于标题需要突出显示的场景

### 2. 阴影使用建议

- `auto`：让组件自动决定何时显示阴影
- `always`：适用于需要突出显示的重要卡片
- `hover`：适用于可交互的卡片
- `never`：适用于扁平化设计风格

### 3. 响应式设计

卡片组件已内置响应式设计，在小屏设备上会自动调整内边距。如需进一步自定义，可以使用媒体查询：

```scss
@media (max-width: 768px) {
  .m-card {
    margin: 8px;
  }
}
```

### 4. 性能优化

- 对于大量卡片的列表，建议使用虚拟滚动
- 图片懒加载可以提升页面加载性能
- 避免在卡片内放置过于复杂的内容