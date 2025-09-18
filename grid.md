# Grid 栅格

通过基础的 24 分栏，迅速简便地创建布局。

## 基础用法

使用单一分栏创建基础的栅格布局。

```vue
<template>
  <view>
    <m-row>
      <m-col :span="24">
        <view class="grid-content bg-purple-dark">span: 24</view>
      </m-col>
    </m-row>
    
    <m-row>
      <m-col :span="12">
        <view class="grid-content bg-purple">span: 12</view>
      </m-col>
      <m-col :span="12">
        <view class="grid-content bg-purple-light">span: 12</view>
      </m-col>
    </m-row>
    
    <m-row>
      <m-col :span="8">
        <view class="grid-content bg-purple">span: 8</view>
      </m-col>
      <m-col :span="8">
        <view class="grid-content bg-purple-light">span: 8</view>
      </m-col>
      <m-col :span="8">
        <view class="grid-content bg-purple">span: 8</view>
      </m-col>
    </m-row>
    
    <m-row>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple-light">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple-light">span: 6</view>
      </m-col>
    </m-row>
  </view>
</template>

<style>
.grid-content {
  border-radius: 4px;
  min-height: 36px;
  line-height: 36px;
  text-align: center;
  color: #fff;
}
.bg-purple-dark {
  background: #99a9bf;
}
.bg-purple {
  background: #d3dce6;
}
.bg-purple-light {
  background: #e5e9f2;
}
</style>
```

## 分栏间隔

分栏之间存在间隔。

```vue
<template>
  <view>
    <m-row :gutter="20">
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
    </m-row>
  </view>
</template>
```

## 混合布局

通过基础的 1/24 分栏任意扩展组合形成较为复杂的混合布局。

```vue
<template>
  <view>
    <m-row :gutter="20">
      <m-col :span="16">
        <view class="grid-content bg-purple">span: 16</view>
      </m-col>
      <m-col :span="8">
        <view class="grid-content bg-purple">span: 8</view>
      </m-col>
    </m-row>
    
    <m-row :gutter="20">
      <m-col :span="8">
        <view class="grid-content bg-purple">span: 8</view>
      </m-col>
      <m-col :span="8">
        <view class="grid-content bg-purple">span: 8</view>
      </m-col>
      <m-col :span="4">
        <view class="grid-content bg-purple">span: 4</view>
      </m-col>
      <m-col :span="4">
        <view class="grid-content bg-purple">span: 4</view>
      </m-col>
    </m-row>
    
    <m-row :gutter="20">
      <m-col :span="4">
        <view class="grid-content bg-purple">span: 4</view>
      </m-col>
      <m-col :span="16">
        <view class="grid-content bg-purple">span: 16</view>
      </m-col>
      <m-col :span="4">
        <view class="grid-content bg-purple">span: 4</view>
      </m-col>
    </m-row>
  </view>
</template>
```

## 分栏偏移

支持偏移指定的栏数。

```vue
<template>
  <view>
    <m-row :gutter="20">
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6" :offset="6">
        <view class="grid-content bg-purple">span: 6, offset: 6</view>
      </m-col>
    </m-row>
    
    <m-row :gutter="20">
      <m-col :span="6" :offset="6">
        <view class="grid-content bg-purple">span: 6, offset: 6</view>
      </m-col>
      <m-col :span="6" :offset="6">
        <view class="grid-content bg-purple">span: 6, offset: 6</view>
      </m-col>
    </m-row>
    
    <m-row :gutter="20">
      <m-col :span="12" :offset="6">
        <view class="grid-content bg-purple">span: 12, offset: 6</view>
      </m-col>
    </m-row>
  </view>
</template>
```

## 对齐方式

通过 `justify` 属性来指定 start, center, end, space-between, space-around, space-evenly 其中的值来定义子元素的排版方式。

