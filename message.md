# Message 消息提示

> 轻量级的信息反馈组件，在页面顶部显示，并自动消失

## 基本用法

从顶部出现，3 秒后自动消失

```vue
<template>
  <view>
    <button @click="showMessage">显示消息</button>
  </view>
</template>

<script>
export default {
  methods: {
    showMessage() {
      this.$message('这是一条消息提示')
    }
  }
}
</script>
```

## 不同状态

用来显示「成功、警告、消息、错误」类的操作反馈

```vue
<template>
  <view>
    <button @click="success">成功</button>
    <button @click="warning">警告</button>
    <button @click="info">消息</button>
    <button @click="error">错误</button>
  </view>
</template>

<script>
export default {
  methods: {
    success() {
      this.$message.success('成功提示的文案')
    },
    warning() {
      this.$message.warning('警告提示的文案')
    },
    info() {
      this.$message.info('消息提示的文案')
    },
    error() {
      this.$message.error('错误提示的文案')
    }
  }
}
</script>
```

## 可关闭

可以添加关闭按钮

```vue
<template>
  <view>
    <button @click="showClosable">可关闭的消息</button>
  </view>
</template>

<script>
export default {
  methods: {
    showClosable() {
      this.$message({
        message: '这是一条可关闭的消息提示',
        showClose: true
      })
    }
  }
}
</script>
```

## 自定义时长

自定义消息显示时长，设为 0 则不会自动关闭

```vue
<template>
  <view>
    <button @click="showCustomDuration">自定义时长</button>
    <button @click="showNoAutoClose">不自动关闭</button>
  </view>
</template>

<script>
export default {
  methods: {
    showCustomDuration() {
      this.$message({
        message: '自定义时长的消息提示',
        duration: 5000
      })
    },
    showNoAutoClose() {
      this.$message({
        message: '不会自动关闭的消息提示',
        duration: 0,
        showClose: true
      })
    }
  }
}
</script>
```

## 全局方法

Mark UI 为 Vue.prototype 添加了全局方法 $message。因此在 vue instance 中可以采用本页面中的方式调用 Message

## 单独引用

单独引入 Message：

```javascript
import { Message } from 'mark-ui'

Message('这是一条消息提示')
```

此时调用方法为 `Message(options)`。我们也为每个 type 定义了各自的方法，如 `Message.success(options)`

## API

### Options

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| message | 消息文字 | String | - |
| type | 主题类型 | String | info |
| duration | 显示时长，单位毫秒。设为 0 则不会自动关闭 | Number | 3000 |
| showClose | 是否显示关闭按钮 | Boolean | false |
| center | 文字是否居中 | Boolean | false |
| onClose | 关闭时的回调函数 | Function | - |

### type 可选值

| 值 | 说明 |
|------|------|
| success | 成功 |
| warning | 警告 |
| info | 消息 |
| error | 错误 |

### 方法

| 方法名 | 说明 | 参数 |
|--------|------|------|
| Message | 显示消息提示 | options |
| Message.success | 显示成功消息 | message 或 options |
| Message.warning | 显示警告消息 | message 或 options |
| Message.info | 显示信息消息 | message 或 options |
| Message.error | 显示错误消息 | message 或 options |
| Message.close | 关闭当前消息 | - |
| Message.closeAll | 关闭所有消息 | - |