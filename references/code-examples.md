# CATIA V5 机械设计 CAA 代码示例

> 来源: CAAScdInfUseCases, CAAScdPriUseCases, CAAScdAsmUseCases, CAAScdDriUseCases, CAAScdGsiUseCases

---

## 一、文档操作 (Infrastructure)

### 新建文档
```vba
Sub CATMain()
    Dim oNewPartDoc As Document
    Set oNewPartDoc = CATIA.Documents.Add("Part")
End Sub
```

### 打开文档
```vba
Sub CATMain()
    Dim sDocPath As String
    sDocPath = CATIA.SystemService.Environ("CATDocView")
    Dim sFilePath
    sFilePath = CATIA.FileSystem.ConcatenatePaths(sDocPath, _
       "online\CAAScdInfUseCases\samples\CAAInfReadDocument.CATPart")
    Dim iPartDoc As Document
    Set iPartDoc = CATIA.Documents.Open(sFilePath)
End Sub
```

### 保存/关闭文档
```vba
Sub CATMain()
    ' 通过 ActiveDocument
    CATIA.ActiveDocument.Save()
    CATIA.ActiveDocument.Close()
    ' 通过变量名
    iPartDoc.Save()
    iPartDoc.Close()
    ' 通过文档名
    CATIA.Documents.Item("CAAInfReadDocument.CATPart").Save()
    CATIA.Documents.Item("CAAInfReadDocument.CATPart").Close()
End Sub
```

### 文件读写
```vba
Sub CATMain()
    Dim oFileSys As FileSystem
    Set oFileSys = CATIA.FileSystem
    Dim sTmpPath As String
    sTmpPath = CATIA.SystemService.Environ("CATTemp")
    ' 创建文件
    Dim oFile As File
    Set oFile = oFileSys.CreateFile(sTmpPath & "\test.txt", False)
    Dim oStream As TextStream
    Set oStream = oFile.OpenAsTextStream("ForWriting")
    oStream.Write "Hello World" & Chr(10)
    oStream.Close
    ' 读取文件
    Set oFile = oFileSys.GetFile(sTmpPath & "\test.txt")
    Set oStream = oFile.OpenAsTextStream("ForReading")
    Dim sBuffer As String
    Do Until oStream.AtEndOfStream
        sBuffer = oStream.ReadLine
    Loop
    oStream.Close
End Sub
```

---

## 二、零件设计 (Prismatic)

### 创建 Pad (凸台)
```vba
Sub CATMain()
    Dim sDocPath As String
    sDocPath = CATIA.SystemService.Environ("CATDocView")
    Dim oDoc As Document
    Set oDoc = CATIA.Documents.Open(sDocPath & _
             "\online\CAAScdPriUseCases\samples\CAAPriPad.CATPart")

    Dim oPart As Part
    Set oPart = oDoc.Part
    Dim oBody As Body
    Set oBody = oPart.Bodies.Item("PartBody")
    Dim oSketch As Sketch
    Set oSketch = oBody.Sketches.Item("Sketch.1")

    ' 创建Pad，默认第一限制20mm
    Dim oPad As Pad
    Set oPad = oPart.ShapeFactory.AddNewPad(oSketch, 20.0)
    oPart.Update

    ' 设置第一限制为40mm
    oPad.FirstLimit.Dimension.Value = 40.0
    oPart.Update

    ' 对称拉伸
    oPad.IsSymmetric = True
    oPart.Update
End Sub
```

### 创建 Pocket (凹槽)
```vba
Sub CATMain()
    Dim sDocPath As String
    sDocPath = CATIA.SystemService.Environ("CATDocView")
    Dim oDoc As Document
    Set oDoc = CATIA.Documents.Open(sDocPath & _
             "\online\CAAScdPriUseCases\samples\CAAPriPocket.CATPart")

    Dim oPart As Part
    Set oPart = oDoc.Part
    Dim oBody As Body
    Set oBody = oPart.Bodies.Item("PartBody")
    Dim oSketch As Sketch
    Set oSketch = oBody.Sketches.Item("Sketch.2")

    ' 创建Pocket，默认深度20mm
    Dim oPocket As Pocket
    Set oPocket = oPart.ShapeFactory.AddNewPocket(oSketch, 20.0)
    oPart.Update

    ' 设置第一限制为30mm
    oPocket.FirstLimit.Dimension.Value = 30.0
    oPart.Update
End Sub
```

