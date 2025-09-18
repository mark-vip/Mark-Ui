# m-icon 组件 - 阿里矢量图标库集成指南

## 概述

m-icon 组件已完全集成阿里矢量图标库（iconfont），支持使用阿里巴巴矢量图标库中的所有图标。

## 阿里矢量图标库简介

阿里矢量图标库（iconfont.cn）是阿里巴巴体验团队倾力打造的矢量图标管理、交流平台。具有以下特点：

- **海量图标**：提供数百万个矢量图标
- **多种格式**：支持 SVG、字体、PNG 等多种格式
- **自定义项目**：可创建项目管理自己的图标集合
- **免费使用**：大部分图标免费使用

## 当前集成的图标

项目中已集成的图标包括：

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

## 使用方法

### 基本用法

```vue
<!-- 使用完整类名 -->
<m-icon name="icon-sousuo" />

<!-- 使用简写名称（推荐） -->
<m-icon name="sousuo" />
```

### 设置尺寸和颜色

```vue
<!-- 设置尺寸 -->
<m-icon name="sousuo" size="24" />
<m-icon name="sousuo" size="32" />

<!-- 设置颜色 -->
<m-icon name="sousuo" color="#007AFF" />
<m-icon name="sousuo" color="red" />

<!-- 组合使用 -->
<m-icon name="sousuo" size="28" color="#007AFF" />
```

### 在按钮中使用

```vue
<m-button icon="sousuo">搜索</m-button>
<m-button icon="tianjia" type="primary">添加</m-button>
```

## 如何添加新图标

### 1. 访问阿里矢量图标库

访问 [iconfont.cn](https://www.iconfont.cn/)，注册并登录账号。

### 2. 创建项目或使用现有项目

- 进入「我的项目」
- 找到项目 ID: 4952030（当前项目）
- 或创建新项目

### 3. 添加图标到项目

1. 在图标库中搜索需要的图标
2. 点击图标，选择「添加入库」
3. 选择对应的项目
4. 为图标设置合适的名称（建议使用中文拼音）

### 4. 下载字体文件

1. 进入项目页面
2. 点击「下载至本地」
3. 解压下载的文件

### 5. 更新项目文件

将下载文件中的以下文件复制到项目对应位置：

```
# 复制字体文件到组件目录
components/m-icon/font/
├── iconfont.css
├── iconfont.js
├── iconfont.json
├── iconfont.svg
├── iconfont.ttf
├── iconfont.woff
└── iconfont.woff2

# 复制字体文件到静态资源目录
static/fonts/
├── iconfont.css
├── iconfont.js
├── iconfont.json
├── iconfont.svg
├── iconfont.ttf
├── iconfont.woff
└── iconfont.woff2
```

### 6. 更新 CSS 文件路径

确保 `components/m-icon/font/iconfont.css` 中的字体路径指向正确位置：

```css
@font-face {
  font-family: "iconfont";
  src: url('/static/fonts/iconfont.woff2') format('woff2'),
       url('/static/fonts/iconfont.woff') format('woff'),
       url('/static/fonts/iconfont.ttf') format('truetype'),
       url('/static/fonts/iconfont.svg#iconfont') format('svg');
}
```

## 图标命名规范

### 推荐命名方式

- 使用中文拼音：`sousuo`（搜索）、`tianxie`（填写）
- 使用英文单词：`search`、`edit`、`add`、`delete`
- 避免使用特殊字符和空格
- 保持命名简洁明了

### 类名格式

组件支持两种图标名称格式：

1. **完整类名**：`icon-sousuo`
2. **简写名称**：`sousuo`（推荐）

## 属性说明

| 属性名 | 类型 | 默认值 | 说明 |
|--------|------|--------|------|
| name | String | - | 图标名称，支持完整类名或简写 |
| size | String/Number | 16 | 图标尺寸，单位 px |
| color | String | inherit | 图标颜色，支持任何有效的 CSS 颜色值 |

## 注意事项

1. **字体文件路径**：确保字体文件正确部署到 `static/fonts/` 目录
2. **缓存问题**：更新图标后可能需要清除浏览器缓存
3. **版权问题**：使用图标前请确认版权，商业使用需注意授权
4. **文件大小**：图标过多会增加字体文件大小，建议只添加必要的图标

## 常见问题

### Q: 图标不显示怎么办？

A: 检查以下几点：
1. 字体文件是否正确部署到 `static/fonts/` 目录
2. CSS 文件中的字体路径是否正确
3. 图标名称是否正确
4. 浏览器是否支持字体格式

### Q: 如何查看所有可用图标？

A: 可以查看 `components/m-icon/font/iconfont.json` 文件，其中包含所有图标的信息。

### Q: 可以使用 SVG 格式吗？

A: 当前组件使用字体格式，如需 SVG 格式，需要修改组件实现。

### Q: 如何自定义图标样式？

A: 可以通过 CSS 覆盖 `.iconfont` 类的样式，或使用组件的 `size` 和 `color` 属性。

## 更多资源

- [阿里矢量图标库官网](https://www.iconfont.cn/)
- [图标使用帮助](https://www.iconfont.cn/help/detail?helptype=code)
- [字体图标使用指南](https://www.iconfont.cn/help/detail?helptype=font)