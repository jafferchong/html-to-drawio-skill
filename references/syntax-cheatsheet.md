# draw.io XML 语法速查表

## 基础结构

```
mxfile (根)
└── diagram
    └── mxGraphModel
        └── root
            ├── mxCell id="0"     (默认层)
            └── mxCell id="1" parent="0"   (所有元素的父容器)
                ├── mxCell ...    (形状节点 vertex="1")
                ├── mxCell ...    (连线 edge="1")
                └── mxCell ...    (纯文本 text style)
```

## mxCell 核心属性

| 属性 | 必填 | 说明 |
|------|------|------|
| `id` | ✅ | 全局唯一标识符 |
| `value` | ❌ | 显示内容（支持HTML子集） |
| `style` | ✅ | 视觉样式（见下方样式属性） |
| `vertex` | 形状节点时必填 | `"1"` 表示这是一个形状 |
| `edge` | 连线时必填 | `"1"` 表示这是一条连线 |
| `parent` | 通常="1" | 父元素id，默认挂到根容器 |
| `source` | 连线用 | 起点节点id |
| `target` | 连线用 | 终点节点id |

## mxGeometry 定位属性（嵌套在mxCell内）

```xml
<mxGeometry x="[左上角X]" y="[左上角Y]" width="[宽]" height="[高]" as="geometry" />
```

- **x, y**: 左上角坐标（像素）
- **width, height**: 尺寸（像素）
- **原点**: 画布左上角为(0,0)

## Style 属性参考

### 形状基础样式

| 属性 | 值 | 说明 |
|------|-----|------|
| `rounded` | 0/1 | 圆角矩形 |
| `arcSize` | 数值 | 圆角弧度比例（3=小圆角，50=完全圆形=椭圆） |
| `whiteSpace` | wrap | 文字自动换行 |
| `html` | 1 | 允许value中使用HTML标签 |
| `fillColor` | #hex | 填充颜色 |
| `strokeColor` | #hex | 边框颜色 |
| `strokeWidth` | 数字 | 边框粗细（1=细，2=标准，3=粗） |
| `fontColor` | #hex | 文字颜色 |
| `fontSize` | 数字 | 字号（8~24常用） |
| `fontStyle` | 0/1 | 1=粗体 |
| `align` | left/center/right | 水平对齐 |
| `verticalAlign` | top/middle/bottom | 垂直对齐 |
| `spacingLeft` | 数字 | 左内边距 |
| `spacingRight` | 数字 | 右内边距 |
| `spacingTop` | 数字 | 上内边距 |
| `shadow` | 0/1 | 阴影效果 |
| `dashed` | 0/1 | 虚线边框 |
| `opacity` | 0-100 | 不透明度 |

### 常用预定义形状

| shape值 | 效果 |
|---------|------|
| （不指定） | 默认圆角矩形 |
| `ellipse` | 椭圆/圆形 |
| `rhombus` | 菱形（判断框） |
| `triangle` | 三角形 |
| `cylinder` | 圆柱体（数据库） |
| `shape=actor` | 人物图标 |
| `shape=callout` | 对话气泡 |

### 连线样式

| 属性 | 值 | 说明 |
|------|-----|------|
| `edgeStyle` | orthogonalEdgeStyle | 直角折线 |
| `edgeStyle` | entityRelationEdgeStyle | 实体关系线 |
| `edgeStyle` | elbowEdgeStyle | 弧线连接 |
| `endArrow` | block/classic/open/diamond | 箭头样式 |
| `endFill` | 0/1 | 箭头是否填充 |
| `strokeWidth` | 数字 | 线条粗细 |
| `dashed` | 1 | 虚线 |

### 文本节点专用

当只需要显示文字不需要背景框时：

```
style="text;html=1;align=left;verticalAlign=top;"
```

**注意**: 文本节点仍需指定 width 和 height 的 geometry。

## value 中支持的HTML标签

| 标签 | 用途 | 示例 |
|------|------|------|
| `<b>` | 粗体 | `<b>标题</b>` |
| `<i>` | 斜体 | `<i>注释</i>` |
| `<font color/size>` | 颜色/大小 | `<font color='red'>红字</font>` |
| `<br>` | 换行 | 第一行<br>第二行 |
| `<div>` | 分块（有限支持） | `<div align='center'>居中</div>` |
| `<span>` | 行内样式 | `<span style='color:blue'>蓝</span>` |
| `&nbsp;` | 空格 | 文字&nbsp;间隔 |
| `&lt;/&gt;` | HTML转义 | 在value中显示<或> |

## 完整示例：带文字的圆角卡片

```xml
<mxCard id="card_1" value="&lt;b&gt;卡片标题&lt;/b&gt;&lt;br&gt;&lt;font color='#666' size='1'&gt;这是副标题&lt;/font&gt;" 
  style="rounded=1;whiteSpace=wrap;html=1;fillColor=#fafafa;strokeColor=#ddd;shadow=1;" 
  vertex="1" parent="1">
  <mxGeometry x="20" y="20" width="300" height="100" as="geometry" />
</mxCard>
```

## 完整示例：箭头连线

```xml
<mxCell id="arrow_1" style="edgeStyle=orthogonalEdgeStyle;strokeColor=#999;endArrow=classic;endFill=1;strokeWidth=2;" 
  edge="1" source="node_a" target="node_b" parent="1">
  <mxGeometry relative="1" as="geometry" />
</mxCell>
```
