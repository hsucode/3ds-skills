---
name: catia-v5-mechanical-design-skill
description: CATIA V5机械设计模块API参考与代码示例。涵盖零件设计、装配设计、工程图、草图器。当用户需要进行CATIA V5机械设计自动化编程、查阅API接口、编写CATScript/VBA宏时使用。
---

# CATIA V5 机械设计

## 覆盖模块
- Part Design (零件设计) — Pad/Pocket/Hole/Fillet/Chamfer/Draft/Rib/Slot
- Assembly Design (装配设计) — AssemblyHole/Pocket/Split/Boolean/Constraints
- Generative Drafting (生成式工程图) — Sheet/View/Dimension/Table/Text
- Interactive Drafting (交互式工程图) — 2D元素创建与编辑
- Sketcher (草图器) — Sketch/Factory2D/Point2D/Line2D/Circle2D/Constraints

## API参考目录
- [零件设计与装配设计API](./references/part-assembly-api.md) — PartInterfaces/MecModInterfaces/CATAssemblyInterfaces
- [工程图与草图器API](./references/drafting-sketcher-api.md) — DraftingInterfaces/SketcherInterfaces
- [CAA代码示例](./references/code-examples.md) — 23个CATScript/VBA宏脚本

## 文档库索引
- `INDEX.md`（根目录）：`online/` 下 300+ 离线 HTML 文档的总索引，按模块列出精确查找路径、命名规则与完整文件夹清单，检索时优先查阅。
- `examples/`：待补充的示例脚本目录（当前为空）。

## 文档库资源
原始离线文档位于: `d:\SYNC\DS-SKILLS\catia-v5-skills\online\`
- 用户指南: `prtug_C2`(Part), `asmug_C2`(Assembly), `draug_C2`(Drafting), `dysug_C2`(Sketcher)
- API接口: `interfaces\PartInterfaces\`, `interfaces\CATAssemblyInterfaces\`, `interfaces\MecModInterfaces\`, `interfaces\DraftingInterfaces\`, `interfaces\SketcherInterfaces\`
- 宏脚本: `CAAScdPriUseCases\macros\`, `CAAScdAsmUseCases\macros\`, `CAAScdDriUseCases\macros\`, `CAAScdInfUseCases\macros\`, `CAAScdGsiUseCases\macros\`

## 核心对象层次
```
Part → Bodies → Body → Shapes/Sketches/HybridBodies
     → ShapeFactory (创建Pad/Pocket/Hole/Fillet/Chamfer...)
     → HybridShapeFactory (创建曲面/曲线/点)
     → Constraints → Constraint
     → OriginElements (PlaneXY/PlaneYZ/PlaneZX)

DrawingDocument → Sheets → Sheet → Views → View → Texts/Dimensions/Tables/Factory2D

Product → Products → AssemblyFeatures → AssemblyHole/Pocket/Split
```
