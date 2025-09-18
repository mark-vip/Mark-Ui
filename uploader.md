# Uploader 文件上传

> 用于将本地的图片或文件上传至服务器，并在上传过程中展示预览图和上传进度

## 基本用法

文件上传完毕后会触发 `after-read` 回调函数，获取到对应的 `file` 对象

```vue
<template>
  <view>
    <m-uploader :file-list="fileList" @after-read="afterRead" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      fileList: []
    }
  },
  methods: {
    afterRead(file) {
      // 此时可以自行将文件上传至服务器
      console.log(file)
    }
  }
}
</script>
```

## 文件预览

通过 `file-list` 属性可以绑定已经上传的文件列表，并展示文件的预览图

```vue
<template>
  <view>
    <m-uploader 
      v-model="fileList" 
      multiple 
      @after-read="afterRead"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      fileList: [
        { url: 'https://img.yzcdn.cn/vant/leaf.jpg' },
        // Uploader 根据文件后缀来判断是否为图片文件
        // 如果图片 URL 中不包含类型信息，可以添加 isImage 标记来声明
        { 
          url: 'https://cloud-image', 
          isImage: true 
        }
      ]
    }
  },
  methods: {
    afterRead(file) {
      this.fileList.push(file)
    }
  }
}
</script>
```

## 上传状态

通过 `status` 属性可以标识上传状态，`uploading` 表示上传中，`failed` 表示上传失败，`done` 表示上传完成

```vue
<template>
  <view>
    <m-uploader v-model="fileList" @after-read="afterRead" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      fileList: [
        {
          url: 'https://img.yzcdn.cn/vant/leaf.jpg',
          status: 'uploading',
          message: '上传中...'
        },
        {
          url: 'https://img.yzcdn.cn/vant/tree.jpg',
          status: 'failed',
          message: '上传失败'
        }
      ]
    }
  },
  methods: {
    afterRead(file) {
      file.status = 'uploading'
      file.message = '上传中...'
      
      setTimeout(() => {
        file.status = 'done'
        file.message = ''
      }, 1000)
    }
  }
}
</script>
```

## 限制上传数量

通过 `max-count` 属性可以限制上传文件的数量，上传数量达到限制后，会自动隐藏上传区域

```vue
<template>
  <m-uploader 
    v-model="fileList" 
    multiple 
    :max-count="2" 
    @after-read="afterRead"
  />
</template>
```

## 限制上传大小

通过 `max-size` 属性可以限制上传文件的大小，超过大小的文件会被自动过滤，这些文件信息可以通过 `oversize` 事件获取

```vue
<template>
  <view>
    <m-uploader 
      v-model="fileList" 
      multiple 
      :max-size="500 * 1024" 
      @oversize="onOversize"
      @after-read="afterRead"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      fileList: []
    }
  },
  methods: {
    afterRead(file) {
      this.fileList.push(file)
    },
    onOversize(file) {
      console.log('文件大小超过限制', file)
      uni.showToast({
        title: '文件大小不能超过 500kb',
        icon: 'none'
      })
    }
  }
}
</script>
```

## 自定义上传样式

通过插槽可以自定义上传区域的样式

```vue
<template>
  <view>
    <m-uploader>
      <m-button icon="plus" type="primary">上传文件</m-button>
    </m-uploader>
  </view>
</template>
```

## 自定义预览样式

通过 `preview-cover` 插槽可以自定义覆盖在预览区域上方的内容

```vue
<template>
  <view>
    <m-uploader v-model="fileList">
      <template #preview-cover="{ file }">
        <view class="preview-cover van-ellipsis">{{ file.name }}</view>
      </template>
    </m-uploader>
  </view>
</template>

<style>
.preview-cover {
  position: absolute;
  bottom: 0;
  box-sizing: border-box;
  width: 100%;
  padding: 4px;
  color: #fff;
  font-size: 12px;
  text-align: center;
  background: rgba(0, 0, 0, 0.3);
}
</style>
```

## 禁用文件上传

通过 `disabled` 属性禁用文件上传

```vue
<template>
  <m-uploader disabled />
</template>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| v-model (file-list) | 已上传的文件列表 | Array | - |
| accept | 允许上传的文件类型 | String | image |
| name | 标识符，可以在回调函数的第二项参数中获取 | Number / String | - |
| preview-size | 预览图和上传区域的尺寸，默认单位为 px | Number / String | 80px |
| preview-image | 是否在上传完成后展示预览图 | Boolean | true |
| preview-full-image | 是否在点击预览图后展示全屏图片预览 | Boolean | true |
| multiple | 是否开启图片多选，部分安卓机型不支持 | Boolean | false |
| disabled | 是否禁用文件上传 | Boolean | false |
| readonly | 是否将上传区域设置为只读状态 | Boolean | false |
| deletable | 是否展示删除按钮 | Boolean | true |
| show-upload | 是否展示上传区域 | Boolean | true |
| lazy-load | 是否开启图片懒加载，须配合 Lazyload 组件使用 | Boolean | false |
| capture | 图片选取模式，可选值为 `camera` (直接调起摄像头) | String | - |
| after-read | 文件读取完成后的回调函数 | Function | - |
| before-read | 文件读取前的回调函数，返回 false 可终止文件读取，支持返回 Promise | Function | - |
| before-delete | 文件删除前的回调函数，返回 false 可终止文件读取，支持返回 Promise | Function | - |
| max-size | 文件大小限制，单位为 byte | Number / String | - |
| max-count | 文件上传数量限制 | Number / String | - |
| result-type | 文件读取结果类型，可选值为 `file` `text` | String | dataUrl |
| upload-text | 上传区域文字提示 | String | - |
| image-fit | 预览图裁剪模式，可选值见 Image 组件 | String | cover |
| upload-icon | 上传区域图标名称或图片链接 | String | photograph |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| oversize | 文件大小超过限制时触发 | 同 after-read |
| click-upload | 点击上传区域时触发 | event: Event |
| click-preview | 点击预览图时触发 | file: 对应的文件对象, detail: 额外信息，包含 name 和 index 字段 |
| close-preview | 关闭全屏图片预览时触发 | - |
| delete | 删除文件预览时触发 | file: 对应的文件对象, detail: 额外信息，包含 name 和 index 字段 |

### Slots

| 名称 | 说明 | SlotProps |
|------|------|-----------|
| default | 自定义上传区域 | - |
| preview-cover | 自定义覆盖在预览区域上方的内容 | file: 对应的文件对象 |

### 回调参数

before-read、after-read、before-delete 执行时会传递以下回调参数：

| 参数名 | 说明 | 类型 |
|--------|------|------|
| file | file 对象 | object |
| detail | 额外信息，包含 name 和 index 字段 | object |

### ResultType 可选值

`result-type` 字段表示文件读取结果的类型，上传大文件时，建议使用 file 类型，避免卡顿。

| 值 | 描述 |
|----|------|
| file | 结果仅包含 File 对象 |
| text | 结果包含 File 对象，以及文件的文本内容 |
| dataUrl | 结果包含 File 对象，以及文件对应的 base64 编码 |

### 方法

通过 ref 可以获取到 Uploader 实例并调用实例方法

| 方法名 | 说明 | 参数 | 返回值 |
|--------|------|------|--------|
| closeImagePreview | 关闭全屏的图片预览 | - | - |
| chooseFile | 主动调起文件选择，由于浏览器安全限制，只有在用户触发操作的上下文中调用才有效 | - | - |