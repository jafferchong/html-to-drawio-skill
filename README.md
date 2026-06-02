# html-to-drawio

将 AI 生成的 HTML 可视化页面转换为 draw.io (.drawio) 可编辑格式的技能。

## 🎯 核心价值

**解决痛点**：AI 生成的架构图通常是图片或 HTML 格式，不可编辑。本技能生成的是 **draw.io 原生 XML 格式**，可以在 draw.io 中完全编辑，然后导出为可编辑的 PowerPoint (.pptx)、SVG、PDF 等格式。

**工作流**：
```
AI 生成 HTML 可视化 → html-to-drawio 转换 → .drawio 文件 → draw.io 微调 → 导出到文档/PPT
```

## ✨ 功能特性

- ✅ **纯文本处理**：不需要图片理解和生成，极低费用
- ✅ **极高可用性**：生成标准 XML，draw.io 100% 可打开
- ✅ **可编程生成**：AI 可以直接输出 XML，不需要可视化渲染
- ✅ **打通 PPT**：在 draw.io 中打开后，一键导出为可编辑的 .pptx
- ✅ **完全可编辑**：生成的图表每个元素都可以手动调整

## 🚀 使用场景

### 场景一：快速生成可编辑的架构图

**传统方式**：
1. 让 AI 生成一张架构图（图片格式）
2. 发现有个框位置不对
3. 重新生成 → 又不对 → 反复调试
4. 最终还是得用画图工具手动调整

**使用 html-to-drawio 技能**：
1. 让 AI 生成 HTML 版本的架构图（可视化预览）
2. 调用技能转换为 .drawio 格式
3. 在 draw.io 中打开，直接拖拽调整
4. 导出为 SVG 或 PPTX，完成！

### 场景二：作为 PPT 生成的引用工具

如果你正在做一个 PPT 生成系统（比如 pyPPT-Engine 项目），那么：

1. **传统 PPT 生成**：直接生成图片插入 PPT → 用户无法编辑
2. **使用 draw.io 中间格式**：
   - 先生成 .drawio 文件（可编辑）
   - 用户在 draw.io 中调整满意后
   - 用 draw.io 的导出功能生成 .pptx（每个元素都是可编辑的形状！）

### 场景三：富文本内容生成的引用

在生成技术文档、报告、文章时，经常需要插入流程图、架构图等。使用这个技能：

1. AI 生成图表内容（纯文本描述）
2. 转换为 .drawio 格式
3. 可以嵌入到文档中作为可编辑的附件
4. 读者可以根据自己的需求调整图表

## 📦 安装方法

### 方法一：通过 WorkBuddy 安装（推荐）

1. 打开 WorkBuddy
2. 进入技能管理页面
3. 搜索 `html-to-drawio`
4. 点击安装

### 方法二：手动安装

1. 下载本技能文件夹
2. 复制到 WorkBuddy 的技能目录：
   - 用户级：`~/.workbuddy/skills/`
   - 项目级：`{workspace}/.workbuddy/skills/`
3. 重启 WorkBuddy

## 🛠️ 使用方法

### 基本使用流程

1. **生成 HTML 可视化**：让 AI 生成你需要的图表（HTML 格式）
2. **转换为 .drawio**：调用技能，传入 HTML 文件路径
3. **在 draw.io 中打开**：用桌面版或 app.diagrams.net 打开生成的 .drawio 文件
4. **编辑并导出**：调整满意后，导出为 PPT/SVG/PDF

### 示例命令

```bash
# 假设你已经生成了 HTML 文件
# 调用技能转换为 .drawio 格式
html-to-drawio --input business_migration_plan.html --output business_migration_plan.drawio
```

## 🔧 技术原理

### HTML 到 draw.io 的映射

