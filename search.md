# Search 搜索

> 用于搜索场景的输入框组件

## 基本用法

`v-model` 用于控制搜索框中的文字，`background` 可以自定义搜索框外部背景色

```vue
<template>
  <view>
    <m-search v-model="value" placeholder="请输入搜索关键词" />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: ''
    }
  }
}
</script>
```

## 事件监听

Search 组件提供了 `search` 和 `cancel` 事件，`search` 事件在点击键盘上的搜索/回车按钮后触发，`cancel` 事件在点击搜索框右侧取消按钮时触发

```vue
<template>
  <view>
    <m-search
      v-model="value"
      show-action
      placeholder="请输入搜索关键词"
      @search="onSearch"
      @cancel="onCancel"
    />
  </view>
</template>

<script>
export default {
  data() {
    return {
      value: ''
    }
  },
  methods: {
    onSearch(val) {
      console.log('搜索：', val)
    },
    onCancel() {
      console.log('取消搜索')
    }
  }
}
</script>
```

## 搜索框内容对齐

通过 `input-align` 属性设置搜索框内容的对齐方式，可选值为 `center`、`right`

```vue
<template>
  <view>
    <m-search
      v-model="value"
      placeholder="请输入搜索关键词"
      input-align="center"
    />
  </view>
</template>
```

## 禁用搜索框

通过 `disabled` 属性禁用搜索框

```vue
<template>
  <m-search
    v-model="value"
    disabled
    placeholder="请输入搜索关键词"
  />
</template>
```

## 自定义背景色

通过 `background` 属性可以设置搜索框外部的背景色，通过 `shape` 属性设置搜索框的形状，可选值为 `round`

```vue
<template>
  <view>
    <m-search
      v-model="value"
      shape="round"
      background="#4fc08d"
      placeholder="请输入搜索关键词"
    />
  </view>
</template>
```

## 自定义按钮

使用 `action` 插槽可以自定义右侧按钮，取消默认的取消按钮

```vue
<template>
  <view>
    <m-search
      v-model="value"
      show-action
      placeholder="请输入搜索关键词"
      @search="onSearch"
    >
      <template #action>
        <view @click="onSearch">搜索</view>
      </template>
    </m-search>
  </view>
</template>
```

## 自定义左侧图标

通过 `left-icon` 属性配置左侧图标，支持传入图标名称或图片链接，等同于 Icon 组件的 name 属性

```vue
<template>
  <view>
    <m-search
      v-model="value"
      left-icon="audio-o"
      placeholder="请输入搜索关键词"
    />
  </view>
</template>
```

## 在 van-cell 中使用

在 van-cell 中使用 Search 时，需要再引入 Cell 和 CellGroup 组件

```vue
<template>
  <view>
    <m-cell-group>
      <m-cell>
        <m-search
          v-model="value"
          placeholder="请输入搜索关键词"
        />
      </m-cell>
    </m-cell-group>
  </view>
</template>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| v-model | 当前输入的值 | String | - |
| label | 搜索框左侧文本 | String | - |
| shape | 搜索框形状，可选值为 `round` | String | square |
| background | 搜索框外部背景色 | String | #f2f3f5 |
| maxlength | 输入的最大字符数 | Number / String | - |
| placeholder | 占位提示文字 | String | - |
| clearable | 是否启用清除图标，点击清除图标后会清空输入框 | Boolean | true |
| clear-trigger | 显示清除图标的时机，`always` 表示输入框不为空时展示，`focus` 表示输入框聚焦且不为空时展示 | String | focus |
| autofocus | 是否自动聚焦，iOS 系统不支持该属性 | Boolean | false |
| show-action | 是否在搜索框右侧显示取消按钮 | Boolean | false |
| action-text | 取消按钮文字 | String | 取消 |
| disabled | 是否禁用输入框 | Boolean | false |
| readonly | 是否将输入框设为只读状态，只读状态下无法输入内容 | Boolean | false |
| error | 是否将输入框标红 | Boolean | false |
| input-align | 输入框内容对齐方式，可选值为 `center` `right` | String | left |
| left-icon | 输入框左侧图标名称或图片链接 | String | search |
| right-icon | 输入框右侧图标名称或图片链接 | String | - |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| search | 确定搜索时触发 | value: 当前输入值 |
| input | 输入框内容变化时触发 | value: 当前输入值 |
| focus | 输入框获得焦点时触发 | event: Event |
| blur | 输入框失去焦点时触发 | event: Event |
| clear | 点击清除按钮时触发 | event: Event |
| cancel | 点击取消按钮时触发 | - |

### Slots

| 名称 | 说明 |
|------|------|
| left | 自定义左侧内容（搜索框外） |
| action | 自定义右侧内容（搜索框外），设置`show-action`属性后展示 |
| label | 自定义左侧文本 |
| left-icon | 自定义左侧图标 |
| right-icon | 自定义右侧图标 |