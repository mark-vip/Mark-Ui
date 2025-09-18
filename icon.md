# Icon 图标

图标组件，支持字体图标和图片图标两种模式。

## 功能特点

- 支持字体图标（iconfont）和图片图标
- 多种预设尺寸和颜色
- 支持自定义大小、颜色和样式
- 支持旋转和旋转动画
- 支持点击事件

## 基础用法

### 字体图标

```vue
<template>
  <view>
    <!-- 使用图标名称 -->
    <m-icon name="sousuo" />
    <m-icon name="tianxie" />
    <m-icon name="tianjia" />
    
    <!-- 使用完整类名 -->
    <m-icon name="icon-sousuo" />
    <m-icon name="icon-tianxie" />
  </view>
</template>
```

### 图片图标

```vue
<template>
  <view>
    <!-- 本地图片 -->
    <m-icon name="/static/images/icon.png" />
    
    <!-- 网络图片 -->
    <m-icon name="https://example.com/icon.png" />
    
    <!-- Base64图片 -->
    <m-icon name="data:image/png;base64,..." />
  </view>
</template>
```

## 图标尺寸

### 预设尺寸

```vue
<template>
  <view>
    <m-icon name="sousuo" class="m-icon--small" />
    <m-icon name="sousuo" />
    <m-icon name="sousuo" class="m-icon--large" />
    <m-icon name="sousuo" class="m-icon--xlarge" />
  </view>
</template>
```

### 自定义尺寸

```vue
<template>
  <view>
    <!-- 数字（自动添加px） -->
    <m-icon name="sousuo" :size="16" />
    <m-icon name="sousuo" :size="24" />
    <m-icon name="sousuo" :size="32" />
    
    <!-- 字符串 -->
    <m-icon name="sousuo" size="2em" />
    <m-icon name="sousuo" size="20px" />
  </view>
</template>
```

## 图标颜色

### 预设颜色

```vue
<template>
  <view>
    <m-icon name="sousuo" class="m-icon--primary" />
    <m-icon name="sousuo" class="m-icon--success" />
    <m-icon name="sousuo" class="m-icon--warning" />
    <m-icon name="sousuo" class="m-icon--danger" />
    <m-icon name="sousuo" class="m-icon--info" />
  </view>
</template>
```

### 自定义颜色

通过 `color` 属性可以设置图标的颜色。

```vue
<template>
  <view>
    <m-icon name="chenggong" color="#409eff"></m-icon>
    <m-icon name="chenggong" color="#67c23a"></m-icon>
    <m-icon name="yichang" color="#e6a23c"></m-icon>
    <m-icon name="shibai" color="#f56c6c"></m-icon>
    <m-icon name="tongzhi" color="#909399"></m-icon>
  </view>
</template>
```

## 在按钮中使用

图标常用于按钮组件中，提供更好的视觉效果。

```vue
<template>
  <view>
    <m-button icon="sousuo">搜索</m-button>
    <m-button icon="tianjia" type="primary">添加</m-button>
    <m-button icon="shanchu" type="danger">删除</m-button>
    <m-button icon="tianxie">编辑</m-button>
  </view>
</template>
```

## 可点击图标

通过 `clickable` 属性可以让图标支持点击，并监听 `click` 事件。

```vue
<template>
  <view>
    <m-icon name="sousuo" clickable @click="handleSearch"></m-icon>
    <m-icon name="tianjia" clickable color="#007AFF" @click="handleAdd"></m-icon>
    <m-icon name="shanchu" clickable color="#FF3B30" @click="handleDelete"></m-icon>
  </view>
</template>

<script>
export default {
  methods: {
    handleSearch() {
      console.log('执行搜索')
    },
    handleAdd() {
      console.log('添加内容')
    },
    handleDelete() {
      console.log('删除内容')
    }
  }
}
</script>
```

## 图片图标

支持使用图片作为图标，自动识别图片路径。

