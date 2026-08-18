# CATIA V5 工程图与草图器 API 参考

> 来源: DraftingInterfaces, Drafting2DLInterfaces, SketcherInterfaces

---

## 一、Drafting API

对象层次: `DrawingDocument` → `DrawingSheets` → `DrawingSheet` → `DrawingViews` → `DrawingView` → Texts/Dimensions/Tables/Arrows/Leaders/GDTs/Factory2D

### DrawingDocument
- 属性: `Sheets`(DrawingSheets), `Standard`(CatDrawingStandard: `catANSI`/`catISO`/`catJIS`), `Parameters`, `Relations`
- 方法: `Isolate()`, `Update()`
```vba
Set DrwDoc = CATIA.Documents.Add("Drawing")
DrwDoc.Standard = catISO
```

### DrawingSheets
- 属性: `ActiveSheet`(DrawingSheet)
- 方法: `Add(iName) As DrawingSheet`, `AddDetail(iName) As DrawingSheet`, `Item(iIndex)`, `Remove(iIndex)`

### DrawingSheet
- 属性: `Views`(DrawingViews), `PaperSize`(CatPaperSize), `Orientation`(CatPaperOrientation), `Scale`/`Scale2`(Double), `ProjectionMethod`, `GenViewsPosMode`
- 方法: `Activate()`, `ForceUpdate()`, `GenerateDimensions()`, `PrintOut()`, `PrintToFile(iFileName)`, `GetPaperHeight/Width()`, `SetPaperHeight/Width()`
- 注意: VBA中 `Scale` 是关键字，用 `Scale2` 替代

### DrawingViews / DrawingView
- `DrawingViews.Add(iName) As DrawingView`, `ActiveView`(DrawingView)
- View属性: `x`/`y`(位置), `Scale`/`Scale2`, `Angle`, `Texts`, `Dimensions`, `Tables`, `Arrows`, `GDTs`, `Factory2D`, `GeometricElements`, `LockStatus`, `ViewType`(CatDrawingViewType), `GenerativeBehavior`
- View方法: `Activate()`, `Isolate()`, `IsGenerative()`
- CatDrawingViewType: `catViewFront`/`catViewLeft`/`catViewRight`/`catViewTop`/`catViewBottom`/`catViewSection`/`catViewDetail`/`catViewIsom`/`catViewUnfolded`

### DrawingTexts / DrawingText
- `DrawingTexts.Add(iText, iX, iY) As DrawingText` — 坐标单位mm
- `DrawingTexts.Item(iIndex)`, `Remove(iIndex)`

### DrawingDimensions / DrawingDimension
- `DrawingDimensions.Add(iType As CatDimType, iGeomElem, iPtCoord, iLineRep As CatDimLineRep) As DrawingDimension`
- `DrawingDimensions.Add2(...)` — 沿指定方向创建
- CatDimType: `catDimDistance`/`catDimLength`/`catDimAngle`/`catDimRadius`/`catDimDiameter`/`catDimChamfer`/`catDimSlope`
- CatDimLineRep: `catDimHoriz`/`catDimVert`/`catDimAuto`/`catDimParallel`/`catDimOffset`/`catDimTrueDim`

### DrawingTable
- `DrawingTables.Add(iNbRows, iNbCols, iRowHeight, iColWidth) As DrawingTable`
- 属性: `NumberOfColumns`/`NumberOfRows`, `x`/`y`, `Angle`, `ComputeMode`(CatTableComputeMode)
- 方法: `SetCellString(iRow, iCol, iText)`, `GetCellString(iRow, iCol)`, `SetRowSize(iRow, iHeight)`, `SetColumnSize(iCol, iWidth)`, `MergeCells(iRow, iCol, iRowSpan, iColSpan)`, `AddColumn(iCol)`, `AddRow(iRow)`, `RemoveColumn(iCol)`, `RemoveRow(iRow)`

### DrawingLeader / DrawingArrow
- Leader属性: `AllAround`(Boolean), `HeadSymbol`(CatSymbolType), `HeadTarget`
- Leader方法: `AddPoint()`, `GetPoint()`, `ModifyPoint()`, `RemovePoint()`
- Arrow属性: `HeadSymbol`/`TailSymbol`(CatSymbolType), `HeadTarget`/`TailTarget`

### 其他Drafting接口
- DrawingGDT/DrawingGDTs — 形位公差
- DrawingThread/DrawingThreads — 螺纹
- DrawingWelding/DrawingWeldings — 焊接符号
- DrawingComponent/DrawingComponents — 2D组件
- DrawingViewGenerativeBehavior — 生成视图行为
- DrawingPageSetup/PrintArea — 页面设置/打印区域
- DraftingSettingAtt — 制图设置

---

## 二、Drafting2DL API (2D Layout for 3D Design)

用于Part文档中嵌入2D布局，与DraftingInterfaces平行

### Layout2DRoot
- 通过 `Part.GetItem("CATLayout2DRoot")` 获取
- 属性: `ActiveSheet`(Layout2DSheet), `Sheets`(Layout2DSheets), `Standard`(CatDrawingStandard)
- 其他: Layout2DFactory, Layout2DSheets/Sheet/Views/View (与Drafting对应)

---

## 三、Sketcher API