| HTML 元素 | draw.io mxCell style | 备注 |
|----------|---------------------|------|
| `<div>` 容器/卡片 | `rounded=1;whiteSpace=wrap;html=1;fillColor=...;strokeColor=...` | 圆角矩形 |
| 文字/标题 | `text;html=1;align=left/right/center;` | 纯文本节点 |
| 箭头/连线 | `edgeStyle=orthogonalEdgeStyle;` 或文本 `→` | 边或文本箭头 |
| 图标(emoji) | 直接嵌入 value 的 HTML 中 | emoji 作为文本一部分 |
| 表格 | 多个矩形+文本组合 | draw.io 无原生表格 cell |
| 分组/区域 | 大矩形+浅色背景 | 用作分栏容器 |

### draw.io XML 结构模板

生成 .drawio 文件的**唯一正确格式**：

```xml
<mxfile host="app.diagrams.net" modified="[时间戳]" agent="[Agent名]" version="21.0.0" type="device">
  <diagram name="[图表名称]" id="[唯一ID]">
    <mxGraphModel dx="[宽度]" dy="[高度]" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="[画布宽]" pageHeight="[画布高]" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        
        <!-- 所有图形元素放在这里 -->
        <mxCell id="element1" value="Hello World" 
          style="rounded=1;whiteSpace=wrap;html=1;fillColor=#e3f2fd;strokeColor=#1565c0;" 
          vertex="1" parent="1">
          <mxGeometry x="100" y="100" width="200" height="100" as="geometry" />
        </mxCell>
        
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

### 铁律（踩坑记录）

在开发这个技能时，我踩过很多坑，总结出来的**铁律**：

1. ✅ **只用扁平化 mxCell** — 所有元素都是 `<mxCell>` 的直接子节点
2. ❌ **禁止使用 mxCard/mxGeometry 嵌套** — draw.io 打开会报错 "Could not add object mxPoint"
3. ❌ **禁止使用非标准属性** — 只用 draw.io 原生支持的 style 属性
4. ✅ **每个 mxCell 必须有 id** — 全局唯一
5. ✅ **vertex="1" 表示形状节点，edge="1" 表示连线**

## 📂 文件结构

```
html-to-drawio/
├── SKILL.md                          # 技能主文件
├── _meta.json                        # 技能元数据
├── _skillhub_meta.json              # SkillHub 元数据
├── references/                      # 参考文档
│   ├── pitfalls.md                  # 踩坑指南
│   └── syntax-cheatsheet.md        # 语法速查表
└── templates/                       # 模板文件
    ├── canvas_template.xml          # 画布模板
    └── components.xml              # 常用组件库
```

## 🎨 推荐配色方案

| 风格 | 主色 | 辅助色 | 背景 | 文字 |
|------|------|--------|------|------|
| 浅色系（默认） | #1565c0 蓝 | #e3f2fd 浅蓝 | #ffffff 白 | #37474f 深灰 |
| 深色系 | #64b5f6 蓝 | #1e294b 深蓝 | #0d1421 黑底 | #e0e0e0 浅灰 |
| 商务灰 | #455a64 灰蓝 | #eceff1 浅灰 | #fafafa 近白 | #263238 深灰 |
| 强调红 | #c62828 红 | #ffebee 浅红 | #ffffff 白 | #37474f 深灰 |

## 📚 参考资料

- [draw.io 官方文档](https://www.diagrams.net/doc/)
- [draw.io XML 格式说明](https://www.diagrams.net/doc/faq/xml-format)
- [mxGraph 官方文档](https://jgraph.github.io/mxgraph/)

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

MIT License

## 👤 作者

**庄泽帆 (Pythagoras)**

- 华南理工大学
- WorkBuddy AI 协作系统开发者

## 🔗 相关项目

- [pyPPT-Engine](https://github.com/yourusername/pyPPT-Engine) - Python PPT 生成引擎
- [WorkBuddy](https://github.com/yourusername/WorkBuddy) - AI 协作工作流系统

---

**如果觉得这个技能有用，请给个 ⭐️ Star！**