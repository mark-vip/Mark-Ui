# Checkbox 复选框

在一组备选项中进行多选。

## 基础用法

单独使用可以表示两种状态之间的切换，写在标签中的内容为 checkbox 按钮后的介绍。

```vue
<template>
  <view>
    <m-checkbox v-model="checked">备选项</m-checkbox>
  </view>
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

## 禁用状态

多选框不可用状态。

```vue
<template>
  <view>
    <m-checkbox v-model="checked1" disabled>备选项1</m-checkbox>
    <m-checkbox v-model="checked2" disabled>备选项2</m-checkbox>
  </view>
</template>

<script>
export default {
  data() {
    return {
      checked1: false,
      checked2: true
    }
  }
}
</script>
```

## 多选框组

适用于多个勾选框绑定到同一个数组的情景，通过是否勾选来表示这一组选项中选中的项。

```vue
<template>
  <view>
    <m-checkbox-group v-model="checkList">
      <m-checkbox label="复选框 A"></m-checkbox>
      <m-checkbox label="复选框 B"></m-checkbox>
      <m-checkbox label="复选框 C"></m-checkbox>
      <m-checkbox label="复选框 D" disabled></m-checkbox>
    </m-checkbox-group>
  </view>
</template>

<script>
export default {
  data() {
    return {
      checkList: ['复选框 A', '复选框 C']
    }
  }
}
</script>
```

## 不确定状态

`indeterminate` 属性用以表示 checkbox 的不确定状态，一般用于实现全选的效果。

```vue
<template>
  <view>
    <m-checkbox 
      :indeterminate="isIndeterminate" 
      v-model="checkAll" 
      @change="handleCheckAllChange"
    >
      全选
    </m-checkbox>
    
    <m-checkbox-group v-model="checkedCities" @change="handleCheckedCitiesChange">
      <m-checkbox v-for="city in cities" :label="city" :key="city">{{ city }}</m-checkbox>
    </m-checkbox-group>
  </view>
</template>

<script>
export default {
  data() {
    return {
      checkAll: false,
      checkedCities: ['上海', '北京'],
      cities: ['上海', '北京', '广州', '深圳'],
      isIndeterminate: true
    }
  },
  methods: {
    handleCheckAllChange(val) {
      this.checkedCities = val ? this.cities : [];
      this.isIndeterminate = false;
    },
    handleCheckedCitiesChange(value) {
      let checkedCount = value.length;
      this.checkAll = checkedCount === this.cities.length;
      this.isIndeterminate = checkedCount > 0 && checkedCount < this.cities.length;
    }
  }
}
</script>
```

## 可选项目数量的限制

使用 `min` 和 `max` 属性能够限制可以被勾选的项目的数量。

```vue
<template>
  <view>
    <m-checkbox-group v-model="checkedCities" :min="1" :max="2">
      <m-checkbox v-for="city in cities" :label="city" :key="city">{{ city }}</m-checkbox>
    </m-checkbox-group>
  </view>
</template>

<script>
export default {
  data() {
    return {
      checkedCities: ['上海', '北京'],
      cities: ['上海', '北京', '广州', '深圳']
    }
  }
}
</script>
```

## 不同尺寸

Checkbox 组件提供除了默认值以外的三种尺寸，可以在不同场景下选择合适的尺寸。

```vue
<template>
  <view>
    <m-checkbox-group v-model="checkList1" size="small">
      <m-checkbox label="备选项1">备选项1</m-checkbox>
      <m-checkbox label="备选项2">备选项2</m-checkbox>
    </m-checkbox-group>
    
    <m-checkbox-group v-model="checkList2" size="medium">
      <m-checkbox label="备选项1">备选项1</m-checkbox>
      <m-checkbox label="备选项2">备选项2</m-checkbox>
    </m-checkbox-group>
    
    <m-checkbox-group v-model="checkList3" size="large">
      <m-checkbox label="备选项1">备选项1</m-checkbox>
      <m-checkbox label="备选项2">备选项2</m-checkbox>
    </m-checkbox-group>
  </view>
</template>

<script>
export default {
  data() {
    return {
      checkList1: [],
      checkList2: [],
      checkList3: []
    }
  }
}
</script>
```

## API

### Checkbox Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| value / v-model | 绑定值 | Boolean/Array/String/Number | — | false |
| label | 选中状态的值（只有在checkbox-group或者绑定对象类型为array时有效） | String/Number/Boolean | — | — |
| disabled | 是否禁用 | Boolean | — | false |
| indeterminate | 设置 indeterminate 状态，只负责样式控制 | Boolean | — | false |
| name | 原生 name 属性 | String | — | — |
| size | Checkbox 的尺寸 | String | small/medium/large | medium |
| color | 复选框的颜色 | String | — | #1890ff |

### Checkbox Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| change | 当绑定值变化时触发的事件 | 更新后的值 |

### Checkbox-group Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| value / v-model | 绑定值 | Array | — | [] |
| disabled | 是否禁用 | Boolean | — | false |
| min | 可被勾选的 checkbox 的最小数量 | Number | — | 0 |
| max | 可被勾选的 checkbox 的最大数量 | Number | — | Infinity |
| size | 多选框组尺寸 | String | mini/small/medium/large | medium |
| text-color | 按钮样式的多选组合中的字体颜色 | String | — | #606266 |
| fill | 按钮样式的多选组合中激活时的填充色和边框色 | String | — | #409EFF |

### Checkbox-group Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| change | 当绑定值变化时触发的事件 | 更新后的值 |

### Checkbox Slots

| 名称 | 说明 |
|------|------|
| default | 自定义内容 |

### Checkbox-group Slots

| 名称 | 说明 |
|------|------|
| default | 自定义内容，一般为 Checkbox |

## 样式变量

组件提供了以下 CSS 变量，可用于自定义样式：

```css
:root {
  /* 复选框基础样式 */
  --m-checkbox-font-size: 28rpx;
  --m-checkbox-font-weight: 400;
  --m-checkbox-color: #606266;
  --m-checkbox-input-height: 28rpx;
  --m-checkbox-input-width: 28rpx;
  --m-checkbox-input-border-radius: 4rpx;
  --m-checkbox-input-bg-color: #fff;
  --m-checkbox-input-border: 1px solid #dcdfe6;
  
  /* 选中状态 */
  --m-checkbox-checked-color: #409eff;
  --m-checkbox-checked-input-border-color: #409eff;
  --m-checkbox-checked-bg-color: #409eff;
  --m-checkbox-checked-icon-color: #fff;
  
  /* 禁用状态 */
  --m-checkbox-disabled-border-color: #e4e7ed;
  --m-checkbox-disabled-bg-color: #edf2fc;
  --m-checkbox-disabled-icon-color: #c0c4cc;
  --m-checkbox-disabled-checked-bg-color: #f2f6fc;
  --m-checkbox-disabled-checked-border-color: #dcdfe6;
  
  /* 不确定状态 */
  --m-checkbox-indeterminate-bg-color: #409eff;
  --m-checkbox-indeterminate-border-color: #409eff;
}
```

## 注意事项

1. 在 checkbox-group 中使用时，checkbox 的 v-model 会被忽略
2. checkbox-group 的 v-model 必须是数组类型
3. 单独使用 checkbox 时，v-model 可以是 Boolean 类型
4. indeterminate 状态只是视觉效果，不会影响实际的选中状态