# Form 表单

由输入框、选择器、单选框、多选框等控件组成，用以收集、校验、提交数据。

## 基础用法

最基础的表单包括各种输入表单项，比如input、select、radio、checkbox等。

```vue
<template>
  <view>
    <m-form :model="form" label-width="120rpx">
      <m-form-item label="活动名称">
        <m-input v-model="form.name" placeholder="请输入活动名称"></m-input>
      </m-form-item>
      
      <m-form-item label="活动区域">
        <m-select v-model="form.region" placeholder="请选择活动区域">
          <m-option label="区域一" value="shanghai"></m-option>
          <m-option label="区域二" value="beijing"></m-option>
        </m-select>
      </m-form-item>
      
      <m-form-item label="活动时间">
        <m-date-picker v-model="form.date" placeholder="选择日期"></m-date-picker>
      </m-form-item>
      
      <m-form-item label="即时配送">
        <m-switch v-model="form.delivery"></m-switch>
      </m-form-item>
      
      <m-form-item label="活动性质">
        <m-checkbox-group v-model="form.type">
          <m-checkbox label="美食/餐厅线上活动" name="type"></m-checkbox>
          <m-checkbox label="地推活动" name="type"></m-checkbox>
          <m-checkbox label="线下主题活动" name="type"></m-checkbox>
        </m-checkbox-group>
      </m-form-item>
      
      <m-form-item label="特殊资源">
        <m-radio-group v-model="form.resource">
          <m-radio label="线上品牌商赞助"></m-radio>
          <m-radio label="线下场地免费"></m-radio>
        </m-radio-group>
      </m-form-item>
      
      <m-form-item label="活动形式">
        <m-input type="textarea" v-model="form.desc" placeholder="请输入内容"></m-input>
      </m-form-item>
      
      <m-form-item>
        <m-button type="primary" @click="onSubmit">立即创建</m-button>
        <m-button @click="onCancel">取消</m-button>
      </m-form-item>
    </m-form>
  </view>
</template>

<script>
export default {
  data() {
    return {
      form: {
        name: '',
        region: '',
        date: '',
        delivery: false,
        type: [],
        resource: '',
        desc: ''
      }
    }
  },
  methods: {
    onSubmit() {
      console.log('submit!', this.form)
    },
    onCancel() {
      console.log('cancel!')
    }
  }
}
</script>
```

## 行内表单

当垂直方向空间受限且表单较简单时，可以在一行内放置表单。

```vue
<template>
  <view>
    <m-form :model="form" :inline="true" label-width="100rpx">
      <m-form-item label="审批人">
        <m-input v-model="form.user" placeholder="审批人"></m-input>
      </m-form-item>
      
      <m-form-item label="活动区域">
        <m-select v-model="form.region" placeholder="活动区域">
          <m-option label="区域一" value="shanghai"></m-option>
          <m-option label="区域二" value="beijing"></m-option>
        </m-select>
      </m-form-item>
      
      <m-form-item>
        <m-button type="primary" @click="onSubmit">查询</m-button>
      </m-form-item>
    </m-form>
  </view>
</template>

<script>
export default {
  data() {
    return {
      form: {
        user: '',
        region: ''
      }
    }
  },
  methods: {
    onSubmit() {
      console.log('submit!', this.form)
    }
  }
}
</script>
```

## 对齐方式

根据具体目标和制约因素，选择最佳的标签对齐方式。

```vue
<template>
  <view>
    <!-- 右对齐，默认 -->
    <m-form :model="form" label-width="120rpx" label-position="right">
      <m-form-item label="名称">
        <m-input v-model="form.name"></m-input>
      </m-form-item>
      <m-form-item label="活动区域">
        <m-input v-model="form.region"></m-input>
      </m-form-item>
    </m-form>
    
    <!-- 左对齐 -->
    <m-form :model="form" label-width="120rpx" label-position="left">
      <m-form-item label="名称">
        <m-input v-model="form.name"></m-input>
      </m-form-item>
      <m-form-item label="活动区域">
        <m-input v-model="form.region"></m-input>
      </m-form-item>
    </m-form>
    
    <!-- 顶部对齐 -->
    <m-form :model="form" label-position="top">
      <m-form-item label="名称">
        <m-input v-model="form.name"></m-input>
      </m-form-item>
      <m-form-item label="活动区域">
        <m-input v-model="form.region"></m-input>
      </m-form-item>
    </m-form>
  </view>
</template>
```

## 表单验证

Form 组件提供了表单验证的功能，只需要通过 `rules` 属性传入约定的验证规则，并将 Form-Item 的 `prop` 属性设置为需校验的字段名即可。

