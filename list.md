# List 列表

> 用于展示一系列信息的列表组件

## 基本用法

基础的列表展示，可以承载文字、列表、图片、段落等内容

```vue
<template>
  <view>
    <m-list>
      <m-list-item title="标题文字" />
      <m-list-item title="标题文字" label="描述信息" />
      <m-list-item title="标题文字" label="描述信息" right-text="详细信息" />
    </m-list>
  </view>
</template>
```

## 带图标

通过 `icon` 属性设置左侧图标

```vue
<template>
  <m-list>
    <m-list-item 
      title="标题文字" 
      icon="home" 
      label="描述信息"
    />
    <m-list-item 
      title="标题文字" 
      icon="user" 
      label="描述信息"
      right-text="详细信息"
    />
  </m-list>
</template>
```

## 带头像

通过 `thumb` 属性设置左侧缩略图

```vue
<template>
  <m-list>
    <m-list-item 
      title="标题文字" 
      thumb="/static/avatar.png"
      label="描述信息"
    />
    <m-list-item 
      title="标题文字" 
      thumb="/static/avatar.png"
      label="描述信息"
      right-text="详细信息"
    />
  </m-list>
</template>
```

## 右侧内容

可以设置右侧显示箭头、开关、文字等内容

```vue
<template>
  <m-list>
    <!-- 显示箭头 -->
    <m-list-item 
      title="标题文字" 
      show-arrow
      @click="onClick"
    />
    
    <!-- 显示开关 -->
    <m-list-item title="标题文字">
      <template #right>
        <m-switch v-model="switchValue" />
      </template>
    </m-list-item>
    
    <!-- 显示文字 -->
    <m-list-item 
      title="标题文字" 
      right-text="详细信息"
    />
  </m-list>
</template>

<script>
export default {
  data() {
    return {
      switchValue: false
    }
  },
  methods: {
    onClick() {
      console.log('点击了列表项')
    }
  }
}
</script>
```

## 信息列表

用于展示详细信息的列表

```vue
<template>
  <m-info-list>
    <m-info-list-item label="姓名" value="张三" />
    <m-info-list-item label="手机号" value="138****8888" />
    <m-info-list-item label="邮箱" value="zhangsan@example.com" />
    <m-info-list-item label="地址" value="北京市朝阳区xxx街道xxx号" />
  </m-info-list>
</template>
```

## 可点击列表

设置 `clickable` 属性来开启点击反馈

```vue
<template>
  <m-list>
    <m-list-item 
      title="标题文字" 
      clickable
      @click="onClick"
    />
    <m-list-item 
      title="标题文字" 
      clickable
      show-arrow
      @click="onClick"
    />
  </m-list>
</template>
```

## API

### List Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| border | 是否显示边框 | Boolean | true |

### ListItem Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| title | 左侧标题 | String | - |
| label | 标题下方的描述信息 | String | - |
| icon | 左侧图标名称 | String | - |
| thumb | 左侧图片地址 | String | - |
| right-text | 右侧文字 | String | - |
| show-arrow | 是否显示右侧箭头 | Boolean | false |
| clickable | 是否开启点击反馈 | Boolean | false |
| border | 是否显示下边框 | Boolean | true |
| disabled | 是否禁用 | Boolean | false |

### ListItem Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击列表项时触发 | - |

### ListItem Slots

| 名称 | 说明 |
|------|------|
| default | 自定义内容 |
| icon | 自定义左侧图标 |
| title | 自定义标题 |
| label | 自定义描述信息 |
| right | 自定义右侧内容 |

### InfoList Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| border | 是否显示边框 | Boolean | true |

### InfoListItem Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| label | 左侧标签 | String | - |
| value | 右侧值 | String | - |
| border | 是否显示下边框 | Boolean | true |