---
name: html-to-drawio
description: "将HTML可视化页面转换为draw.io(.drawio)可编辑格式。适用于将AI生成的HTML图表/流程图/PPT页面转化为用户可手动编辑的矢量图，最终导入PPT或其他文档。"
description_zh: "HTML转draw.io格式转换技能。把网页可视化内容变成可拖拽编辑的.drawio文件，支持导入PPT。"
---

# HTML → draw.io 格式转换技能

## 概述

本技能解决一个核心痛点：AI生成的HTML可视化（流程图、架构图、PPT页面）虽然美观，但用户无法手动编辑、无法直接导入PPT。通过将HTML视觉设计翻译为draw.io（diagrams.net）的原生XML格式，用户可以在draw.io中自由调整布局、修改文字、改配色，再导出为PNG/SVG/PPTX。

## 触发场景

当以下情况出现时触发本技能：

- 用户要求"给我draw.io版本"、"用drawio可以打开的版本"
- 已有HTML可视化成果，需要可编辑版本
- 需要将图表导入PowerPoint进行二次编辑
- 用户提到"转成矢量图"、"可以拖拽修改的版本"
- 任何HTML/SVG图表需要转为可交互编辑格式

关键词：drawio、draw.io、.drawio、可编辑版本、矢量图、diagrams.net

## 核心工作流

### 第一步：分析源HTML结构

读取已生成的HTML文件，提取以下信息：

| 提取项 | 说明 | 示例 |
|--------|------|------|
| 画布尺寸 | width × height | 1280×720 (标准PPT 16:9) |
| 布局结构 | 分栏/分区方式 | 三栏/两栏/居中 |
| 元素清单 | 所有可见组件 | 标题、卡片、箭头、文字块、表格 |
| 层级关系 | 谁在谁上面 | 背景→栏背景→卡片→文字→标注 |
| 配色方案 | 主要颜色值 | #1565c0(主色)、#f5f7fa(背景)等 |

### 第二步：映射为draw.io XML元素

将每个HTML元素对应到draw.io的mxCell：

#### 基础映射表

| HTML元素 | draw.io mxCell style | 备注 |
|----------|---------------------|------|
| `<div>` 容器/卡片 | `rounded=1;whiteSpace=wrap;html=1;fillColor=...;strokeColor=...` | 圆角矩形 |
| 文字/标题 | `text;html=1;align=left/right/center;` | 纯文本节点 |
| 箭头/连线 | `edgeStyle=orthogonalEdgeStyle;` 或文本 `→` | 边或文本箭头 |
| 图标(emoji) | 直接嵌入value的HTML中 | emoji作为文本一部分 |
| 表格 | 多个矩形+文本组合 | draw.io无原生表格cell |
| 分组/区域 | 大矩形+浅色背景 | 用作分栏容器 |

### 第三步：生成draw.io XML文件

严格遵循以下XML结构模板（**这是唯一正确的格式**）：

```xml
<mxfile host="app.diagrams.net" modified="[时间戳]" agent="[Agent名]" version="21.0.0" type="device">
  <diagram name="[图表名称]" id="[唯一ID]">
    <mxGraphModel dx="[宽度]" dy="[高度]" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="[画布宽]" pageHeight="[画布高]" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        
        <!-- 所有图形元素放在这里 -->
        
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

**铁律（踩坑记录）**：
1. ✅ **只用扁平化mxCell** — 所有元素都是 `<mxCell>` 的直接子节点
2. ❌ **禁止使用mxCard/mxGeometry嵌套** — draw.io打开会报错 "Could not add object mxPoint"
3. ❌ **禁止使用非标准属性** — 只用draw.io原生支持的style属性
4. ✅ **每个mxCell必须有id** — 全局唯一
5. ✅ **vertex="1"表示形状节点，edge="1"表示连线**

### 第四步：常用组件代码片段

详见 `templates/components.xml`，包含可直接复用的组件代码。

### 第五步：验证与输出

1. 将生成的.drawio文件保存到与HTML同目录
2. 确认XML格式正确（标签闭合、无非法字符）
3. 提示用户用draw.io桌面版或 app.diagrams.net 打开

## 输出规范

### 文件命名
- 与源HTML同名，后缀改为 `.drawio`
- 例：`业务迁移方案_PPT.html` → `业务迁移方案_PPT.drawio`

### 画布尺寸推荐
| 用途 | 尺寸 | 比例 |
|------|------|------|
| PPT单页（16:9） | 1260×700 | 标准 |
| PPT单页（4:3） | 960×720 | 传统 |
| 架构图（宽幅） | 1600×900 | 信息密度高 |
| 流程图（长图） | 1200×1600 | 纵向流程 |

### 推荐配色方案
| 风格 | 主色 | 辅助色 | 背景 | 文字 |
|------|------|--------|------|------|
| 浅色系（默认） | #1565c0蓝 | #e3f2fd浅蓝 | #ffffff白 | #37474f深灰 |
| 深色系 | #64b5f6蓝 | #1e294b深蓝 | #0d1421黑底 | #e0e0e0浅灰 |
| 商务灰 | #455a64灰蓝 | #eceff1浅灰 | #fafafa近白 | #263238深灰 |
| 强调红 | #c62828红 | #ffebee浅红 | #ffffff白 | #37474f深灰 |

## 注意事项

1. **HTML富文本在draw.io中的限制**
   - draw.io的value支持有限HTML子集：`<b>` `<i>` `<font>` `<br>` `<span>` `<div>`
   - 不支持：CSS flexbox/grid、绝对定位复杂布局、CSS动画
   - 解决方案：用多个独立mxCell模拟复杂布局

2. **精度问题**
   - draw.io坐标是整数像素（gridSize=10对齐）
   - 微调位置时以10为单位递增最整齐

3. **字体兼容**
   - 中文字体推荐不指定具体字体，让系统默认渲染
   - 如需指定：`fontSize=12; fontFamily=Microsoft YaHei;`

4. **导出PPT的技巧**
   - draw.io中：File → Export as → PowerPoint (.pptx)
   - 导出后每个元素都是可编辑的形状
   - 建议导出前在draw.io中先确认排版无误

## 相关资源

| 资源 | 路径 | 内容 |
|------|------|------|
| XML完整模板 | `templates/canvas_template.xml` | 最小可用画布模板 |
| 组件代码库 | `components.xml` | 卡片/箭头/标题/表格等复用片段 |
| 语法速查表 | `references/syntax-cheatsheet.md` | style属性完整参考 |
| 踩坑指南 | `references/pitfalls.md` | 已知问题+解决方案 |

---

*Version: 1.0.0 | Created: 2026-04-10 | Author: Pythagoras*
