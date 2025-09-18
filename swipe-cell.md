# SwipeCell 滑动单元格

> 可以左右滑动来展示操作按钮的单元格组件

## 基本用法

`SwipeCell` 组件提供了 `left` 和 `right` 两个插槽，用于定义两侧滑动区域的内容

```vue
<template>
  <view>
    <m-swipe-cell>
      <template #left>
        <m-button square type="primary" text="选择" />
      </template>
      <m-cell :border="false" title="单元格" value="内容" />
      <template #right>
        <m-button square type="danger" text="删除" />
        <m-button square type="primary" text="收藏"/>
      </template>
    </m-swipe-cell>
  </view>
</template>
```

## 自定义内容

`SwipeCell` 可以嵌套任意内容，比如嵌套一个商品卡片

```vue
<template>
  <view>
    <m-swipe-cell>
      <m-card
        num="2"
        price="2.00"
        desc="描述信息"
        title="商品标题"
        class="goods-card"
        thumb="https://img.yzcdn.cn/vant/cat.jpeg"
      />
      <template #right>
        <m-button square text="删除" type="danger" class="delete-button" />
      </template>
    </m-swipe-cell>
  </view>
</template>

<style>
.goods-card {
  margin: 0;
  background-color: white;
}

.delete-button {
  height: 100%;
}
</style>
```

## 异步关闭

通过传入 `before-close` 回调函数，可以自定义两侧滑动内容点击时的关闭行为

```vue
<template>
  <view>
    <m-swipe-cell :before-close="beforeClose">
      <template #left>
        <m-button square type="primary" text="选择" />
      </template>
      <m-cell :border="false" title="单元格" value="内容" />
      <template #right>
        <m-button square type="danger" text="删除" />
      </template>
    </m-swipe-cell>
  </view>
</template>

<script>
export default {
  methods: {
    beforeClose({ position, instance }) {
      switch (position) {
        case 'left':
        case 'cell':
        case 'outside':
          instance.close()
          break
        case 'right':
          uni.showModal({
            title: '确定删除吗？',
            success: (res) => {
              if (res.confirm) {
                instance.close()
              }
            }
          })
          break
      }
    }
  }
}
</script>
```

## 主动打开

通过 ref 可以获取到 SwipeCell 实例并调用 `open` 方法，主动打开 SwipeCell

```vue
<template>
  <view>
    <m-swipe-cell ref="swipeCell">
      <template #left>
        <m-button square type="primary" text="选择" />
      </template>
      <m-cell :border="false" title="单元格" value="内容" />
      <template #right>
        <m-button square type="danger" text="删除" />
      </template>
    </m-swipe-cell>
    
    <view class="demo-margin">
      <m-button type="primary" @click="openLeft">
        向左滑动
      </m-button>
      <m-button type="primary" @click="openRight">
        向右滑动
      </m-button>
    </view>
  </view>
</template>

<script>
export default {
  methods: {
    openLeft() {
      this.$refs.swipeCell.open('left')
    },
    openRight() {
      this.$refs.swipeCell.open('right')
    }
  }
}
</script>

<style>
.demo-margin {
  margin-top: 16px;
  padding: 0 16px;
}
</style>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| name | 标识符，可以在事件参数中获取到 | Number / String | - |
| left-width | 指定左侧滑动区域宽度，单位为 px | Number / String | auto |
| right-width | 指定右侧滑动区域宽度，单位为 px | Number / String | auto |
| before-close | 关闭前的回调函数，返回 false 可阻止关闭，支持返回 Promise | Function | - |
| disabled | 是否禁用滑动 | Boolean | false |
| stop-propagation | 是否阻止滑动事件冒泡 | Boolean | false |

### Slots

| 名称 | 说明 |
|------|------|
| default | 自定义显示内容 |
| left | 左侧滑动内容 |
| right | 右侧滑动内容 |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击时触发 | 关闭时的点击位置 (`left` `right` `cell` `outside`) |
| open | 打开时触发 | { position: 'left' \| 'right' , name: string } |
| close | 关闭时触发 | { position: string , name: string } |

### 方法

通过 ref 可以获取到 SwipeCell 实例并调用实例方法

| 方法名 | 说明 | 参数 | 返回值 |
|--------|------|------|--------|
| open | 打开单元格侧边栏 | position: `left \| right` | - |
| close | 收起单元格侧边栏 | - | - |

### beforeClose 参数

beforeClose 的第一个参数为对象，对象中包含以下属性：

| 参数名 | 说明 | 类型 |
|--------|------|------|
| name | 标识符 | string |
| position | 关闭时的点击位置 (`left` `right` `cell` `outside`) | string |
| instance | SwipeCell 实例 | object |