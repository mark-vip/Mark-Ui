# Modal 模态框

在保留当前页面状态的情况下，告知用户并承载相关操作。

## 功能特点

- 支持自定义标题和内容
- 支持自定义头部和底部
- 支持点击遮罩层关闭
- 支持自定义宽度和高度
- 平滑的动画效果
- 支持 v-model 双向绑定

## 基础用法

最简单的模态框用法。

```vue
<template>
  <view>
    <m-button @click="visible = true">打开模态框</m-button>
    
    <m-modal v-model="visible" title="提示">
      <view>这是一段信息</view>
    </m-modal>
  </view>
</template>

<script>
export default {
  data() {
    return {
      visible: false
    }
  }
}
</script>
```

## 自定义头部

可以自定义模态框的头部内容。

```vue
<template>
  <view>
    <m-button @click="visible = true">自定义头部</m-button>
    
    <m-modal v-model="visible">
      <template #header>
        <view style="display: flex; align-items: center;">
          <m-icon name="warning" color="#ff9500" />
          <text style="margin-left: 8px; font-weight: bold;">警告</text>
        </view>
      </template>
      
      <view>这是一个警告信息</view>
    </m-modal>
  </view>
</template>

<script>
export default {
  data() {
    return {
      visible: false
    }
  }
}
</script>
```

## 自定义底部

可以自定义模态框的底部按钮。

```vue
<template>
  <view>
    <m-button @click="visible = true">自定义底部</m-button>
    
    <m-modal v-model="visible" title="确认删除">
      <view>确定要删除这条记录吗？删除后无法恢复。</view>
      
      <template #footer>
        <m-button size="small" @click="visible = false">取消</m-button>
        <m-button type="danger" size="small" @click="handleDelete">删除</m-button>
      </template>
    </m-modal>
  </view>
</template>

<script>
export default {
  data() {
    return {
      visible: false
    }
  },
  methods: {
    handleDelete() {
      // 执行删除操作
      console.log('删除成功')
      this.visible = false
    }
  }
}
</script>
```

## 不显示关闭按钮

设置 `show-close` 为 `false` 可以隐藏关闭按钮。

```vue
<template>
  <view>
    <m-button @click="visible = true">无关闭按钮</m-button>
    
    <m-modal v-model="visible" title="提示" :show-close="false">
      <view>这个模态框没有关闭按钮</view>
      
      <template #footer>
        <m-button @click="visible = false">确定</m-button>
      </template>
    </m-modal>
  </view>
</template>

<script>
export default {
  data() {
    return {
      visible: false
    }
  }
}
</script>
```

## 禁用遮罩层关闭

设置 `mask-closable` 为 `false` 可以禁用点击遮罩层关闭。

```vue
<template>
  <view>
    <m-button @click="visible = true">禁用遮罩关闭</m-button>
    
    <m-modal 
      v-model="visible" 
      title="重要提示" 
      :mask-closable="false"
    >
      <view>点击遮罩层无法关闭此模态框</view>
      
      <template #footer>
        <m-button @click="visible = false">我知道了</m-button>
      </template>
    </m-modal>
  </view>
</template>

<script>
export default {
  data() {
    return {
      visible: false
    }
  }
}
</script>
```

## 自定义尺寸

可以自定义模态框的宽度和高度。

```vue
<template>
  <view>
    <m-button @click="visible1 = true">小尺寸</m-button>
    <m-button @click="visible2 = true">大尺寸</m-button>
    <m-button @click="visible3 = true">固定高度</m-button>
    
    <!-- 小尺寸 -->
    <m-modal v-model="visible1" title="小尺寸" width="60%">
      <view>这是一个小尺寸的模态框</view>
    </m-modal>
    
    <!-- 大尺寸 -->
    <m-modal v-model="visible2" title="大尺寸" width="95%">
      <view>这是一个大尺寸的模态框</view>
    </m-modal>
    
    <!-- 固定高度 -->
    <m-modal v-model="visible3" title="固定高度" width="80%" height="400px">
      <view>这是一个固定高度的模态框</view>
    </m-modal>
  </view>
</template>

<script>
export default {
  data() {
    return {
      visible1: false,
      visible2: false,
      visible3: false
    }
  }
}
</script>
```

## 表单模态框

在模态框中使用表单。

```vue
<template>
  <view>
    <m-button @click="visible = true">添加用户</m-button>
    
    <m-modal v-model="visible" title="添加用户" width="70%">
      <m-form :model="form" label-width="80px">
        <m-form-item label="用户名" prop="username">
          <m-input v-model="form.username" placeholder="请输入用户名" />
        </m-form-item>
        
        <m-form-item label="邮箱" prop="email">
          <m-input v-model="form.email" placeholder="请输入邮箱" />
        </m-form-item>
        
        <m-form-item label="角色" prop="role">
          <m-select v-model="form.role" placeholder="请选择角色">
            <m-option label="管理员" value="admin" />
            <m-option label="用户" value="user" />
          </m-select>
        </m-form-item>
      </m-form>
      
      <template #footer>
        <m-button @click="visible = false">取消</m-button>
        <m-button type="primary" @click="handleSubmit">确定</m-button>
      </template>
    </m-modal>
  </view>
</template>

<script>
export default {
  data() {
    return {
      visible: false,
      form: {
        username: '',
        email: '',
        role: ''
      }
    }
  },
  methods: {
    handleSubmit() {
      // 提交表单
      console.log('提交表单:', this.form)
      this.visible = false
    }
  }
}
</script>
```

## API

### Props

| 参数 | 说明 | 类型 | 默认值 | 可选值 |
|------|------|------|--------|--------|
| visible / v-model | 是否显示模态框 | Boolean | false | - |
| title | 模态框标题 | String | - | - |
| show-close | 是否显示关闭按钮 | Boolean | true | - |
| mask-closable | 点击遮罩层是否关闭 | Boolean | true | - |
| width | 模态框宽度 | String | 80% | - |
| height | 模态框高度 | String | auto | - |
| center | 是否居中显示 | Boolean | true | - |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| close | 关闭模态框时触发 | - |

### Slots

| 插槽名 | 说明 |
|--------|------|
| default | 模态框内容 |
| header | 自定义头部内容 |
| footer | 自定义底部内容 |

## 样式变量

```scss
// 层级
$modal-z-index: 1000;

// 遮罩层
$modal-mask-bg: rgba(0, 0, 0, 0.5);

// 容器
$modal-bg: #fff;
$modal-border-radius: 8px;
$modal-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);

// 头部
$modal-header-padding: 20px 20px 16px;
$modal-title-font-size: 16px;
$modal-title-font-weight: 600;

// 内容
$modal-body-padding: 20px;
$modal-body-max-height: 60vh;

// 底部
$modal-footer-padding: 16px 20px 20px;

// 动画
$modal-animation-duration: 0.3s;
```

## 注意事项

1. 模态框会阻止页面滚动，关闭后会恢复
2. 模态框的层级较高，会覆盖大部分页面内容
3. 建议在模态框中避免使用过多的内容，保持简洁
4. 自定义头部时，关闭按钮需要手动处理
5. 表单模态框建议设置合适的宽度以确保表单显示完整