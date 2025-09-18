# Album 相册

相册组件用于展示图片列表，支持多种布局模式和交互功能。

## 基础用法

基础的相册展示功能。

```vue
<template>
  <view>
    <m-album :images="singleImage"></m-album>
  </view>
</template>

<script>
export default {
  data() {
    return {
      singleImage: ['/static/images/VCG211175603042.jpg']
    }
  }
}
</script>
```

## 多图展示

支持展示多张图片，会根据图片数量自动调整布局。

```vue
<template>
  <view>
    <!-- 两张图片 -->
    <m-album :images="doubleImages"></m-album>
    
    <!-- 三张图片 -->
    <m-album :images="tripleImages"></m-album>
    
    <!-- 四张图片 -->
    <m-album :images="quadImages"></m-album>
    
    <!-- 九张图片 -->
    <m-album :images="nineImages"></m-album>
  </view>
</template>

<script>
export default {
  data() {
    return {
      doubleImages: [
        '/static/images/VCG211175603042.jpg',
        '/static/images/VCG211295992161.jpg'
      ],
      tripleImages: [
        '/static/images/VCG211175603042.jpg',
        '/static/images/VCG211295992161.jpg',
        '/static/images/VCG211301944140.jpg'
      ],
      quadImages: [
        '/static/images/VCG211175603042.jpg',
        '/static/images/VCG211295992161.jpg',
        '/static/images/VCG211301944140.jpg',
        '/static/images/VCG211318081383.jpg'
      ],
      nineImages: [
        '/static/images/VCG211175603042.jpg',
        '/static/images/VCG211295992161.jpg',
        '/static/images/VCG211301944140.jpg',
        '/static/images/VCG211318081383.jpg',
        '/static/images/VCG211328704344.jpg',
        '/static/images/VCG211370539629.jpg',
        '/static/images/VCG211375057218.jpg',
        '/static/images/VCG211411049560.jpg',
        '/static/images/VCG211435641554.jpg'
      ]
    }
  }
}
</script>
```

## 限制显示数量

通过 `max-show` 属性可以限制最大显示的图片数量。

```vue
<template>
  <view>
    <m-album :images="moreImages" :max-show="6"></m-album>
  </view>
</template>

<script>
export default {
  data() {
    return {
      moreImages: [
        '/static/images/VCG211175603042.jpg',
        '/static/images/VCG211295992161.jpg',
        '/static/images/VCG211301944140.jpg',
        '/static/images/VCG211318081383.jpg',
        '/static/images/VCG211328704344.jpg',
        '/static/images/VCG211370539629.jpg',
        '/static/images/VCG211375057218.jpg',
        '/static/images/VCG211411049560.jpg',
        '/static/images/VCG211435641554.jpg',
        '/static/images/VCG211472347566.jpg'
      ]
    }
  }
}
</script>
```

## 禁用预览

通过 `previewable` 属性可以禁用图片预览功能。

```vue
<template>
  <view>
    <m-album :images="images" :previewable="false"></m-album>
  </view>
</template>
```

## 自定义样式

可以自定义间距、圆角等样式属性。

```vue
<template>
  <view>
    <m-album 
      :images="images" 
      :gap="16" 
      :border-radius="12"
    ></m-album>
  </view>
</template>
```

## 朋友圈样式

适用于朋友圈等社交场景的图片展示。

```vue
<template>
  <view>
    <m-album 
      :images="momentsImages" 
      :gap="4" 
      :border-radius="4"
      :max-show="9"
    ></m-album>
  </view>
</template>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| images | 图片列表 | Array | [] |
| max-show | 最大显示数量 | Number | 9 |
| image-mode | 图片模式 | String | 'aspectFill' |
| lazy-load | 是否懒加载 | Boolean | true |
| show-more-tip | 是否显示更多提示 | Boolean | true |
| previewable | 是否可预览 | Boolean | true |
| gap | 间距 | String/Number | 8 |
| border-radius | 圆角 | String/Number | 8 |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击图片时触发 | (index: number, image: string) |
| preview | 预览图片时触发 | (index: number, images: Array) |
| load | 图片加载完成时触发 | (index: number) |
| error | 图片加载失败时触发 | (index: number) |

### Slots

| 名称 | 说明 |
|------|------|
| loading | 自定义加载状态 |
| error | 自定义错误状态 |
| more | 自定义更多提示 |

## 样式变量

组件提供了以下 CSS 变量，可用于自定义样式：

```css
:root {
  --m-album-gap: 8rpx;
  --m-album-border-radius: 8rpx;
  --m-album-background: #f5f5f5;
  --m-album-loading-color: #999;
  --m-album-error-color: #ccc;
  --m-album-more-background: rgba(0, 0, 0, 0.5);
  --m-album-more-color: #fff;
}
```

## 注意事项

1. 图片数组支持本地路径和网络地址
2. 组件会根据图片数量自动调整布局
3. 超过最大显示数量的图片会显示 "+N" 提示
4. 支持图片懒加载以提升性能
5. 点击图片默认会触发预览功能