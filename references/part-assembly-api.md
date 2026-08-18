# CATIA V5 零件设计与装配设计 API 参考

> 来源: PartInterfaces, CATAssemblyInterfaces, MecModInterfaces

---

## 一、Part Design API

### Pad (凸台)
- 继承自 `Prism`，通过 `ShapeFactory.AddNewPad(Reference iProfile, iLength)` 创建
- `FirstLimit`/`SecondLimit` (Limit): 控制拉伸限制
- `DirectionOrientation`: `catRegularOrientation`/`catInverseOrientation`
- `DirectionType`: `catNormalToSketchDirection`/`catNotNormalToSketchDirection`
- `IsSymmetric`: 对称拉伸
- `IsThin`: 薄壁

### Pocket (凹槽)
- 继承自 `Prism`，通过 `ShapeFactory.AddNewPocket(Reference iProfile, iDepth)` 创建
- 属性同 Pad

### Hole (孔)
- 通过 `ShapeFactory.AddNewHole(...)` / `AddNewHoleFromPoint(...)` / `AddNewHoleFromSketch(...)` / `AddNewHoleWithConstraint(...)` 创建
- 属性: `Type`(CatHoleType), `Diameter`(Length), `BottomType`(CatHoleBottomType), `BottomAngle`(Angle), `HeadDiameter`/`HeadDepth`(Length), `ThreadingMode`(CatHoleThreadingMode), `ThreadDepth`/`ThreadDiameter`/`ThreadPitch`
- 方法: `GetDirection()`/`SetDirection(Reference)`, `GetOrigin()`/`SetOrigin(Reference)`, `Reverse()`
- CatHoleType: `catSimpleHole`, `catTaperedHole`, `catCounterboredHole`, `catCountersunkHole`, `catCounterdrilledHole`

### Prism (Pad/Pocket基类)
- `FirstLimit`/`SecondLimit` (Limit, 只读)
- `Limit.Dimension` (Length, 只读) — 限制尺寸
- `Limit.LimitMode` (CatLimitMode): `catOffsetLimit`, `catUpToNextLimit`, `catUpToLastLimit`, `catUpToPlaneLimit`, `catUpToSurfaceLimit`, `catUpThruNextLimit`, `catUntilLimit`

### EdgeFillet (边圆角)
- `ShapeFactory.AddNewEdgeFilletWithConstantRadius(Reference iEdge, iPropagation, iRadius)` — 常量半径
- `ShapeFactory.AddNewEdgeFilletWithVaryingRadius(...)` — 变量半径
- 属性: `Radius`(Length), `EdgePropagation`(CatFilletEdgePropagation)
- 方法: `AddObjectToFillet(Reference)`, `WithdrawObjectToFillet(Reference)`

### Chamfer (倒角)
- `ShapeFactory.AddNewChamfer(...)`
- 属性: `Mode`(CatChamferMode: `catTwoLengthChamfer`/`catLengthAngleChamfer`), `Length1`/`Length2`(Length), `Angle`(Angle), `Orientation`(CatChamferOrientation), `Propagation`(CatChamferPropagation)
- 方法: `AddElementToChamfer(Reference)`, `WithdrawElementToChamfer(Reference)`

### Draft (拔模)
- `ShapeFactory.AddNewDraft(...)`
- 属性: `Mode`(CatDraftMode: `catStandardDraftMode`/`catReflectKeepFaceDraftMode`/`catReflectKeepEdgeDraftMode`), `PartingElement`(Reference), `DraftDomains`(DraftDomains)

### Rib / Slot (扫掠)
- `ShapeFactory.AddNewRib(Reference iProfile, Reference iCenterCurve)` — 肋(添加材料)
- `ShapeFactory.AddNewSlot(Reference iProfile, Reference iCenterCurve)` — 开槽(去除材料)

### SolidCombine (实体组合)
- `ShapeFactory.AddNewSolidCombine(...)`
- 属性: `FirstComponentProfile`/`FirstComponentDirection`(Reference), `SecondComponentProfile`/`SecondComponentDirection`(Reference)