### 创建边圆角 (Edge Fillet)
```vba
Sub CATMain()
    Dim sDocPath As String
    sDocPath = CATIA.SystemService.Environ("CATDocView")
    Dim oPartDocument As PartDocument
    Set oPartDocument = CATIA.Documents.Open(sDocPath & _
             "\online\CAAScdPriUseCases\samples\Pad.CATPart")

    Dim oPart As Part
    Set oPart = CATIA.ActiveDocument.Part
    Dim oBody As Body
    Set oBody = oPart.Bodies.Item("MechanicalTool.1")
    Dim oPad As Pad
    Set oPad = oBody.Shapes.Item("Pad.1")

    ' 获取Pad的垂直边BRep引用
    Dim oEdge1 As Reference
    Set oEdge1 = oPart.CreateReferenceFromBRepName("REdge:(Edge:...)", oPad)

    ' 创建常量半径圆角，半径5mm，传播到切线连续边
    Dim oEdgeFillet As ConstRadEdgeFillet
    Set oEdgeFillet = oPart.ShapeFactory.AddNewEdgeFilletWithConstantRadius(oEdge1, 1, 5.0)
    oEdgeFillet.Radius.Value = 5.0
    oEdgeFillet.EdgePropagation = 1

    ' 添加更多边
    oEdgeFillet.AddObjectToFillet oEdge2
    oPart.Update
End Sub
```

### 修改孔特征 (批量)
```vba
' 从文本文件读取孔参数，批量修改孔类型/直径/公差/螺纹
' 关键API:
oHole.Type = catCounterboredHole          ' 设置孔类型
oHole.Diameter.Value = 10.0               ' 设置直径
oHole.Diameter.MaximumTolerance = 0.1     ' 设置上公差
oHole.Diameter.MinimumTolerance = -0.1    ' 设置下公差
oHole.BottomLimit.LimitMode = catOffsetLimit  ' 底部限制模式
oHole.BottomLimit.Dimension.Value = 30.0  ' 底部深度
oHole.ThreadingMode = catThreadedHoleThreading  ' 螺纹模式
oHole.ThreadDiameter.Value = 8.0         ' 螺纹直径
oHole.ThreadDepth.Value = 20.0            ' 螺纹深度
```

### 修改圆周阵列
```vba
' 选中圆周阵列，修改实例数和不等角度间距
oCircularPattern.AngularRepartition.InstancesCount.Value = 6
oCircularPattern.CircularPatternParameters = catUnequalAngularSpacing
oCircularPattern.SetUnequalStep 6
oCircularPattern.SetInstanceAngularSpacing 2, 30.0
oCircularPattern.SetInstanceAngularSpacing 3, 75.0
```

---

## 三、装配设计 (Assembly)

### 创建装配孔 (Assembly Hole)
```vba
Sub CATMain()
    Dim sDocPath As String
    sDocPath = CATIA.SystemService.Environ("CATDocView")
    Dim sFilePath
    sFilePath = CATIA.FileSystem.ConcatenatePaths(sDocPath, _
                "online\CAAScdAsmUseCases\samples\AssemblyHole.CATProduct")
    Dim oDoc As Document
    Set oDoc = CATIA.Documents.Open(sFilePath)

    Dim oRootProduct As Product
    Set oRootProduct = CATIA.ActiveDocument.Product
    Dim oSkeletton As Product
    Set oSkeletton = oRootProduct.Products.Item("Skeletton.1")

    ' 获取定位草图
    Dim oSkelDocument As PartDocument
    Set oSkelDocument = CATIA.Documents.Item("Skeletton.CATPart")
    Dim oBody As Body
    Set oBody = oSkelDocument.Part.Bodies.Item("PartBody")
    Dim oPosSketch As Sketch
    Set oPosSketch = oBody.Sketches.Item("Positioning sketch for assembly hole")

    ' 获取AssemblyFeatures
    Dim oAssemblyFeatures As AssemblyFeatures
    Set oAssemblyFeatures = oRootProduct.GetTechnologicalObject("AssemblyFeatures")

    ' 创建装配孔，深度10mm
    Dim oAssemblyHole As AssemblyHole
    Set oAssemblyHole = oAssemblyFeatures.AddAssemblyHole(oPosSketch, oSkeletton, 10.0, oSkeletton)

    ' 影响部件
    oAssemblyHole.AddAffectedComponent oPlaque1
    oAssemblyHole.AddAffectedComponent oPlaque2

    ' 设置参数
    oAssemblyHole.Diameter.Value = 10.0
    oAssemblyHole.Type = catCounterboredHole
    oAssemblyHole.AnchorMode = catExtremPointHoleAnchor
    oAssemblyHole.HeadDiameter.Value = 15.0
    oAssemblyHole.HeadDepth.Value = 5.0
    oAssemblyHole.BottomLimit.LimitMode = catOffsetLimit
    oAssemblyHole.BottomLimit.Dimension.Value = 30.0
    oAssemblyHole.BottomType = catVHoleBottom
    oAssemblyHole.BottomAngle.Value = 120.0

    oRootProduct.Update
End Sub
```