```vue
<template>
  <view>
    <m-form :model="form" :rules="rules" ref="form" label-width="120rpx">
      <m-form-item label="活动名称" prop="name">
        <m-input v-model="form.name" placeholder="请输入活动名称"></m-input>
      </m-form-item>
      
      <m-form-item label="活动区域" prop="region">
        <m-select v-model="form.region" placeholder="请选择活动区域">
          <m-option label="区域一" value="shanghai"></m-option>
          <m-option label="区域二" value="beijing"></m-option>
        </m-select>
      </m-form-item>
      
      <m-form-item label="活动时间" prop="date">
        <m-date-picker v-model="form.date" placeholder="选择日期"></m-date-picker>
      </m-form-item>
      
      <m-form-item label="活动性质" prop="type">
        <m-checkbox-group v-model="form.type">
          <m-checkbox label="美食/餐厅线上活动" name="type"></m-checkbox>
          <m-checkbox label="地推活动" name="type"></m-checkbox>
          <m-checkbox label="线下主题活动" name="type"></m-checkbox>
        </m-checkbox-group>
      </m-form-item>
      
      <m-form-item label="特殊资源" prop="resource">
        <m-radio-group v-model="form.resource">
          <m-radio label="线上品牌商赞助"></m-radio>
          <m-radio label="线下场地免费"></m-radio>
        </m-radio-group>
      </m-form-item>
      
      <m-form-item label="活动形式" prop="desc">
        <m-input type="textarea" v-model="form.desc" placeholder="请输入内容"></m-input>
      </m-form-item>
      
      <m-form-item>
        <m-button type="primary" @click="submitForm">立即创建</m-button>
        <m-button @click="resetForm">重置</m-button>
      </m-form-item>
    </m-form>
  </view>
</template>

<script>
export default {
  data() {
    return {
      form: {
        name: '',
        region: '',
        date: '',
        type: [],
        resource: '',
        desc: ''
      },
      rules: {
        name: [
          { required: true, message: '请输入活动名称', trigger: 'blur' },
          { min: 3, max: 5, message: '长度在 3 到 5 个字符', trigger: 'blur' }
        ],
        region: [
          { required: true, message: '请选择活动区域', trigger: 'change' }
        ],
        date: [
          { type: 'date', required: true, message: '请选择日期', trigger: 'change' }
        ],
        type: [
          { type: 'array', required: true, message: '请至少选择一个活动性质', trigger: 'change' }
        ],
        resource: [
          { required: true, message: '请选择活动资源', trigger: 'change' }
        ],
        desc: [
          { required: true, message: '请填写活动形式', trigger: 'blur' }
        ]
      }
    }
  },
  methods: {
    submitForm() {
      this.$refs.form.validate((valid) => {
        if (valid) {
          console.log('submit!', this.form)
        } else {
          console.log('error submit!!')
          return false
        }
      })
    },
    resetForm() {
      this.$refs.form.resetFields()
    }
  }
}
</script>
```

## 自定义校验规则

这个例子中展示了如何使用自定义验证规则来完成密码的二次验证。

```vue
<template>
  <view>
    <m-form :model="form" :rules="rules" ref="form" label-width="120rpx">
      <m-form-item label="密码" prop="pass">
        <m-input type="password" v-model="form.pass" placeholder="请输入密码"></m-input>
      </m-form-item>
      
      <m-form-item label="确认密码" prop="checkPass">
        <m-input type="password" v-model="form.checkPass" placeholder="请再次输入密码"></m-input>
      </m-form-item>
      
      <m-form-item label="年龄" prop="age">
        <m-input v-model.number="form.age" placeholder="请输入年龄"></m-input>
      </m-form-item>
      
      <m-form-item>
        <m-button type="primary" @click="submitForm">提交</m-button>
        <m-button @click="resetForm">重置</m-button>
      </m-form-item>
    </m-form>
  </view>
</template>

<script>
export default {
  data() {
    const validatePass = (rule, value, callback) => {
      if (value === '') {
        callback(new Error('请输入密码'))
      } else {
        if (this.form.checkPass !== '') {
          this.$refs.form.validateField('checkPass')
        }
        callback()
      }
    }
    
    const validatePass2 = (rule, value, callback) => {
      if (value === '') {
        callback(new Error('请再次输入密码'))
      } else if (value !== this.form.pass) {
        callback(new Error('两次输入密码不一致!'))
      } else {
        callback()
      }
    }
    
    return {
      form: {
        pass: '',
        checkPass: '',
        age: ''
      },
      rules: {
        pass: [
          { validator: validatePass, trigger: 'blur' }
        ],
        checkPass: [
          { validator: validatePass2, trigger: 'blur' }
        ],
        age: [
          { required: true, message: '年龄不能为空', trigger: 'blur' },
          { type: 'number', message: '年龄必须为数字值', trigger: 'blur' }
        ]
      }
    }
  },
  methods: {
    submitForm() {
      this.$refs.form.validate((valid) => {
        if (valid) {
          console.log('submit!', this.form)
        } else {
          console.log('error submit!!')
          return false
        }
      })
    },
    resetForm() {
      this.$refs.form.resetFields()
    }
  }
}
</script>
```

## 表单项的增减

