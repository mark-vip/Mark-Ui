# Input 输入框

通过鼠标或键盘输入字符

## 功能特点

- 支持多种输入类型（文本、数字、密码、邮箱等）
- 支持前置/后置图标
- 支持清除功能和密码显示切换
- 支持多种尺寸和状态
- 支持表单验证和错误提示
- 支持标签和帮助文本

## 基础用法

基础的输入框用法。

```vue
<template>
  <view>
    <m-input v-model="value" placeholder="请输入内容" />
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

## 输入类型

支持多种输入类型。

```vue
<template>
  <view>
    <!-- 文本输入 -->
    <m-input v-model="text" type="text" placeholder="请输入文本" />
    
    <!-- 数字输入 -->
    <m-input v-model="number" type="number" placeholder="请输入数字" />
    
    <!-- 密码输入 -->
    <m-input v-model="password" type="password" placeholder="请输入密码" />
    
    <!-- 邮箱输入 -->
    <m-input v-model="email" type="email" placeholder="请输入邮箱" />
    
    <!-- 电话输入 -->
    <m-input v-model="tel" type="tel" placeholder="请输入电话" />
  </view>
</template>
```

## 带标签的输入框

使用 `label` 属性添加标签。

```vue
<template>
  <view>
    <m-input 
      v-model="username" 
      label="用户名" 
      placeholder="请输入用户名" 
    />
    
    <m-input 
      v-model="email" 
      label="邮箱" 
      :required="true"
      placeholder="请输入邮箱" 
    />
  </view>
</template>
```

## 不同尺寸

通过 `size` 属性可以设置输入框的尺寸，支持四种尺寸。

```vue
<template>
  <view>
    <m-input size="mini" placeholder="迷你输入框" v-model="value1"></m-input>
    <m-input size="small" placeholder="小型输入框" v-model="value2"></m-input>
    <m-input size="medium" placeholder="中等输入框" v-model="value3"></m-input>
    <m-input size="large" placeholder="大型输入框" v-model="value4"></m-input>
  </view>
</template>
```

## 可清除

通过 `clearable` 属性可以显示清除按钮。

```vue
<template>
  <view>
    <m-input placeholder="可清除输入框" clearable v-model="value"></m-input>
  </view>
</template>
```

## 密码输入框

通过 `show-password` 属性可以显示密码切换按钮。

```vue
<template>
  <view>
    <m-input type="password" placeholder="请输入密码" show-password v-model="password"></m-input>
  </view>
</template>
```

## 带图标的输入框

带有图标标记输入类型

```vue
<template>
  <view>
    <!-- 前置图标 -->
    <m-input 
      v-model="search" 
      prefix-icon="icon-sousuo" 
      placeholder="请输入搜索内容" 
    />
    
    <!-- 后置图标 -->
    <m-input 
      v-model="date" 
      suffix-icon="icon-riqi" 
      placeholder="请选择日期" 
    />
    
    <!-- 同时使用前置和后置图标 -->
    <m-input 
      v-model="value" 
      prefix-icon="icon-yonghu"
      suffix-icon="icon-xiangxia"
      placeholder="请选择用户" 
    />
  </view>
</template>
```

## 禁用状态

通过 `disabled` 属性可以禁用输入框。

```vue
<template>
  <view>
    <m-input placeholder="禁用状态" disabled value="禁用的输入框"></m-input>
  </view>
</template>
```

## 只读状态

通过 `readonly` 属性可以设置输入框为只读状态。

```vue
<template>
  <view>
    <m-input placeholder="只读状态" readonly value="只读的输入框"></m-input>
  </view>
</template>
```

## 字符限制

通过 `maxlength` 属性限制输入字符数量。

```vue
<template>
  <view>
    <m-input 
      v-model="value" 
      :maxlength="20" 
      placeholder="最多输入20个字符" 
    />
  </view>
</template>
```

## 错误状态

通过 `error-message` 属性可以显示错误信息。

```vue
<template>
  <view>
    <m-input 
      label="邮箱" 
      placeholder="请输入邮箱" 
      error-message="邮箱格式不正确" 
      v-model="email"
    ></m-input>
  </view>
</template>
```

## 帮助信息

通过 `help-text` 属性可以显示帮助信息。

```vue
<template>
  <view>
    <m-input 
      label="手机号" 
      placeholder="请输入手机号" 
      help-text="请输入11位手机号码" 
      v-model="phone"
    ></m-input>
  </view>
</template>
```

## 复合型输入框

可前置或后置元素，一般为标签或按钮

```vue
<template>
  <view>
    <m-input v-model="value" placeholder="请输入网址">
      <template #prepend>Http://</template>
    </m-input>
    
    <m-input v-model="value" placeholder="请输入邮箱">
      <template #append>.com</template>
    </m-input>
  </view>
</template>
```

## API

### Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| value / v-model | 绑定值 | String / Number | - | - |
| type | 输入框类型 | String | text / number / idcard / digit / password / tel / email | text |
| placeholder | 占位符 | String | - | 请输入内容 |
| label | 标签 | String | - | - |
| required | 是否必填 | Boolean | true / false | false |
| size | 输入框尺寸 | String | mini / small / medium / large | medium |
| disabled | 是否禁用 | Boolean | true / false | false |
| readonly | 是否只读 | Boolean | true / false | false |
| clearable | 是否可清除 | Boolean | true / false | false |
| show-password | 是否显示密码切换 | Boolean | true / false | false |
| prefix-icon | 前置图标 | String | - | - |
| suffix-icon | 后置图标 | String | - | - |
| maxlength | 最大长度 | String / Number | - | 140 |
| error-message | 错误信息 | String | - | - |
| help-text | 帮助信息 | String | - | - |
| focus | 是否自动获取焦点 | Boolean | true / false | false |
| confirm-type | 确认按钮类型 | String | send / search / next / go / done | done |
| cursor-spacing | 光标与键盘的距离 | Number | - | 0 |
| selection-start | 光标起始位置 | Number | - | -1 |
| selection-end | 光标结束位置 | Number | - | -1 |
| adjust-position | 键盘弹起时是否自动上推页面 | Boolean | true / false | true |
| hold-keyboard | 是否保持键盘不收起 | Boolean | true / false | false |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| input | 输入时触发 | (value: string) |
| change | 值改变时触发 | (value: string) |
| focus | 获取焦点时触发 | (event: Event) |
| blur | 失去焦点时触发 | (event: Event) |
| confirm | 点击确认按钮时触发 | (event: Event) |
| clear | 点击清除按钮时触发 | - |
| keyboardheightchange | 键盘高度变化时触发 | (event: Event) |

## 主题定制

### CSS 变量

组件提供了下列 CSS 变量，可用于自定义样式。

| 名称 | 默认值 | 描述 |
|------|--------|------|
| --input-height-mini | 28px | 迷你输入框高度 |
| --input-height-small | 32px | 小型输入框高度 |
| --input-height-medium | 36px | 中等输入框高度 |
| --input-height-large | 40px | 大型输入框高度 |
| --input-padding | 0 12px | 输入框内边距 |
| --input-border-color | #dcdfe6 | 边框颜色 |
| --input-border-radius | 4px | 边框圆角 |
| --input-bg-color | #ffffff | 背景颜色 |
| --input-text-color | #606266 | 文字颜色 |
| --input-placeholder-color | #c0c4cc | 占位符颜色 |