### 通过发布创建装配约束
```vba
Sub CATMain()
    Dim oRootProduct As Product
    Set oRootProduct = CATIA.ActiveDocument.Product
    Dim oPlate As Product
    Set oPlate = oRootProduct.Products.Item("Plate.1")
    Dim oScrew1 As Product
    Set oScrew1 = oRootProduct.Products.Item("Screw.1")

    ' 获取约束集合
    Dim oConstraints As Collection
    Set oConstraints = oRootProduct.Connections("CATIAConstraints")

    ' 通过Publication创建偏移约束
    Dim oPlatePub As Publication
    Set oPlatePub = oPlate.Publications.Item("Top")
    Dim oPlateRef As Reference
    Set oPlateRef = oPlatePub.Valuation

    Dim oScrewPub As Publication
    Set oScrewPub = oScrew1.Publications.Item("HeadBottom")
    Dim oScrewRef As Reference
    Set oScrewRef = oScrewPub.Valuation

    Dim oConstraint As Constraint
    Set oConstraint = oConstraints.AddBiEltCst(catCstTypeDistance, oPlateRef, oScrewRef)
    oConstraint.Dimension.Value = 2.0
    oConstraint.Orientation = CATCstOrientOpposite

    ' 创建重合约束
    Set oPlatePub = oPlate.Publications.Item("Hole1")
    Set oPlateRef = oPlatePub.Valuation
    Set oScrewPub = oScrew1.Publications.Item("Axis")
    Set oScrewRef = oScrewPub.Valuation
    Set oConstraint = oConstraints.AddBiEltCst(catCstTypeOn, oPlateRef, oScrewRef)

    oRootProduct.Update
End Sub
```

---

## 四、工程图 (Drafting)

### 创建生成视图
```vba
Sub CATMain()
    Dim sDocPath As String
    sDocPath = CATIA.SystemService.Environ("CATDocView")

    ' 打开3D零件
    Dim oPartToDraw As PartDocument
    Set oPartToDraw = CATIA.Documents.Open(sDocPath & _
             "\online\CAAScdDriUseCases\samples\Cube.CATPart")

    ' 创建工程图
    Dim oDrawing As DrawingDocument
    Set oDrawing = CATIA.Documents.Add("Drawing")

    Dim oSheet As DrawingSheet
    Set oSheet = oDrawing.Sheets.ActiveSheet

    ' 创建前视图
    Dim oFrontView As DrawingView
    Set oFrontView = oSheet.Views.Add("Front View")

    ' 设置生成行为
    Dim oFrontViewGB As DrawingViewGenerativeBehavior
    Set oFrontViewGB = oFrontView.GenerativeBehavior
    Set oFrontViewGB.Document = oPartToDraw
    ' 定义投影平面 (XY平面)
    oFrontViewGB.DefineFrontView 1, 0, 0, 0, 1, 0

    ' 定位视图
    oFrontView.x = 300
    oFrontView.y = 150
    oFrontViewGB.Update
End Sub
```

### 创建标题栏表格
```vba
Sub CATMain()
    CATIA.DisplayFileAlerts = False

    ' 创建工程图
    Dim oDrwDocument As DrawingDocument
    Set oDrwDocument = CATIA.Documents.Add("Drawing")
    oDrwDocument.Standard = catISO

    Dim oDrwSheet As DrawingSheet
    Set oDrwSheet = oDrwDocument.Sheets.ActiveSheet
    oDrwSheet.PaperSize = catPaperA4
    oDrwSheet.Orientation = catPaperLandscape
    oDrwSheet.Scale2 = 1

    Dim oDrwView As DrawingView
    Set oDrwView = oDrwSheet.Views.ActiveView

    ' 创建表格 (行数, 列数, 行高, 列宽)
    Dim oDrwTable As DrawingTable
    Set oDrwTable = oDrwView.Tables.Add(107, 70, 9, 9, 5, 20)
    oDrwTable.Name = "Title Block"

    ' 关闭自动计算以提高合并性能
    oDrwTable.ComputeMode = CatTableComputeOFF

    ' 合并单元格
    oDrwTable.MergeCells 1, 1, 2, 2
    oDrwTable.MergeCells 1, 3, 1, 7

    ' 设置行列尺寸
    oDrwTable.SetRowSize 1, 20
    oDrwTable.SetColumnSize 1, 45

    ' 重新开启自动计算
    oDrwTable.ComputeMode = CatTableComputeON

    CATIA.ActiveWindow.ActiveViewer.Reframe
End Sub
```

