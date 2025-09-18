# Skeleton 骨架屏

> 在页面加载过程中展示一组占位图形，提升用户体验

## 基本用法

通过 `title` 属性显示标题占位图，通过 `row` 属性配置占位段落行数

```vue
<template>
  <view>
    <m-skeleton title :row="3" />
  </view>
</template>
```

## 显示头像

通过 `avatar` 属性显示头像占位图

```vue
<template>
  <m-skeleton title avatar :row="3" />
</template>
```

## 展示子组件

将 `loading` 属性设置成 `false` 表示内容加载完成，此时会隐藏占位图，并显示 `Skeleton` 的子组件

```vue
<template>
  <view>
    <m-skeleton title avatar :row="3" :loading="loading">
      <view class="demo-preview">
        <image src="https://img.yzcdn.cn/vant/logo.png" />
        <view class="demo-content">
          <text class="demo-title">关于 Mark UI</text>
          <text class="demo-desc">
            Mark UI 是一套轻量、可靠的移动端组件库，提供了丰富的基础组件和业务组件，帮助开发者快速搭建移动应用。
          </text>
        </view>
      </view>
    </m-skeleton>
    
    <view class="demo-operate">
      <m-button round block type="danger" @click="toggle">
        切换状态
      </m-button>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      loading: true
    }
  },
  methods: {
    toggle() {
      this.loading = !this.loading
    }
  }
}
</script>

<style>
.demo-preview {
  display: flex;
  padding: 16px;
}

.demo-preview image {
  flex-shrink: 0;
  width: 32px;
  height: 32px;
  margin-right: 16px;
  border-radius: 50%;
}

.demo-content {
  flex: 1;
}

.demo-title {
  font-size: 18px;
  line-height: 1.2;
}

.demo-desc {
  font-size: 14px;
  line-height: 1.5;
  margin-top: 8px;
  color: #969799;
}

.demo-operate {
  padding: 0 16px 16px;
}
</style>
```

## 自定义段落高度

通过 `row-width` 属性可以设置标题和段落的宽度，通过 `title-width` 属性可以单独设置标题的宽度

```vue
<template>
  <view>
    <m-skeleton 
      title 
      :row="3" 
      title-width="40%" 
      :row-width="['100%', '80%', '60%']" 
    />
  </view>
</template>
```

## 显示动画

通过 `animate` 属性开启动画

```vue
<template>
  <m-skeleton title avatar :row="3" animate />
</template>
```

## 自定义内容

通过默认插槽可以自定义骨架屏的内容

```vue
<template>
  <view>
    <m-skeleton>
      <template #template>
        <view class="skeleton-demo">
          <view class="skeleton-avatar"></view>
          <view class="skeleton-content">
            <view class="skeleton-title"></view>
            <view class="skeleton-desc"></view>
            <view class="skeleton-desc"></view>
          </view>
        </view>
      </template>
    </m-skeleton>
  </view>
</template>

<style>
.skeleton-demo {
  display: flex;
  padding: 16px;
}

.skeleton-avatar {
  flex-shrink: 0;
  width: 32px;
  height: 32px;
  margin-right: 16px;
  background-color: #f2f3f5;
  border-radius: 50%;
}

.skeleton-content {
  flex: 1;
}

.skeleton-title {
  width: 40%;
  height: 16px;
  background-color: #f2f3f5;
  border-radius: 4px;
}

.skeleton-desc {
  width: 100%;
  height: 12px;
  background-color: #f2f3f5;
  border-radius: 4px;
  margin-top: 12px;
}

.skeleton-desc:last-child {
  width: 60%;
}
</style>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| row | 段落占位图行数 | Number / String | 0 |
| row-width | 段落占位图宽度，可传数组来设置每一行的宽度 | Number / String / Array | 100% |
| title | 是否显示标题占位图 | Boolean | false |
| avatar | 是否显示头像占位图 | Boolean | false |
| loading | 是否显示骨架屏，传 `false` 时会展示子组件内容 | Boolean | true |
| animate | 是否开启动画 | Boolean | false |
| round | 是否将标题和段落显示为圆角风格 | Boolean | false |
| title-width | 标题占位图宽度 | Number / String | 40% |
| avatar-size | 头像占位图大小 | Number / String | 32px |
| avatar-shape | 头像占位图形状，可选值为 `square` | String | round |

### Slots

| 名称 | 说明 |
|------|------|
| default | 骨架屏显示完毕后展示的内容 |
| template | 用于定义骨架屏的结构，不能与其他属性同时使用 |