```vue
<template>
  <view>
    <m-icon name="/static/icon.png" size="24"></m-icon>
    <m-icon name="https://example.com/icon.png" size="32"></m-icon>
  </view>
</template>
```

## 可用图标

组件集成了阿里矢量图标库中的精选图标：

### 基础操作图标
- `sousuo` - 搜索
- `tianxie` - 填写/编辑
- `tianjia` - 添加
- `shanchu` - 删除
- `fanhui` - 返回
- `saomiao` - 扫描

### 状态图标
- `chenggong` - 成功
- `shibai` - 失败
- `yichang` - 异常
- `tongzhi` - 通知

### 更多图标

项目中包含更多图标，完整列表请查看：
- `components/m-icon/font/iconfont.json` - 图标详细信息
- `components/m-icon/font/demo_index.html` - 图标预览页面

## 添加新图标

### 1. 访问阿里矢量图标库

访问 [iconfont.cn](https://www.iconfont.cn/)，搜索并添加需要的图标到项目（项目ID: 4952030）。

### 2. 下载更新

1. 在项目页面点击「下载至本地」
2. 解压文件并复制到以下位置：
   - `components/m-icon/font/` - 组件字体文件
   - `static/fonts/` - 静态资源文件

### 3. 使用新图标

```vue
<template>
  <view>
    <!-- 使用新添加的图标 -->
    <m-icon name="新图标名称"></m-icon>
  </view>
</template>
```

> 💡 **提示**：详细的图标添加指南请参考 [阿里矢量图标库集成指南](./icon-iconfont.md)

## API

### Props

| 参数 | 说明 | 类型 | 可选值 | 默认值 |
|------|------|------|--------|--------|
| name | 图标名称或图片路径 | String | - | - |
| size | 图标大小 | String / Number | - | - |
| color | 图标颜色 | String | - | - |
| prefix | 图标类型/前缀 | String | - | m-icon |
| bold | 是否加粗 | Boolean | true / false | false |
| rotate | 旋转角度 | String / Number | - | 0 |
| spin | 是否旋转动画 | Boolean | true / false | false |
| image-mode | 图片模式（当name为图片路径时） | String | 见uni-app image组件mode属性 | aspectFit |
| custom-style | 自定义样式 | Object | - | {} |
| clickable | 是否可点击 | Boolean | true / false | false |

### Events

| 事件名 | 说明 | 回调参数 |
|--------|------|----------|
| click | 点击图标时触发（需要设置clickable为true） | (event: Event) |

## 主题定制

### CSS 变量

组件提供了下列 CSS 变量，可用于自定义样式。

| 名称 | 默认值 | 描述 |
|------|--------|------|
| --icon-font-size | 16px | 默认图标大小 |
| --icon-color | #606266 | 默认图标颜色 |
| --icon-hover-scale | 1.1 | 悬浮时缩放比例 |
| --icon-active-scale | 0.95 | 激活时缩放比例 |
| --icon-transition-duration | 0.3s | 过渡动画时长 |

### 预设样式类

组件提供了一些预设的样式类：

```vue
<template>
  <view>
    <!-- 预设尺寸 -->
    <m-icon name="heart" class="m-icon--small"></m-icon>
    <m-icon name="heart" class="m-icon--large"></m-icon>
    <m-icon name="heart" class="m-icon--xlarge"></m-icon>
    
    <!-- 预设颜色 -->
    <m-icon name="star" class="m-icon--primary"></m-icon>
    <m-icon name="star" class="m-icon--success"></m-icon>
    <m-icon name="star" class="m-icon--warning"></m-icon>
    <m-icon name="star" class="m-icon--danger"></m-icon>
    <m-icon name="star" class="m-icon--info"></m-icon>
  </view>
</template>
```

## 图标库更新指南

### 如何替换阿里矢量图库图标

当您需要从阿里矢量图库（iconfont.cn）下载新的图标或更新现有图标时，可以按照以下步骤进行：

#### 1. 下载图标文件

从阿里矢量图库下载图标包，通常包含以下文件：
- `iconfont.css` - 样式文件
- `iconfont.ttf` - TrueType字体文件
- `iconfont.woff` - Web字体文件
- `iconfont.woff2` - Web字体文件（压缩版）
- `iconfont.svg` - SVG矢量图标文件
- `iconfont.js` - JavaScript文件（可选）
- `demo_index.html` - 图标预览文件

#### 2. 替换字体文件

将下载的字体文件复制到项目的 `static/fonts/` 目录，替换现有文件：

```
static/fonts/
├── iconfont.css      # 样式文件
├── iconfont.ttf      # 字体文件
├── iconfont.woff     # 字体文件
├── iconfont.woff2    # 字体文件
├── iconfont.svg      # 矢量文件
└── demo_index.html   # 预览文件
```

#### 3. 检查CSS文件路径

确保 `static/fonts/iconfont.css` 中的字体路径正确：

```css
@font-face {
  font-family: "iconfont";
  src: url('~@/static/fonts/iconfont.woff2?t=xxx') format('woff2'),
       url('~@/static/fonts/iconfont.woff?t=xxx') format('woff'),
       url('~@/static/fonts/iconfont.ttf?t=xxx') format('truetype');
}
```

> **注意**：路径必须使用 `~@/static/fonts/` 格式，这是uni-app推荐的静态资源路径。

#### 4. 更新图标列表

创建脚本文件提取新的图标名称：

```javascript
// generate_icons.js
const fs = require('fs');
const path = require('path');

// 读取CSS文件并提取图标名称
const cssContent = fs.readFileSync('./static/fonts/iconfont.css', 'utf8');
const iconMatches = cssContent.match(/\.icon-([^:]+):/g);

if (iconMatches) {
  // 生成新的图标列表
  const iconList = iconMatches.map(match => {
    const name = match.replace('.icon-', '').replace(':', '');
    return {
      name: name,
      desc: name // 可以根据需要添加中文描述
    };
  });
  
  console.log('找到图标数量:', iconList.length);
  console.log('\n// 复制以下代码到 pages/icon/index.vue 中的 iconList 数组');
  console.log('const iconList =', JSON.stringify(iconList, null, 2));
} else {
  console.log('未找到图标定义');
}
```

运行脚本：

```bash
node generate_icons.js > icons_output.txt
```

#### 5. 更新页面代码

将生成的新图标列表替换到 `pages/icon/index.vue` 中的 `iconList` 数组：

```javascript
// pages/icon/index.vue
export default {
  data() {
    return {
      iconList: [
        // 将生成的图标列表粘贴到这里
        { name: 'sousuo', desc: '搜索' },
        { name: 'tianxie', desc: '填写' },
        // ... 更多图标
      ]
    }
  }
}
```

#### 6. 验证效果

1. 重新运行项目
2. 访问图标页面检查新图标是否正常显示
3. 检查浏览器控制台是否有字体加载错误
4. 测试不同尺寸和颜色是否正常

#### 注意事项

- ⚠️ **备份原文件**：替换前建议备份原有图标文件
- ✅ **类名格式**：确保新图标CSS类名格式为 `.icon-xxx`
- 🔍 **路径检查**：确保字体文件路径使用正确的uni-app格式
- 🎯 **兼容性**：新图标应与现有图标命名规范保持一致
- 📱 **测试**：在不同设备和平台上测试图标显示效果

#### 常见问题

**Q: 图标不显示怎么办？**
A: 检查以下几点：
1. 字体文件路径是否正确
2. CSS文件是否正确引入到 `App.vue`
3. 图标名称是否与CSS类名匹配
4. 浏览器控制台是否有错误信息

**Q: 如何添加图标描述？**
A: 在生成图标列表时，可以手动为每个图标添加中文描述，或者创建映射表进行批量处理。

**Q: 支持哪些图标格式？**
A: 组件支持阿里矢量图库的所有图标格式，推荐使用woff2格式以获得最佳性能。