### 批量更新图纸
```vba
Sub CATMain()
    CATIA.DisplayFileAlerts = False
    Dim oFileSys As FileSystem
    Set oFileSys = CATIA.FileSystem

    Dim sFolderPath As String
    sFolderPath = InputBox("Enter folder path:", "Update Sheets", "")
    Dim oFolder As Folder
    Set oFolder = oFileSys.GetFolder(sFolderPath)

    Dim iI, iJ
    For iI = 1 To oFolder.Files.Count
        Dim oFile As Object
        Set oFile = oFolder.Files.Item(iI)
        If InStr(oFile.Name, ".CATDrawing") <> 0 Then
            Dim oDoc As Document
            Set oDoc = CATIA.Documents.Open(oFile.Path)
            For iJ = 1 To oDoc.Sheets.Count
                oDoc.Sheets.Item(iJ).ForceUpdate
            Next
            oDoc.Close
        End If
    Next
End Sub
```

---

## 五、形状设计 (GSD)

### 创建接合曲面 (Join)
```vba
Sub CATMain()
    Dim sDocPath As String
    sDocPath = CATIA.SystemService.Environ("CATDocView")
    Dim oPartDocument As PartDocument
    Set oPartDocument = CATIA.Documents.Open(sDocPath & _
             "\online\CAAScdGsiUseCases\samples\CAAGsiCreateJoinSurface.CATPart")

    ' 获取OpenBody
    Dim hybridBodies1 As HybridBodies
    Set hybridBodies1 = oPartDocument.Part.HybridBodies
    Dim OpenBody1 As HybridBody
    Set OpenBody1 = hybridBodies1.Item("Open_body.2")

    ' 获取两个曲面特征引用
    Dim hybridShapeFill1 As HybridShape
    Set hybridShapeFill1 = OpenBody1.HybridShapes.Item("Fill.1")
    Dim reference1 As Reference
    Set reference1 = oPartDocument.Part.CreateReferenceFromObject(hybridShapeFill1)

    Dim hybridShapeExtrude1 As HybridShape
    Set hybridShapeExtrude1 = OpenBody1.HybridShapes.Item("Extrude.1")
    Dim reference2 As Reference
    Set reference2 = oPartDocument.Part.CreateReferenceFromObject(hybridShapeExtrude1)

    ' 创建Join
    Dim hybridShapeFactory1 As Factory
    Set hybridShapeFactory1 = oPartDocument.Part.HybridShapeFactory
    Dim hybridShapeAssemble1 As HybridShapeAssemble
    Set hybridShapeAssemble1 = hybridShapeFactory1.AddNewJoin(reference1, reference2)

    ' 插入到OpenBody
    OpenBody1.AppendHybridShape hybridShapeAssemble1
    oPartDocument.Part.InWorkObject = hybridShapeAssemble1
    oPartDocument.Part.Update
End Sub
```

### 创建Open Body
```vba
Sub CATMain()
    Dim PartDocument1 As Document
    Set PartDocument1 = CATIA.Documents.Add("Part")

    Dim hybridBodies1 As HybridBodies
    Set hybridBodies1 = PartDocument1.Part.HybridBodies
    Dim OpenBody1 As HybridBody
    Set OpenBody1 = hybridBodies1.Add()
    Dim OpenBody2 As HybridBody
    Set OpenBody2 = hybridBodies1.Add()

    PartDocument1.Part.Update
End Sub
```

### 快速入门 — 创建五个圆柱体
```vba
Sub CATMain()
    Dim documents1 As Documents
    Set documents1 = CATIA.Documents
    Dim partDocument1 As Document
    Set partDocument1 = documents1.Add("Part")
    Dim part1 As Part
    Set part1 = partDocument1.Part
    Dim bodies1 As Bodies
    Set bodies1 = part1.Bodies
    Dim body1 As Body
    Set body1 = bodies1.Item("HybridBody.1")
    Dim sketches1 As Sketches
    Set sketches1 = body1.Sketches
    Dim originElements1 As OriginElements
    Set originElements1 = part1.OriginElements
    Dim reference1 As AnyObject
    Set reference1 = originElements1.PlaneXY

    x = 0
    For I = 1 To 5
        Dim sketch1 As Sketch
        Set sketch1 = sketches1.Add(reference1)
        Dim factory2D1 As Factory2D
        Set factory2D1 = sketch1.OpenEdition()
        Dim circle2D1 As Circle2D
        Set circle2D1 = factory2D1.CreateClosedCircle(x, 0.0, 10.0)
        circle2D1.ReportName = 3
        sketch1.CloseEdition
        part1.Update
        Dim shapeFactory1 As Factory
        Set shapeFactory1 = part1.ShapeFactory
        Dim pad1 As Pad
        Set pad1 = shapeFactory1.AddNewPad(sketch1, 20.0)
        part1.Update
        x = x + 25
    Next
End Sub
```
