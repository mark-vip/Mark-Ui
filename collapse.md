# Collapse 折叠面板

> 可以折叠/展开的内容区域

## 基本用法

通过 `v-model` 控制当前激活的面板

```vue
<template>
  <view>
    <m-collapse v-model="activeNames">
      <m-collapse-item title="标题1" name="1">
        <text>内容1</text>
      </m-collapse-item>
      <m-collapse-item title="标题2" name="2">
        <text>内容2</text>
      </m-collapse-item>
    </m-collapse>
  </view>
</template>

<script>
export default {
  data() {
    return {
      activeNames: ['1']
    }
  }
}
</script>
```

## 手风琴模式

设置 `accordion` 属性来开启手风琴模式，最多展开一个面板

```vue
<template>
  <m-collapse v-model="activeName" accordion>
    <m-collapse-item title="标题1" name="1">
      <text>内容1</text>
    </m-collapse-item>
    <m-collapse-item title="标题2" name="2">
      <text>内容2</text>
    </m-collapse-item>
  </m-collapse>
</template>

<script>
export default {
  data() {
    return {
      activeName: '1'
    }
  }
}
</script>
```

## 禁用状态

通过 `disabled` 属性来禁用单个面板

```vue
<template>
  <m-collapse v-model="activeNames">
    <m-collapse-item title="标题1" name="1">
      <text>内容1</text>
    </m-collapse-item>
    <m-collapse-item title="标题2" name="2" disabled>
      <text>内容2（禁用）</text>
    </m-collapse-item>
  </m-collapse>
</template>
```

## API

### Collapse Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| v-model | 当前激活的面板 | Array / String | - |
| accordion | 是否开启手风琴模式 | Boolean | false |
| border | 是否显示边框 | Boolean | true |

### Collapse Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| change | 切换面板时触发 | activeNames: Array / String |

### CollapseItem Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| name | 唯一标识符 | String / Number | - |
| title | 标题栏左侧内容 | String | - |
| disabled | 是否禁用 | Boolean | false |
| border | 是否显示边框 | Boolean | true |

### CollapseItem Slots

| 名称 | 说明 |
|------|------|
| default | 面板内容 |
| title | 自定义标题栏左侧内容 |
| right-icon | 自定义右侧图标 |