对象层次: `Sketch` → (`Factory2D`, `GeometricElements`, `Constraints`, `AbsoluteAxis`)

### Sketch
- `Sketches.Add(Reference iPlane) As Sketch` — 在参考平面上创建草图
- 属性: `AbsoluteAxis`(Axis2D), `CenterLine`(Line2D), `Constraints`(Constraints), `Factory2D`(Factory2D), `GeometricElements`(GeometricElements)
- 方法: `OpenEdition() As Factory2D`, `CloseEdition()`, `Evaluate()` — 求解约束, `GetAbsoluteAxisData(oAxisData)`, `SetAbsoluteAxisData(iAxisData)`, `InverseOrientation()`

### Factory2D
- `CreatePoint(iX, iY) As Point2D`
- `CreateLine(iX1, iY1, iX2, iY2) As Line2D`
- `CreateClosedCircle(iCenterX, iCenterY, iRadius) As Circle2D`
- `CreateCircle(iCenterX, iCenterY, iRadius, iStartParam, iEndParam) As Circle2D` — 起止参数为弧度0~2π
- `CreateClosedEllipse(iCenterX, iCenterY, iMajorX, iMajorY, iMajorRadius, iMinorRadius) As Ellipse2D`
- `CreateEllipse(...)` — 椭圆弧
- `CreateSpline(...)`, `CreateControlPoint(...)`, `CreateHyperbola(...)`, `CreateParabola(...)`
- `CreateIntersection(iObject)`, `CreateProjection(iObject)` — 求交/投影

### Line2D / Point2D / Circle2D
- Line2D: `GetDirection(oDir)`, `GetOrigin(oOrigin)`, `SetData(iX1, iY1, iX2, iY2)`
- Point2D: `GetCoordinates(oPt)`, `SetData(iX, iY)`
- Circle2D: `CenterPoint`(Point2D), `Radius`(Double), `GetCenter(oCenter)`, `SetData(iCX, iCY, iR, iStart, iEnd)`

### CatGeometricType
`catGeoTypePoint2D`, `catGeoTypeLine2D`, `catGeoTypeCircle2D`, `catGeoTypeEllipse2D`, `catGeoTypeSpline2D`, `catGeoTypeAxis2D`, `catGeoTypeHyperbola2D`, `catGeoTypeParabola2D`

---

## 四、常用操作步骤

### Drafting
1. **创建工程图**: `Set drwDoc = CATIA.Documents.Add("Drawing")` → `drwDoc.Standard = catISO`
2. **管理图纸**: `Set sheet = drwDoc.Sheets.Add("Sheet1")` → `sheet.PaperSize = catPaperA4` → `sheet.Scale2 = 1.0`
3. **创建交互视图**: `Set view = sheet.Views.Add("FrontView")` → `view.x = 100` → `view.y = 100` → `view.Activate()`
4. **创建生成视图**: `Set view = sheet.Views.Add("Front View")` → `Set gb = view.GenerativeBehavior` → `gb.Document = partDoc` → `gb.DefineFrontView 1,0,0, 0,1,0` → `gb.Update()`
5. **添加文本**: `Set text = view.Texts.Add("Title", 50.0, 30.0)` → `text.SetFontSize 0, 0, 3.5`
6. **标注尺寸**: `Set dim = view.Dimensions.Add(catDimAngle, elements, selpoints, catDimAuto)`
7. **创建表格**: `Set table = view.Tables.Add(5, 3, 20.0, 50.0)` → `table.SetCellString 1, 1, "Item"`
8. **生成尺寸/更新**: `sheet.GenerateDimensions` → `sheet.Update()`
9. **打印**: `sheet.PrintOut()` 或 `sheet.PrintToFile("C:\out.ps")`

### Sketcher
1. **进入草图器**: `Set sketch = body.Sketches.Add(refPlane)` → `Set factory = sketch.OpenEdition()`
2. **创建几何**: `Set pt = factory.CreatePoint(10.0, 20.0)` → `Set ln = factory.CreateLine(0, 0, 50, 0)` → `Set circ = factory.CreateClosedCircle(0, 0, 25.0)`
3. **添加约束**: `Set cst = sketch.Constraints.AddMonoEltDim(refLine, catCstTypeLength)` → `cst.Dimension.Value = 50.0`
4. **退出更新**: `sketch.CloseEdition()` → `part.Update()`
5. **草图轴**: `Set axis = sketch.AbsoluteAxis` → `sketch.GetAbsoluteAxisData axisData` → `sketch.SetAbsoluteAxisData axisData`

### 用户指南索引
| 主题 | 文件路径 |
|------|---------|
| Part Design - Pad | `prtug_C2\prtugbt0501.htm` |
| Part Design - Pocket | `prtug_C2\prtugbt0504.htm` |
| Assembly - 插入组件 | `asmug_C2\asmugbt0400.htm` |
| Assembly - 约束 | `asmug_C2\asmugbt0600.htm` |
| Drafting - 视图创建 | `draug_C2\draugbt0400.htm` |
| Drafting - 尺寸 | `draug_C2\draugbt1000.htm` |
| Sketcher - 定位草图 | `dysug_C2\dysugbt0900.htm` |
| Sketcher - 约束 | `dysug_C2\dysugbt0600.htm` |