### Split (分割)
- `ShapeFactory.AddNewSplit(...)`
- `SplittingSide`(CatSplitSide: `catPositiveSide`/`catNegativeSide`)

### ShapeFactory 完整创建方法列表
| 方法 | 功能 |
|------|------|
| `AddNewPad`/`AddNewPadFromRef` | 凸台 |
| `AddNewPocket`/`AddNewPocketFromRef` | 凹槽 |
| `AddNewHole`/`AddNewHoleFromPoint`/`AddNewHoleFromSketch`/`AddNewHoleWithConstraint`/`AddNewHoleWith2Constraints` | 孔 |
| `AddNewShaft`/`AddNewShaftFromRef` | 旋转体 |
| `AddNewGroove`/`AddNewGrooveFromRef` | 旋转槽 |
| `AddNewRib`/`AddNewRibFromRef` | 肋 |
| `AddNewSlot`/`AddNewSlotFromRef` | 开槽 |
| `AddNewSolidCombine` | 实体组合 |
| `AddNewEdgeFilletWithConstantRadius`/`AddNewEdgeFilletWithVaryingRadius` | 边圆角 |
| `AddNewFaceFillet`/`AddNewTritangentFillet` | 面圆角 |
| `AddNewChamfer` | 倒角 |
| `AddNewDraft`/`AddNewAutoDraft` | 拔模 |
| `AddNewShell` | 壳体 |
| `AddNewThickness`/`AddNewThickSurface` | 加厚 |
| `AddNewSplit` | 分割 |
| `AddNewAdd`/`AddNewRemove`/`AddNewAssemble`/`AddNewIntersect`/`AddNewTrim` | 布尔操作 |
| `AddNewSewSurface`/`AddNewCloseSurface`/`AddNewLoft`/`AddNewBlend` | 曲面操作 |
| `AddNewMirror`/`AddNewScaling` | 镜像/缩放 |
| `AddNewStiffener` | 加强筋 |
| `AddNewCircPattern`/`AddNewRectPattern`/`AddNewUserPattern` | 阵列 |
| `AddNewThreadWithRef`/`AddNewThreadWithOutRef` | 螺纹 |

---

## 二、Assembly Design API

### AssemblyFeatures (集合)
- 通过 `Product.GetTechnologicalObject("AssemblyFeatures")` 获取
- `AddAssemblyHole(Sketch, Product, iDepth, Product) As AssemblyHole`
- `AddAssemblyPocket(...) As AssemblyPocket`
- `AddAssemblySplit(...) As AssemblySplit`
- `AddAssemblyAdd(Body, Product, Product) As AssemblyFeature` — 添加体
- `AddAssemblyRemove(Body, Product, Product) As AssemblyFeature` — 移除体
- `Item(iIndex)`, `Remove(iIndex)`

### AssemblyHole
- 属性: `Type`(CatHoleType), `Diameter`(Length), `AnchorMode`(CatHoleAnchorMode), `BottomType`/`BottomLimit`/`BottomAngle`, `HeadDiameter`/`HeadDepth`, `Sketch`, `SketchComponent`(Product)
- 方法: `GetDirection()`, `GetOrigin()`, `SetDirection(...)`

### AssemblyPocket
- 属性: `DirectionOrientation`(CatPrismOrientation), `DirectionType`(CatPrismExtrusionDirection), `FirstLimit`/`SecondLimit`(Limit), `IsSymmetric`, `Sketch`, `SketchComponent`(Product)
- 方法: `GetDirection()`, `ReverseInnerSide()`, `SetDirection(...)`

### AssemblySplit
- 属性: `SplittingComponent`(Product), `SplittingElement`(Reference), `SplittingSide`(CatSplitSide)
- 方法: `ModifySplittingElement(...)`

### AssemblyFeature (基类)
- 方法: `AddAffectedComponent(Product)`, `AffectedComponentsCount()`, `ListAffectedComponents(...)`, `RemoveAffectedComponent(...)`

### Assembly 枚举
- CatAsmConstraintCreationMode, CatAsmUpdateMode, CatAsmRedundancyMode, CatAsmQuickConstraintMode, CatAsmPasteComponentMode

---