```vue
<template>
  <view>
    <m-row justify="center">
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple-light">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
    </m-row>
    
    <m-row justify="end">
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple-light">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
    </m-row>
    
    <m-row justify="space-between">
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple-light">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
    </m-row>
    
    <m-row justify="space-around">
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple-light">span: 6</view>
      </m-col>
      <m-col :span="6">
        <view class="grid-content bg-purple">span: 6</view>
      </m-col>
    </m-row>
  </view>
</template>
```

## 响应式布局

参照了 Bootstrap 的 响应式设计，预设了五个响应尺寸：xs、sm、md、lg 和 xl。

```vue
<template>
  <view>
    <m-row :gutter="10">
      <m-col :xs="8" :sm="6" :md="4" :lg="3" :xl="1">
        <view class="grid-content bg-purple">Col</view>
      </m-col>
      <m-col :xs="4" :sm="6" :md="8" :lg="9" :xl="11">
        <view class="grid-content bg-purple-light">Col</view>
      </m-col>
      <m-col :xs="4" :sm="6" :md="8" :lg="9" :xl="11">
        <view class="grid-content bg-purple">Col</view>
      </m-col>
      <m-col :xs="8" :sm="6" :md="4" :lg="3" :xl="1">
        <view class="grid-content bg-purple-light">Col</view>
      </m-col>
    </m-row>
  </view>
</template>
```

## 响应式布局（对象写法）

将响应式信息设置为对象，可以设置 span、offset、pull、push 属性。

```vue
<template>
  <view>
    <m-row :gutter="10">
      <m-col :xs="{span: 5, offset: 1}" :lg="{span: 6, offset: 2}">
        <view class="grid-content bg-purple">Col</view>
      </m-col>
      <m-col :xs="{span: 11, offset: 1}" :lg="{span: 6, offset: 2}">
        <view class="grid-content bg-purple-light">Col</view>
      </m-col>
      <m-col :xs="{span: 5, offset: 1}" :lg="{span: 6, offset: 2}">
        <view class="grid-content bg-purple">Col</view>
      </m-col>
    </m-row>
  </view>
</template>
```

## API

### Row Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| gutter | 栅格间隔 | Number/String | — | 0 |
| justify | 水平对齐方式 | String | start/end/center/space-around/space-between/space-evenly | start |
| align | 垂直对齐方式 | String | top/middle/bottom | top |
| wrap | 是否自动换行 | Boolean | — | true |

### Col Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| span | 栅格占据的列数 | Number/String | — | 24 |
| offset | 栅格左侧的间隔格数 | Number/String | — | 0 |
| pull | 栅格向左移动格数 | Number/String | — | 0 |
| push | 栅格向右移动格数 | Number/String | — | 0 |
| xs | <480px 响应式栅格数或者栅格属性对象 | Number/Object | — | — |
| sm | ≥768px 响应式栅格数或者栅格属性对象 | Number/Object | — | — |
| md | ≥992px 响应式栅格数或者栅格属性对象 | Number/Object | — | — |
| lg | ≥1200px 响应式栅格数或者栅格属性对象 | Number/Object | — | — |
| xl | ≥1920px 响应式栅格数或者栅格属性对象 | Number/Object | — | — |

### Row Slots

| 名称 | 说明 |
|------|------|
| default | 自定义内容，一般为 Col |

### Col Slots

| 名称 | 说明 |
|------|------|
| default | 自定义内容 |

## 样式变量

组件提供了以下 CSS 变量，可用于自定义样式：

```css
:root {
  /* 栅格基础样式 */
  --m-row-flex-wrap: wrap;
  --m-col-position: relative;
  --m-col-box-sizing: border-box;
  
  /* 响应式断点 */
  --m-grid-breakpoint-xs: 480px;
  --m-grid-breakpoint-sm: 768px;
  --m-grid-breakpoint-md: 992px;
  --m-grid-breakpoint-lg: 1200px;
  --m-grid-breakpoint-xl: 1920px;
}
```

## 注意事项

1. 栅格系统基于 24 分栏设计
2. Row 组件必须作为 Col 组件的直接父元素
3. 响应式属性支持数字和对象两种写法
4. 当使用 gutter 属性时，子元素会自动添加相应的 padding
5. 响应式断点参考了 Bootstrap 的设计标准