# Radio 单选框

> 在一组备选项中进行单选

## 基本用法

通过 `v-model` 绑定值当前选中项的 name

```vue
<template>
  <view>
    <m-radio-group v-model="radio">
      <m-radio name="1">单选框 1</m-radio>
      <m-radio name="2">单选框 2</m-radio>
    </m-radio-group>
  </view>
</template>

<script>
export default {
  data() {
    return {
      radio: '1'
    }
  }
}
</script>
```

## 水平排列

将 `direction` 属性设置为 `horizontal` 后，单选框组会变成水平排列

```vue
<template>
  <m-radio-group v-model="radio" direction="horizontal">
    <m-radio name="1">单选框 1</m-radio>
    <m-radio name="2">单选框 2</m-radio>
  </m-radio-group>
</template>
```

## 禁用状态

通过 `disabled` 属性禁止选项切换，在 `RadioGroup` 上设置 `disabled` 可以禁用整个单选框组

```vue
<template>
  <view>
    <m-radio-group v-model="radio">
      <m-radio name="1">单选框 1</m-radio>
      <m-radio name="2" disabled>单选框 2</m-radio>
      <m-radio name="3">单选框 3</m-radio>
    </m-radio-group>
  </view>
</template>
```

## 自定义形状

将 `shape` 属性设置为 `square`，单选框的形状会变成方形

```vue
<template>
  <m-radio-group v-model="radio">
    <m-radio name="1" shape="square">单选框 1</m-radio>
    <m-radio name="2" shape="square">单选框 2</m-radio>
  </m-radio-group>
</template>
```

## 自定义颜色

通过 `checked-color` 属性设置选中状态的图标颜色

```vue
<template>
  <m-radio-group v-model="radio">
    <m-radio name="1" checked-color="#ee0a24">单选框 1</m-radio>
    <m-radio name="2" checked-color="#ee0a24">单选框 2</m-radio>
  </m-radio-group>
</template>
```

## 自定义大小

通过 `icon-size` 属性可以自定义图标的大小

```vue
<template>
  <m-radio-group v-model="radio">
    <m-radio name="1" icon-size="24px">单选框 1</m-radio>
    <m-radio name="2" icon-size="24px">单选框 2</m-radio>
  </m-radio-group>
</template>
```

## 自定义图标

通过 `icon` 插槽自定义图标，并通过 `slotProps` 判断是否为选中状态

```vue
<template>
  <m-radio-group v-model="radio">
    <m-radio name="1">
      自定义图标
      <template #icon="props">
        <image 
          class="img-icon" 
          :src="props.checked ? icon.active : icon.inactive" 
        />
      </template>
    </m-radio>
  </m-radio-group>
</template>

<script>
export default {
  data() {
    return {
      radio: '1',
      icon: {
        active: 'https://img.yzcdn.cn/vant/user-active.png',
        inactive: 'https://img.yzcdn.cn/vant/user-inactive.png'
      }
    }
  }
}
</script>

<style>
.img-icon {
  width: 20px;
  height: 20px;
}
</style>
```

## 左侧文本

将 `label-position` 属性设置为 `left`，可以将文本位置调整到单选框左侧

```vue
<template>
  <m-radio-group v-model="radio">
    <m-radio name="1" label-position="left">单选框 1</m-radio>
    <m-radio name="2" label-position="left">单选框 2</m-radio>
  </m-radio-group>
</template>
```

## 单独使用

当 Radio 单独使用时，可以通过 `v-model` 绑定选中状态

```vue
<template>
  <m-radio v-model="checked">单选框</m-radio>
</template>

<script>
export default {
  data() {
    return {
      checked: true
    }
  }
}
</script>
```

## API

### RadioGroup Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| v-model | 当前选中项的标识符 | any | - |
| disabled | 是否禁用所有单选框 | Boolean | false |
| direction | 排列方向 | String | vertical |
| icon-size | 所有单选框的图标大小 | String | 20px |
| checked-color | 所有单选框的选中状态颜色 | String | #1989fa |

### Radio Props

| 参数 | 说明 | 类型 | 默认值 |
|------|------|------|--------|
| name | 标识符 | any | - |
| shape | 形状 | String | round |
| disabled | 是否禁用 | Boolean | false |
| label-disabled | 是否禁用文本内容点击 | Boolean | false |
| label-position | 文本位置 | String | right |
| icon-size | 图标大小 | String | 20px |
| checked-color | 选中状态颜色 | String | #1989fa |

### RadioGroup Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| change | 当绑定值变化时触发的事件 | 当前选中项的 name |

### Radio Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击单选框时触发 | event: Event |

### Radio Slots

| 名称 | 说明 | SlotProps |
|------|------|-----------|
| default | 自定义文本 | - |
| icon | 自定义图标 | checked: 是否为选中状态 |