## 三、MecModInterfaces (通用接口)

### Part (零件对象)
- 通过 `partDoc.Part` 获取
- 属性: `Bodies`(Bodies), `HybridBodies`(HybridBodies), `ShapeFactory`(ShapeFactory), `HybridShapeFactory`, `MainBody`, `InWorkObject`, `Constraints`(Constraints), `Parameters`, `Relations`, `OriginElements`(OriginElements), `AxisSystems`
- 方法: `Update()`, `UpdateObject(AnyObject)`, `FindObjectByName(String)`, `CreateReferenceFromObject(AnyObject)`, `CreateReferenceFromBRepName(String)`, `Activate(AnyObject)`, `Inactivate(AnyObject)`, `IsInactive(AnyObject)`, `IsUpToDate(AnyObject)`

### Bodies / Body
- `Bodies.Add() As Body` — 创建新体
- `Bodies.Item(iIndex) As Body` — 按索引或名称获取
- `Body.Shapes`(Shapes), `Body.Sketches`(Sketches), `Body.HybridBodies`(HybridBodies), `Body.HybridShapes`(HybridShapes)
- `Body.InsertHybridShape(HybridShape)`

### HybridBody (几何集)
- `HybridBodies.Add() As HybridBody` — 创建新几何集
- 属性: `HybridBodies`(HybridBodies), `HybridShapes`(HybridShapes), `GeometricElements`
- 方法: `AppendHybridShape(HybridShape)`

### Sketches
- `Sketches.Add(Reference iPlane) As Sketch` — 在指定平面上创建草图

### Constraints / Constraint
- `Constraints.AddMonoEltCst(CatConstraintType, Reference) As Constraint` — 单元素约束
- `Constraints.AddBiEltCst(CatConstraintType, Reference, Reference) As Constraint` — 双元素约束
- `Constraints.AddTriEltCst(CatConstraintType, Reference, Reference, Reference) As Constraint` — 三元素约束
- Constraint属性: `Type`(CatConstraintType), `Status`(CatConstraintStatus), `Dimension`(Dimension), `Orientation`(CatConstraintOrientation)
- Constraint方法: `Activate()`, `Deactivate()`, `IsInactive()`
- CatConstraintType: `catCstTypeDistance`, `catCstTypeOn`, `catCstTypeConcentricity`, `catCstTypeTangency`, `catCstTypeLength`, `catCstTypeAngle`, `catCstTypeParallelism`, `catCstTypePerpendicularity`, `catCstTypeRadius`, `catCstTypeSymmetry`, `catCstTypeReference` 等

---

## 四、常用操作步骤

### Part Design
1. **创建Pad**: `Set pad = part.ShapeFactory.AddNewPad(sketchRef, 20.0)` → `pad.FirstLimit.Dimension.Value = 40` → `part.Update()`
2. **创建Pocket**: `Set pocket = part.ShapeFactory.AddNewPocket(sketchRef, 20.0)` → `pocket.FirstLimit.Dimension.Value = 30` → `part.Update()`
3. **创建Hole**: `Set hole = part.ShapeFactory.AddNewHoleFromPoint(refPoint, refFace, 10.0)` → `hole.Type = catSimpleHole` → `hole.Diameter.Value = 10`
4. **创建Chamfer**: `Set chamfer = part.ShapeFactory.AddNewChamfer(refEdge)` → `chamfer.Mode = catLengthAngleChamfer`
5. **创建EdgeFillet**: `Set fillet = part.ShapeFactory.AddNewEdgeFilletWithConstantRadius(refEdge, 1, 5.0)`

### Assembly Design
1. **获取AssemblyFeatures**: `Set assyFeatures = product.GetTechnologicalObject("AssemblyFeatures")`
2. **创建AssemblyHole**: `Set assyHole = assyFeatures.AddAssemblyHole(sketch, sketchComp, 10.0, posComp)` → `assyHole.AddAffectedComponent comp1` → `assyHole.Type = catCounterboredHole`
3. **创建约束**: `Set cst = constraints.AddBiEltCst(catCstTypeDistance, ref1, ref2)` → `cst.Dimension.Value = 2.0`