```vue
<template>
  <view>
    <m-form :model="dynamicValidateForm" ref="dynamicValidateForm" label-width="120rpx">
      <m-form-item
        prop="email"
        label="邮箱"
        :rules="[
          { required: true, message: '请输入邮箱地址', trigger: 'blur' },
          { type: 'email', message: '请输入正确的邮箱地址', trigger: ['blur', 'change'] }
        ]"
      >
        <m-input v-model="dynamicValidateForm.email" placeholder="请输入邮箱"></m-input>
      </m-form-item>
      
      <m-form-item
        v-for="(domain, index) in dynamicValidateForm.domains"
        :label="'域名' + index"
        :key="domain.key"
        :prop="'domains.' + index + '.value'"
        :rules="{
          required: true, message: '域名不能为空', trigger: 'blur'
        }"
      >
        <m-input v-model="domain.value" placeholder="请输入域名"></m-input>
        <m-button @click.prevent="removeDomain(domain)">删除</m-button>
      </m-form-item>
      
      <m-form-item>
        <m-button type="primary" @click="submitForm">提交</m-button>
        <m-button @click="addDomain">新增域名</m-button>
        <m-button @click="resetForm">重置</m-button>
      </m-form-item>
    </m-form>
  </view>
</template>

<script>
export default {
  data() {
    return {
      dynamicValidateForm: {
        domains: [{
          key: 1,
          value: ''
        }],
        email: ''
      }
    }
  },
  methods: {
    submitForm() {
      this.$refs.dynamicValidateForm.validate((valid) => {
        if (valid) {
          console.log('submit!', this.dynamicValidateForm)
        } else {
          console.log('error submit!!')
          return false
        }
      })
    },
    resetForm() {
      this.$refs.dynamicValidateForm.resetFields()
    },
    removeDomain(item) {
      const index = this.dynamicValidateForm.domains.indexOf(item)
      if (index !== -1) {
        this.dynamicValidateForm.domains.splice(index, 1)
      }
    },
    addDomain() {
      this.dynamicValidateForm.domains.push({
        key: Date.now(),
        value: ''
      })
    }
  }
}
</script>
```

## API

### Form Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| model | 表单数据对象 | Object | — | — |
| rules | 表单验证规则 | Object | — | — |
| label-width | 表单域标签的宽度 | String/Number | — | 120rpx |
| label-position | 表单域标签的位置 | String | left/right/top | right |
| size | 用于控制该表单内组件的尺寸 | String | mini/small/medium/large | medium |
| disabled | 是否禁用该表单内的所有组件 | Boolean | — | false |
| hide-required-asterisk | 是否隐藏必填字段的标签旁边的红色星号 | Boolean | — | false |
| show-message | 是否显示校验错误信息 | Boolean | — | true |
| inline-message | 是否以行内形式展示校验信息 | Boolean | — | false |
| status-icon | 是否在输入框中显示校验结果反馈图标 | Boolean | — | false |

### Form Methods

| 方法名 | 说明 | 参数 |
|--------|------|------|
| validate | 对整个表单进行校验的方法 | Function(callback: Function(boolean, object)) |
| validateField | 对部分表单字段进行校验的方法 | Function(props: array \| string, callback: Function(errorMessage)) |
| resetFields | 对整个表单进行重置，将所有字段值重置为初始值并移除校验结果 | — |
| clearValidate | 移除表单项的校验结果 | Function(props: array \| string) |

### Form Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| validate | 任一表单项被校验后触发 | 被校验的表单项 prop 值，校验是否通过，错误消息（如果存在） |

### Form-Item Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| prop | 表单域 model 字段 | String | — | — |
| label | 标签文本 | String | — | — |
| label-width | 表单域标签的宽度 | String/Number | — | — |
| required | 是否必填 | Boolean | — | false |
| rules | 表单验证规则 | Object/Array | — | — |
| error | 表单域验证错误信息 | String | — | — |
| show-message | 是否显示校验错误信息 | Boolean | — | true |
| inline-message | 以行内形式展示校验信息 | Boolean | — | false |
| size | 用于控制该表单域下组件的尺寸 | String | mini/small/medium/large | — |

### Form-Item Slots

| 名称 | 说明 |
|------|------|
| default | Form Item 的内容 |
| label | 标签文本的内容 |

## 样式变量

组件提供了以下 CSS 变量，可用于自定义样式：

```css
:root {
  /* 表单基础样式 */
  --m-form-label-font-size: 28rpx;
  --m-form-label-color: #606266;
  --m-form-label-line-height: 40rpx;
  
  /* 表单项样式 */
  --m-form-item-margin-bottom: 44rpx;
  --m-form-item-label-padding: 0 24rpx 0 0;
  
  /* 错误信息样式 */
  --m-form-item-error-color: #f56c6c;
  --m-form-item-error-font-size: 24rpx;
  --m-form-item-error-line-height: 1;
  --m-form-item-error-padding-top: 8rpx;
  
  /* 必填星号样式 */
  --m-form-item-asterisk-color: #f56c6c;
  --m-form-item-asterisk-margin-right: 8rpx;
}
```

## 注意事项

1. 表单验证基于 async-validator 库
2. 当一个 form-item 中只有一个 input 时，按下回车键会触发该表单的提交事件
3. 表单验证规则的 trigger 支持 blur、change 等事件
4. 自定义验证规则需要通过 validator 函数实现
5. 动态增减表单项时，需要为每个表单项设置唯一的 key 值