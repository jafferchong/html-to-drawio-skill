# draw.io 踩坑指南

基于2026-04-09实际踩坑经验整理。**每条都是真金白银换来的教训。**

---

## 致命错误（会导致draw.io无法打开）

### ❌ 错误1：使用非扁平化结构

**错误做法**：在mxCell内部嵌套其他元素作为子节点
```xml
<!-- 错误！draw.io会报 "Could not add object mxPoint" -->
<mxCard>
  <mxCell ...>
    <mxPoint .../>
  </mxCell>
</mxCard>
```

**正确做法**：所有元素都是root下mxCell的平级兄弟节点
```xml
<!-- 正确 -->
<root>
  <mxCell id="0" />
  <mxCell id="1" parent="0" />
  <mxCell id="bg" value="" style="..." vertex="1" parent="1">
    <mxGeometry ... as="geometry" />
  </mxCell>
  <mxCell id="title" value="..." style="..." vertex="1" parent="1">
    <mxGeometry ... as="geometry" />
  </mxCell>
</root>
```

**规则**：只有两种合法的子元素嵌套：
1. `mxCell` → `mxGeometry` （定位信息）
2. `mxGraphModel` → `root` （根容器）

其他任何嵌套都会导致解析失败。

### ❌ 错误2：使用mxCard标签

**错误做法**：
```xml
<mxCard id="xxx" value="..." style="...">
```

**正确做法**：
```xml
<mxCell id="xxx" value="..." style="..." vertex="1" parent="1">
```

`mxCard` 不是draw.io标准XML的合法标签名。**永远只用mxCell。**

### ❌ 错误3：缺少根节点

必须始终包含这两个隐藏节点：
```xml
<mxCell id="0" />
<mxCell id="1" parent="0" />
```
缺一不可，否则整个图表无法渲染。

---

## 功能性错误（能打开但效果不对）

### ⚠️ 问题4：文字不显示

**原因**：文本节点的geometry尺寸太小，文字被裁剪了。
**解决**：给文字节点足够大的height，通常一行文字需要height≥20。

### ⚠️ 问题5：中文乱码

**原因**：文件保存编码不是UTF-8。
**解决**：写入文件时明确使用UTF-8编码。

### ⚠️ 问题6：元素重叠错乱

**原因**：坐标计算错误，多个元素用了相同的(x,y)位置。
**解决**：
- 先画草图规划好网格布局
- 用表格记录每个元素的坐标范围
- 相邻元素y坐标差至少 = 上一个元素的高度 + 间距(通常10px)

### ⚠️ 问题7：颜色显示异常

**原因**：使用了CSS变量或不标准的颜色格式。
**解决**：只使用 `#RRGGBB` 十六进制格式，不要用 `rgb()`、`rgba()`、`hsl()` 或CSS变量名。

### ⚠️ 问题8：连线不出现

**原因**：
1. source/target指向的id不存在
2. source/target节点没有正确的vertex="1"
3. 连线的mxGeometry缺少 `relative="1"`

**正确写法**：
```xml
<mxCell id="line1" style="...endArrow=classic;..." edge="1" 
        source="node_a" target="node_b" parent="1">
  <mxGeometry relative="1" as="geometry" />
</mxCell>
```

---

## 最佳实践建议

### 坐标规划技巧

对于PPT尺寸（1260×700）的三栏布局：

```
|---左栏(380)---|----中栏(480)-----|--右栏(360)--|
| x=20 w=380    | x=420 w=480      | x=920 w=360 |
```

建议先建个坐标分配表再动手写代码。

### 元素命名规范

用有意义的id前缀：
- `bg_*` — 背景层
- `title_*` — 标题区
- `left_* / center_* / right_*` — 分栏内容
- `card_*` — 卡片容器
- `*_label` — 文字标签
- `*_arrow` — 箭头/指示器

### 从简单到复杂的构建顺序

1. 先画背景大矩形
2. 再画分栏区域
3. 然后放卡片/容器
4. 接着放标题文字
5. 最后放细节标注和小元素

这样后面的元素自然叠在上面（z-order = XML中的出现顺序）。

### 调试技巧

如果打开后效果不对：
1. 先检查XML是否能正常打开（最关键）
2. 如果能打开但元素位置不对，逐个调整mxGeometry的x/y值
3. 如果元素消失，检查是否被其他大元素遮挡（调整XML顺序即可）
4. 用draw.io的 "Format Panel" 右侧面板可以实时查看和修改选中元素的属性

---

*最后更新: 2026-04-10*
