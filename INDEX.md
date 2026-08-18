# CATIA V5 离线文档索引 (online/)

> 本索引用于快速定位 `online/` 下 300+ 离线 HTML 文档。检索时优先 Ctrl+F 本文件；
> 进入具体模块文件夹后，打开该目录下的 `structure.cnfxml` 可查看完整带标题的目录树。

## 一、目录总览（4 大类）

- **用户指南 `*_C2`（301 个）**：按功能模块划分的图文操作手册（User Guide）。每个文件夹内含 `*.htm` 主题页 + `structure.cnfxml` 目录树。
- **API 接口参考 `interfaces/`（82 个）**：各自动化接口类型库的 IDL/HTML 说明（PartInterfaces、CATAssemblyInterfaces、DraftingInterfaces ...）。
- **CAA 用例 `CAAScd*`（51 个）**：按模块的 C++/Automation 示例（UseCases）与技术文章（TechArticles），是宏/VBA 脚本的主要参考来源。
- **脚本参考 `CAAScr*`（7 个）**：Automation / JavaScript / QuickRefs 等脚本化开发资料。

## 二、机械设计领域 — 精确查找路径（本 Skill 覆盖）

### 用户指南（操作手册）

| 模块 | 文件夹路径 |
|------|-----------|
| Part Design（零件设计） | `online/prtug_C2/` |
| Assembly Design（装配设计） | `online/asmug_C2/` |
| Generative Drafting（生成式工程图） | `online/draug_C2/` |
| Interactive Drafting（交互式工程图） | `online/driug_C2/` |
| Sketcher（草图器） | `online/dysug_C2/` |

### API 接口参考

| 接口库 | 文件夹路径 |
|--------|-----------|
| PartInterfaces（Pad/Pocket/Hole/Fillet...） | `online/interfaces/PartInterfaces/` |
| CATAssemblyInterfaces（装配特征/约束） | `online/interfaces/CATAssemblyInterfaces/` |
| MecModInterfaces（Part/Body/Sketch 通用） | `online/interfaces/MecModInterfaces/` |
| DraftingInterfaces（视图/尺寸/表格） | `online/interfaces/DraftingInterfaces/` |
| SketcherInterfaces（2D 几何/约束） | `online/interfaces/SketcherInterfaces/` |
| Drafting2DLInterfaces（3D 内 2D Layout） | `online/interfaces/Drafting2DLInterfaces/` |

### CAA / 宏示例（UseCases）

| 模块 | 文件夹路径 |
|------|-----------|
| Prismatic / Part（零件） | `online/CAAScdPriUseCases/`、`online/CAAScdPriTechArticles/` |
| Assembly（装配） | `online/CAAScdAsmUseCases/`、`online/CAAScdAsmTechArticles/` |
| Drafting（工程图） | `online/CAAScdDriUseCases/`、`online/CAAScdDriTechArticles/` |
| GSD（创成式曲面） | `online/CAAScdGsiUseCases/`、`online/CAAScdGsiTechArticles/` |
| Infrastructure（文档/文件） | `online/CAAScdInfUseCases/`、`online/CAAScdInfTechArticles/` |
| 其他模块 | `online/CAAScd<模块>RriUseCases/` 等（见第五节/附录列表） |

### 脚本快速参考

- `online/CAAScrUseCases/` — Automation 脚本用例
- `online/CAAScrQuickRefs/` — 快速参考
- `online/CAAScrJavaScript/` — JavaScript 自动化
- `online/CAAScrBase/`、`online/CAAScrAutomationImages/`、`online/CAAScrSettings/`、`online/CAAScrTechArticles/`

## 三、命名规则速查

- 文件夹名 = **模块代码 + 文档类型后缀 + `_C2`**。
- 后缀 `ug` = User Guide（用户指南）；`tc` = 其他类型。
- `cfyug*` = CATIA 通用/跨模块基础（点、线、面、变换、测量、UDF、知识模板等，被各模块指南交叉引用）。
- `bascu*` = Basic / 通用设置与定制（如 `bascuprt`=零件定制、`bascuasm`=装配定制）。
- `xomug*` = 特定行业/扩展模块文档集。
- `CAAScd<模块>` = CAA 文档；`<模块>` 缩写见第二节（Pri=零件, Asm=装配, Dri=工程图, Gsi=曲面, Inf=基础 ...）。
- `_C2` 为文档集版本标识，无特殊检索含义。

## 四、常用模块代码速查表

| 代码前缀 | 含义 |
|---------|------|
| `prt` | Part Design 零件设计 |
| `asm` | Assembly Design 装配设计 |
| `dra` | Generative Drafting 生成式工程图 |
| `dri` | Interactive Drafting 交互式工程图 |
| `dys` | Sketcher 草图器 |
| `gsi` | Generative Shape Design 创成式曲面设计 (CAA) |
| `smd` | Sheet Metal Design 钣金设计 |
| `sh1` | Sheet Metal 相关 |
| `wfs` | Wireframe & Surface 线框曲面 |
| `kni` | Kinematics 运动仿真 |
| `dmu` | DMU 数字样机 |
| `dmn` | DMU Navigator 浏览器 |
| `dmo` | DMU Space Analysis 空间分析 |
| `dmr` | DMU Fitting 装配间隙 |
| `str` | Structure Design 结构设计 |
| `fdt` | Functional Tolerancing & Annotation 公差标注 |
| `fss` | Generative Shape Analysis 形状分析 |
| `pkt` | Knowledge Templates / UDF / PowerCopy 知识模板 |
| `cfy` | CATIA 通用/跨模块基础 |
| `bas` | Basic 通用设置与定制 |
| `xom` | 行业扩展模块文档集 |
| `afc` | Abaqus for CATIA V5 有限元 |
| `anl` | Nonlinear / Thermal Analysis 非线性热分析 |
| `abf` | Automotive BiW Fastening 汽车车身连接 |

> 注：以上为常见前缀；其余未列出的文件夹请直接在本文件第五节 Ctrl+F 文件夹代码或功能关键词定位。

## 五、用户指南完整清单（可检索，共 301 个）

| 文件夹 | 文档数 | 主要内容（目录首层） |
|--------|-------|----------------------|
| `abfug_C2` | 72 | Site Map / Overview / What's New? / Getting Started / User Tasks / Automotive BiW Fastening Interoperability / Automotive BiW Fastening and Knowledge / Automotive BiW Fastening and Drafting / Workbench Description / Customizing / Index |
| `afcug_C2` | 283 | Site Map / An Introduction to Abaqus for CATIA V5 / What's New / Working with CATIA V5 Files / Getting Started / Creating a Finite Element Model / Model Properties / Assembly Properties / Part Properties / Modeling Techniques / Structural Simulation History and Environment Definition / Thermal Simul... |
| `amgug_C2` | 49 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Methodology / Glossary / Index |
| `anlug_C2` | 114 | Site Map / An Introduction to Nonlinear Structural Analysis and Thermal Analysis / What's New / Working with CATIA V5 Files / Getting Started / Creating a Finite Element Model / Model Properties / Assembly Properties / Part Properties / Modeling Techniques / Structural Simulation History and Environ... |
| `anrug_C2` | 31 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Index |
| `aslug_C2` | 57 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Administration Tasks / Glossary / Index |
| `asmug_C2` | 69 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interoperability / Workbench Description / Customizing / Reference Information / Glossary / Index |
| `bascuabf_C2` | 4 | Customizing For Automotive Body In White Fastening |
| `bascuapn_C2` | 3 | Customizing for DPM Assembly Process Planner |
| `bascuasl_C2` | 6 | Customizing Settings / Customizing Standards Files To Define Design Tables / Customizing Standards Files To Define Methods for Compensations |
| `bascuasm_C2` | 6 | Customizing for Assembly Design |
| `bascubwp_C2` | 6 | Customizing |
| `bascucbd_C2` | 4 | Customizing |
| `bascucollab_C2` | 8 | Customizing VPM Instant Collaboration |
| `bascucpd_C2` | 5 | Composites Design |
| `bascuctg_C2` | 4 | Customizing |
| `bascucwi_C2` | 4 | SMARTEAM (CWi) / Document |
| `bascuddl_C2` | 4 | DELMIA D5 |
| `bascudmn_C2` | 10 | Customizing for DMU Navigator |
| `bascudmo_C2` | 5 | Customizing for DMU Optimizer |
| `bascudmr_C2` | 9 | Customizing for DELMIA Infrastructure |
| `bascudr_C2` | 13 | Customizing for Drafting / Customizing Toolbars |
| `bascudse_C2` | 4 |  |
| `bascudss_C2` | 3 | Shape Sculptor |
| `bascudst_C2` | 4 | DPM Structure Lofting |
| `bascudt1_C2` | 9 | Customizing for DMU Tolerancing Review |
| `bascudu3_C2` | 4 | Customizing for DMU Immersive Review |
| `bascudys_C2` | 5 | Sketcher |
| `bascuE-S_C2` | 9 | General / Display / Diagrams / Electrical Mapping / Design Criteria Settings / Electrical Process Interfacing / Standards / Structure Drawing |
| `bascuec1_C2` | 6 | Customizing |
| `bascuecr_C2` | 3 | Customizing Settings |
| `bascuehf_C2` | 2 | Electrical Harness Flattening |
| `bascuehi_C2` | 2 | Electrical Harness Installation |
| `bascuehs_C2` | 3 | Customizing for Electrical Harness Simulation |
| `bascuelb_C2` | 4 | Electrical Library |
| `bascueld_C2` | 3 | Electrical Connectivity Diagrams |
| `bascuess_C2` | 2 | Equipment Support Structures |
| `bascuest_C2` | 10 | Customizing for Analysis |
| `bascuewr_C2` | 2 | Electrical Wire Routing |
| `bascuews_C2` | 8 | Customizing VPM Navigator |
| `bascufar_C2` | 4 |  |
| `bascufdt_C2` | 20 | Customizing for Functional Tolerancing & Annotation / Customizing for 3D Annotations Infrastructure |
| `bascufit_C2` | 6 | Customizing for DMU Space Analysis |
| `bascufss_C2` | 6 | FreeStyle |
| `bascugen_C2` | 40 | Customizing For General Settings |
| `bascuhaa_C2` | 4 | Customizing RULA Specifications |
| `bascuhbr_C2` | 8 | Customizing for DELMIA Human Builder |
| `bascuhme_C2` | 2 | hmetools options |
| `bascuhpa_C2` | 2 | The Postural Score |
| `bascuicm_C2` | 12 | ICEM Shape Design |
| `bascuima_C2` | 4 |  |
| `bascuint_C2` | 9 | V4 Integration |
| `bascuitf_C2` | 12 | Data Exchange Interfaces |
| `bascukwr_C2` | 13 | Customizing for Knowledgeware / Business Process Knowledge Template / Product Functional Definition / Product Function Optimization / Knowledge / Units / Knowledge Environment / Report Generation / Parameter Tolerance |
| `basculo1_C2` | 7 | View Creation / Administration |
| `bascumar_C2` | 8 | Hold |
| `bascumfg_C2` | 9 | Machining |
| `bascumht_C2` | 6 | Customizing |
| `bascumps_C2` | 5 | Machining Tool Path Simulation |
| `bascumsd_C2` | 3 | Customizing for DPM Assembly Process Planner |
| `bascumtd_C2` | 8 | Mold Tooling Design |
| `bascuphs_C2` | 8 | Photo Studio |
| `bascuprp_C2` | 15 | Digital Process for Manufacturing |
| `bascuprt_C2` | 8 | Customizing |
| `bascupst_C2` | 13 | Product Structure |
| `bascuptp_C2` | 4 | DPM Machining Process Planner |
| `bascurt1_C2` | 9 | Shading Display / Material / Real Time Rendering |
| `bascusdg_C2` | 4 | Generative Shape Design |
| `bascusfd_C2` | 3 | Structure Functional System Design |
| `bascushf_C2` | 3 | DPM Shop Floor Viewer |
| `bascusmd_C2` | 2 | Generative Sheetmetal Design |
| `bascusor_C2` | 4 | Customizing |
| `bascuspa_C2` | 12 | DMU Space Analysis |
| `bascuspe_C2` | 2 | Customizing for DMU Space Engineering |
| `bascuspl_C2` | 5 | Customizing Structure Preliminary Layout |
| `bascusr1_C2` | 2 | Customizing for Structure Design |
| `bascutdf_C2` | 4 |  |
| `bascuwki_C2` | 5 | Customizing |
| `bascuwsu_C2` | 15 | Customizing |
| `basil_C2` | 137 | Site Map / Installation and Deployment Roadmap / What's New? / Installing and Deploying Version 5 / Common Installation and Administration Tools / Index |
| `basst_C2` | 10 | Analysis Symbol / Sketcher Specification Tree Icons / CATDrawing Specification Tree Icons / Part Design Specification Tree Icons |
| `basug_C2` | 320 | Site Map / Overview / What's New? / Basic Tasks / Advanced Tasks / Knowledgeware Applications Interoperability / Workbench Description / Customizing / Reference Information / Methodology / Glossary / Index |
| `bktug_C2` | 139 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Optimal CATIA PLM Usability for Business Process Knowledge Template / Workbench Description / Customizing / Administration Tasks / Reference Information / Methodology / Glossary / Index |
| `CATIAfr_C2` | 396 |  |
| `cbdug_C2` | 67 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `cceug_C2` | 44 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interoperability / Workbench Description / Customizing / Glossary / Index |
| `ccfug_C2` | 22 | Site Map / Overview / What's New?  / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `cciug_C2` | 27 | Site Map / Preface / What's New? / Getting Started / User Tasks / Glossary / Index |
| `cclug_C2` | 25 | Site Map / Overview / What's New? / User Tasks / Workbench Description / Index |
| `ccvug_C2` | 60 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Reference Information / Index |
| `cd1ug_C2` | 36 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing Instant Collaborative Design / Frequently Asked Questions / Index |
| `cfoug_C2` | 18 | Site Map / Overview / What's New? / Getting Started / User Tasks / Cast and Forged Part Optimizer Icons and Commands / Glossary / Index |
| `cfysm_C2` | 0 |  |
| `cfyug_C2` | 113 | Managing the Background Visualization / Transforming Geometry by Affinity / Creating an Axis / Defining An Axis System / Transforming Elements From an Axis to Another / Creating Blended Surfaces / Selecting Bodies / Creating Boundaries / Creating Circles / Creating Connect Curves / Creating Cylindri... |
| `cfyug2dl_C2` | 4 | Managing the Layout View Background / Migrating Draw Data from .Model Files to a Layout / Analyzing View Geometries / Using the Cutting Plane |
| `cfyugactmgmt_C2` | 32 | Common Activity Management Functionalities |
| `cfyuganalysis_C2` | 13 | Image Edition / Advanced Edition for Images and Local Sensors / Changing a Current Analysis Case / Filtering Mesh Parts / Filtering Geometries / Integration with Product Engineering Optimization / Reordering Analysis Children / Importing Finite Element Data from a V4 Model / Creating Octree 3D Mesh ... |
| `cfyugasm_C2` | 79 | User Tasks / Workbench Description / Customizing / Interoperability / Reference information |
| `cfyugbas_C2` | 5 | Opening Existing Documents Using the Browse Window / HLR |
| `cfyugcatdua_C2` | 8 | Using the Data Upward Assistant (CATDUA V5) |
| `cfyugcax_C2` | 9 |  |
| `cfyugccv_C2` | 9 | Analyzing the Pulling Direction |
| `cfyugcollab_C2` | 49 | Instant Collaboration |
| `cfyugconf_C2` | 16 | Conferencing |
| `cfyugcpd_C2` | 22 | Dsiplaying Information on the Fly / Performing a Numerical Analysis / Creating a Core Sampling / Composites / Inspecting the Producibility / Creating a Ply Book |
| `cfyugdataviews_C2` | 18 | Common Data Views Functionalities |
| `cfyugdf1_C2` | 3 | Product to Part / Product to Part Options |
| `cfyugdmu_C2` | 12 | Common DMU Functionalities |
| `cfyugdr_C2` | 169 | Reordering Sheets or Views / Analyzing Sketches / Upgrading Geometry in Views / Large and Small Scale in Drafting and 2D Layout / Dimensions / Dimension Systems / Annotations / Dress-Up Elements / Technological Feature Dimensions / Text Templates / Properties / Print / Images / Generative View Style... |
| `cfyugdradmingvs_C2` | 15 | Administration Tasks |
| `cfyugdys_C2` | 70 | Using the Sketcher Grid / Modifying Element Coordinates / Creating Corners / Creating Chamfers / Trimming Elements / Breaking & Trimming / Closing Elements / Complementing an Arc / Breaking Elements / Creating Mirrored Elements / Moving Elements by Symmetry / Translating Elements / Rotating Elements... |
| `cfyugelec_C2` | 35 | Creating an Adaptative Part / Routing Bundle Segments through Retainers / Selective Loading in Electrical Products / Using the Network Assistant / Electrical Integration from External Data / Electrical Data Exchange Format / Considering External Data Routing in Greater Depth / Protective Coverings o... |
| `cfyugelecK_C2` | 4 | Electrical and Knowledge |
| `cfyugengreq_C2` | 8 | Engineering Requirements Planning |
| `cfyugews_C2` | 8 | Opening a VPM Navigator Window / Opening Objects / Deleting Objects / Refreshing Documents in Session / Sorting and Filtering Error Messages / Saving Child Components Without Locking the Parent / Monitoring System Memory When Working With ENOVIA V5 VPM / Understanding Warmstart/Automatic Save |
| `cfyugfdt_C2` | 64 | User Tasks / Customizing / Reference Information |
| `cfyugflexcable_C2` | 2 | Flex Physical  Simulation Overview |
| `cfyugfss_C2` | 91 | User Tasks / Workbench Description / Customizing |
| `cfyughbr_C2` | 82 | Swept Volume for Manikin Simulation / Restoring an Attached Object's Position / Keeping the Settings of an Hand Grasp / Swept Volume for Manikin Movements / Importing the Swept Volume into the Process / Viewing a Report / Creating an Spot Light / Activating the Manikin Coloring Properties / Manikin ... |
| `cfyughbrcat_C2` | 9 |  |
| `cfyughbrvoa_C2` | 9 |  |
| `cfyugi3c_C2` | 22 | Instant Collaboration |
| `cfyugigrip_C2` | 39 | Transforming Tags / About the Tools Palette / Snapping a Tag to a Part / Updating Cycle Time Reporting / Generating Simulation Reports / Selecting the Parameters for Simulation Reporting / Using Simulation Reporting / Changing Tag or Tag Group Parents / Projecting a Tag / Mirroring a Tag Group or Ro... |
| `cfyugima_C2` | 3 |  |
| `cfyuginspect_C2` | 87 | About Inspect Processes Created Before Release 16 / Loading Parts / Loading and Positioning Resources / Defining a Machine Coordinate System / Saving a Process File with Save Management / Defining a Circle Feature / Measuring a Circle Feature / Verifying the Process with a Simulation / Exporting the... |
| `cfyugitf_C2` | 4 | Importing DXF to 2D Layout for 3D Design |
| `cfyugkwr_C2` | 73 | Parameters / About the Equivalent Dimensions Interface / Controlling Relations Update / Using the Equivalent Dimensions Feature / Refering to External Parameters in a Formula / Using Geometry to Create a Formula / Specifying a Measure in a Formula / Creating Formulas based on Publications / Creating... |
| `cfyuglyot_C2` | 16 | Using the Step Input Box and Construction Elements / Snapping to a Surface / Snapping Resources / Snapping Using 3 Points / Moving Objects with the Quick Translate Command / Snapping to the Center of a Polygon / Using Offset Planes and Advanced Offset Planes / Mirroring Elements / Using the Manipula... |
| `cfyugmeasure_C2` | 33 | Measuring Arc Sections / Measuring Between / Measuring Item / Measuring Inertia / Understanding Exact Measure Versioning / Creating Geometry from Measure Results / Editing Measures / Updating Measures / Using Measures in Knowledgeware / Measures and Sections / Measuring Distance\, Angle and Radius o... |
| `cfyugmfghub_C2` | 82 | Using the Manufacturing Hub |
| `cfyugmhtcat_C2` | 3 |  |
| `cfyugolp_C2` | 66 | Creating a Robot Program / New XML elements and attributes / Setting Parameters / Importing a program / Calibrating Tool Points / Defining Least Squares Calibration / Supported Translators / Native Robot Language Teach |
| `cfyugparameters_C2` | 6 | Editing the Sheet and Tool Parameters / Editing the Sheet and Tool Parameters / Modifying the Bend Extremities / Defining the Bend Corner Relief / Computing the Bend Allowance |
| `cfyugpenmgt_C2` | 12 | Penetration Management |
| `cfyugpkt_C2` | 55 | About The Insert Object Dialog Box / Interactive Templates Quick Reference / Instantiating a Power Copy From a VB Macro / Managing User Defined Features / Managing Part and Assembly Templates / Part Shared Package / Standard Package / Part Design Package / Mechanical Modeler Package / GSD Package / ... |
| `cfyugpprnav_C2` | 5 | Common PPR Navigator Functionalities / Deleting a Process or Resource |
| `cfyugpprtools_C2` | 22 | Common PPR Tools Functionalities |
| `cfyugprcsim_C2` | 28 | Capturing Images / Running Simulations / Modifying Simulations / Choosing a Selection Mode / Seeing the World Coordinate System / Seeing Reference Frames / Seeing Assembly Constraints |
| `cfyugprt_C2` | 65 | Creating Holes / Creating Holes on Non-planar Faces / Locating Holes / Creating Threaded Holes / Defining Current Objects / Changing a Sketch Support / Displaying Parents and Children / Publishing Elements / Updating Parts / Reordering Features / Reordering Sketch-based Features / Deleting Features ... |
| `cfyugpst_C2` | 7 | Displaying the Bill of Material (BOM) / Product Structure Symbols |
| `cfyugrbtcablesim_C2` | 13 |  |
| `cfyugrendering_C2` | 13 | Applying a Material / More About the Material Library / Creating a Camera / Using Knowledgeware Parameters / Using the Camera Commands Toolbar / About the Light Commands Toolbar / Applying Stickers / Modifying Stickers / Importing an Environment / Creating a Turntable |
| `cfyugrvs_C2` | 39 | Creating a Drawing from Meshes / Setting GVS Parameters for ZLevel Maps / Setting GVS Parameters for Mesh Drawings / Activating a Portion of a Cloud / Parameters for the Activate\, Remove and Split dialog boxes / Applying Display Modes / Properties / Modifying Cells Properties / Importing One Digit ... |
| `cfyugscene_C2` | 21 | Managing Enhanced Scenes |
| `cfyugsheetmetal_C2` | 35 | Integration with Generative Drafting / Unfolding / Creating Chamfers / Creating Corners / Creating Multiple Holes / Patterning / Creating a Local Corner Relief / Browsing the Sheetmetal Catalog / Designing in Context / Managing PowerCopies / Browsing the Sheet Metal Catalog / Looking For Sheet Metal... |
| `cfyugsimact_C2` | 29 | Creating an Annotation Activity / Handling Move Activities / Creating and Editing a Viewpoint Activity / Creating a Visibility Activity / Creating Text Message Activities / Creating a Pause Activity / Creating a Simulation Delay / Creating a Device Move Activity / Creating a Grab Activity / Creating... |
| `cfyugsimanl_C2` | 22 | Adding Analysis to Simulations / Controlling Visualization Settings / Using Data Readout / Using Data Readout with Sensors / Using Simulation Trace / Managing Message Windows / Seeing Distance Analysis Outside of Simulations |
| `cfyugsimu_C2` | 28 | Creating Annotation and Review Annotation Activities / Generating a Sequence from an Exploded View / Exploding a Shuttle / Exploding a Constrained Assembly / Exploding a Product / Exploding / Replaying a Compiled Simulation / Generating a Replay / Recording a Simulation / About Color Determination /... |
| `cfyugspa_C2` | 27 | Sectioning / Optimzing Rule-basd Clash Rules / Distance and Band Analysis |
| `cfyugsr1_C2` | 19 | User Tasks |
| `cfyugstamp_C2` | 12 | Creating a Bead / Creating a Bridge / Creating a Curve Stamp / Creating a Dowel / Creating a Flanged Cutout / Creating a Flanged Hole / Creating a Half Pierce Stamp / Creating a Louver / Creating a Circular Stamp / Creating a Stiffening Rib / Creating a Surface Stamp |
| `cfyugstatemgmt_C2` | 22 | Common State Management Functionalities |
| `cfyugstructmfg_C2` | 47 | Detailing Joining Operations / Detailing Initial Marking and Cutting Operations / Detailing Plate Forming Operations / Detailing Profile Bending Operations / Locating Related Products and Activities / Working with Workshop Documents / Setting Up the Symbols Catalog / Adding to the Attachment Line Ca... |
| `cfyugstructure_C2` | 47 | Working with a Cache System / Using Generative View Styles / Creating a Multiline Logical View / About GVS Editor / Graphic Replacement for Reference Plane Systems / Graphic Replacement for Stiffeners / Graphic Replacement for Scallops / Graphic Replacement for Beams / Graphic Replacement for Plates... |
| `cfyugtaa_C2` | 10 | Statistic Laws |
| `cfyugtpe_C2` | 43 | Probing with Multi-Points / Probing Ribs / Probing Operations Parameters / Probing Holes / Probing Corners / Adding Users Parameters / Defining an Area to Machine / Creating Offset Groups / Power Machining - Center / Multi-Pockets Flank Contouring / Power Machining - Side / Recommendations / Pocket ... |
| `cfyugvr_C2` | 12 | Virtual Reality Configurations |
| `cfyugwalls_C2` | 5 | Creating a Flange / Creating a Hem / Creating a User Flange / Creating a Tear Drop |
| `cfyugwebtop_C2` | 4 | Loading a Product from the WebTop in to the VPM Navigator / Managing the User Home Page / Saving Graph Session / Loading an ENOVIA V5 Assembly in the Web Viewer |
| `cfyugwebviewer_C2` | 15 | Web Viewer |
| `cnaug_C2` | 69 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `cpbug_C2` | 20 | Site Map / Overview / What's New?  / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `cpdug_C2` | 182 | Site Map / Overview / What's New? / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `cprug_C2` | 14 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Glossary / Index |
| `cwiug_C2` | 38 | Site Map / Overview / What's New? / User Tasks / Interface Description / Customizing / Administration Tasks / Methodology / Glossary / Index |
| `dalug_C2` | 20 | Site Map / Overview / What's New? / User Tasks / Customizing / Index |
| `dejug_C2` | 17 | Site Map / Overview / What's New? / User Tasks / Customizing / Index |
| `delug_C2` | 20 | Site Map / Overview / What's New? / User Tasks / Customizing / Index |
| `df1ug_C2` | 17 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Reference Information / Index |
| `dglug_C2` | 18 | Site Map / Overview / What's New / User Tasks / Customizing / Index |
| `dilug_C2` | 21 | Site Map / Overview / What's New? / User Tasks / Customizing / Glossary / Index |
| `dmnug_C2` | 167 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interoperability / Workbench Description / Customizing / Glossary / Index |
| `dmoug_C2` | 55 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / DMU Optimizer Interoperability / Customizing / Index |
| `dmrug_C2` | 26 | Site Map / Overview / What's New? / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `dplug_C2` | 24 | Site Map / Overview / What's New? / User Tasks / Customizing / Glossary / Index |
| `draug_C2` | 113 | Site Map / Overview / What's New / Getting Started / User Tasks / Drafting Interoperability / Workbench Description / Customizing / Administration Tasks / Glossary / Index |
| `driug_C2` | 85 | Site Map / Overview / What's New / Getting Started / Basic Tasks / Advanced Tasks / Workbench Description / Customizing / Administration Tasks / Glossary / Index |
| `dseug_C2` | 61 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Administration Tasks / Reference Information / Methodology / Glossary / Index |
| `dslug_C2` | 20 | Site Map / Overview / What's New? / User Tasks / Customizing / Index |
| `dssug_C2` | 70 | Site Map / Overview / What's New? / Getting Started / User Tasks / Shape Sculptor Interoperability / Workbench Description / Customizing / Administration Tasks / Reference Information / Methodology / Index |
| `dt1ug_C2` | 25 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Index |
| `dtlug_C2` | 18 | Site Map / Overview / What's New / User Tasks / Customizing / Index |
| `dulug_C2` | 22 | Site Map / Overview / What's New? / User Tasks / Customizing / Glossary / Index |
| `dysug_C2` | 95 | Site Map / Overview / What's New / Getting Started / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `ec1ug_C2` | 60 | Site Map / Overview / What's New? / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `ecrug_C2` | 71 | Site Map / Preface / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `ehfug_C2` | 62 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interoperability / Workbench Description / Customizing / Glossary / Index |
| `ehiug_C2` | 85 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interoperability / Workbench Description / Customizing / Methodology / Glossary / Index |
| `elbug_C2` | 81 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interoperability / Workbench Description / Customizing / Methodology / Glossary / Index |
| `eldug_C2` | 90 | Site Map / Preface / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `elfug_C2` | 68 | Site Map / Overview / What's New? / User Tasks / Index |
| `eqtug_C2` | 60 | Site Map / Overview / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `estug_C2` | 258 | Site Map / Overview / What's New? / Getting Started / User Tasks / Analysis Application Interoperability / Workbench Description / Customizing / Reference Information / Frequently Asked Questions / Glossary / Index |
| `ewrug_C2` | 54 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interoperability / Workbench Description / Customizing / Glossary / Index |
| `farug_C2` | 26 | Site Map / Overview / What's New? / User Tasks / DMU Fastening Review Interoperability / Workbench Description / Customizing / Index |
| `fdtug_C2` | 198 | Site Map / Overview / What's New / Getting Started / User Tasks / Interoperability / Workbench Description / Customizing / Administration Tasks / Reference Information / Glossary / Index |
| `femug_C2` | 51 | Site Map / Overview / What's New? / Objects & Characteristics / Index |
| `fitug_C2` | 85 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Interoperability / Workbench Description / Customizing / Glossary / Index |
| `fm1ug_C2` | 123 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Reference Information / Administration Tasks / Glossary / Index |
| `fmsug_C2` | 153 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference / Glossary / Index |
| `fr1ug_C2` | 35 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Index |
| `fskug_C2` | 31 | Site Map / Overview / What's New? / Getting Started / User Tasks / Sketch Tracer Interoperability / Workbench Description / Index |
| `fssug_C2` | 86 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Interoperability / Workbench Description / Customizing / Reference Information / Glossary / Index |
| `ha1ug_C2` | 39 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Reference Information / Glossary / Index |
| `haaug_C2` | 26 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `hbrug_C2` | 78 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `hgrug_C2` | 68 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `hmeug_C2` | 38 | Site Map / Overview / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `hpaug_C2` | 33 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Glossary / Index |
| `hvaug_C2` | 112 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `hvdug_C2` | 85 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `i1oug_C2` | 54 | Site Map / Overview / What's New? / ENOVIA / CATIA Interoperability / Index |
| `i3pug_C2` | 15 | Site Map / Overview / What's New? / User Tasks / Workbench Description / Index |
| `iaeug_C2` | 31 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Workbench Description / Customizing / Glossary / Index |
| `icmug_C2` | 102 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Interoperability / Workbench Description / Customizing / Glossary / Index |
| `icons_C2` | 7 |  |
| `imaug_C2` | 129 | Site Map / Overview / What's New? / Getting Started / User Tasks / Imagine and Shape Interoperability / Workbench Description / Customizing / Glossary / Index |
| `intug_C2` | 145 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Glossary / Index |
| `itfug_C2` | 51 | Site Map / Overview / What's New? / User Tasks / Customizing / Administration Tasks / Glossary / Index |
| `kinug_C2` | 129 | Site Map / Overview / What's New? / Getting Started / User Tasks / Advanced Tasks / DMU Kinematics Simulator Interoperability / Workbench Description / Glossary / Index |
| `kwoug_C2` | 45 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Product Engineering Optimizer Interoperability / Workbench Description / Customizing for Product Engineering Optimizer / Glossary / Index |
| `kwrug_C2` | 100 | Site Map / Overview / What's New? / Getting Started / User Tasks / Knowledge Advisor Interoperability / Workbench Description / Customizing for Knowledge Advisor / Reference / Glossary / Index |
| `kwxug_C2` | 92 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Reference / Knowledge Expert Interoperability / Workbench Description / Customizing for Knowledge Expert / Methodology / Glossary / Index |
| `lmgug_C2` | 71 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Methodology / Glossary / Index |
| `lo1ug_C2` | 132 | Site Map / Overview / What's New / Getting Started / User Tasks / Workbench Description / Customizing / Administration Tasks / Glossary / Index |
| `mfgug_C2` | 136 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Methodology / Glossary / Index |
| `mlgug_C2` | 44 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Methodology / Glossary / Index |
| `mmgug_C2` | 54 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Methodology / Glossary / Index |
| `mpaug_C2` | 33 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Reference Information / Glossary / Index |
| `mpgug_C2` | 17 | Site Map / Overview / What's New ? / Getting Started / User Tasks / Workbench Description / Reference Information / Glossary / Index |
| `mpsug_C2` | 59 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Glossary / Index |
| `mtbug_C2` | 50 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Glossary / Index |
| `mtdug_C2` | 90 | Site Map / Overview / What's New? / Getting Started / User Tasks / Mold Tooling Design Workbench Description / Customizing / Administration Tasks / Reference Information / Methodology / Glossary / Index |
| `ncgug_C2` | 30 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Methodology / Glossary / Index |
| `nvgug_C2` | 26 | Site Map / Overview / What's New? / User Tasks / User Interface Description / Glossary / Index |
| `pfdug_C2` | 24 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Index |
| `phsug_C2` | 52 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Workbench Description / Customizing / Glossary / Index |
| `pidug_C2` | 81 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `pipug_C2` | 100 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `pktug_C2` | 86 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Product Knowledge Template Interoperability / Workbench Description / Customizing for Product Knowledge Template / References / Methodology / Frequently Asked Questions / Glossary / Index |
| `ploug_C2` | 92 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `pmgug_C2` | 95 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Methodology / Glossary / Index |
| `prpug_C2` | 61 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Workbench Description / Customizing / Glossary / Index |
| `prtug_C2` | 140 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Administration Tasks / Frequently Asked Questions / Glossary / Index / Home Page |
| `psoug_C2` | 30 | Site Map / Overview / What's New? / Getting Started / User Tasks / Glossary / Index |
| `pstug_C2` | 58 | Site Map / Overview / What's New? / Basic Tasks / Product Structure Infrastructure Interoperability / Workbench Description / Product Structure / Glossary / Index |
| `qsrug_C2` | 56 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Administration Tasks / Reference Information / Methodology / Glossary / Index |
| `rcdug_C2` | 80 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `rsoug_C2` | 19 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Index |
| `rt1ug_C2` | 80 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Frequently Asked Questions / Glossary / Index |
| `sddug_C2` | 79 | Site Map / Overview / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `sdgug_C2` | 127 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Generative Shape Design and Drafting / Generative Shape Design and Knowledge / Generative Shape Design Interoperability / Workbench Description / Customizing / Administration Tasks / Frequently Asked Questions / Glo... |
| `seeug_C2` | 58 | Site Map / Overview / What's New / Getting Started / User Tasks / Supporting Documents / Interface Description / Customizing / Methodology / Glossary / Index |
| `sfdug_C2` | 92 | Site Map / Overview / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `sh1ug_C2` | 28 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Glossary / Index |
| `sheug_C2` | 65 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Workbench Description / Glossary / Index |
| `smdug_C2` | 56 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Administration Task: Setting Standard Parameters / Glossary / Index |
| `smgug_C2` | 82 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Glossary / Index |
| `spaug_C2` | 55 | Site Map / Overview / What's New? / Getting Started / User Tasks / DMU Space Analysis Interoperability / Workbench Description / Customizing / Reference Information / Glossary / Index |
| `sr1ug_C2` | 70 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interoperability with ENOVIA LCA / Workbench Description / Customizing / Glossary / Index |
| `srfug_C2` | 20 | Site Map / Overview / What's New? / Basic Tasks / Workbench Description / Customizing / Index |
| `srtug_C2` | 61 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `ssrug_C2` | 94 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `stlug_C2` | 29 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Administration Tasks / Reference Information / Methodology / Glossary / Index |
| `td1ug_C2` | 151 | Site Map / Overview / What's New ? / Getting Started / User Tasks / Administration Tasks / Methodology / User Interface / Workbench Description / Glossary / Index |
| `tdfug_C2` | 89 | Site Map / Overview / What's New / Getting Started / User Tasks / Workbench Description / Customizing / Administration Tasks / Index |
| `tubug_C2` | 95 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `tudug_C2` | 76 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `ucfug_C2` | 488 | Getting Started / Basic Tasks / Advanced Tasks / Customizing / Glossary |
| `wavug_C2` | 76 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `wd1ug_C2` | 60 | Site Map / Overview / What's New? / Getting Started / User Tasks / Workbench Description / Customizing / Reference Information / Index |
| `wfsug_C2` | 49 | Site Map / Overview / What's New? / Getting Started / Basic Tasks / Advanced Tasks / Wireframe and Surface and Knowledge / Wireframe and Surface Interoperability / Workbench Description / Glossary / Index |
| `wgdug_C2` | 77 | Site Map / Preface / What's New? / Getting Started / User Tasks / Customizing / Workbench Description / Glossary / Index |
| `wpeug_C2` | 74 | Site Map / Overview / What's New? / Getting Started / User Tasks / Interface Description / Customizing / Administration Tasks / Methodology / Frequently Asked Questions / Glossary / Index |
| `xomugabf_C2` | 2 | Optimal CATIA PLM Usability for Automotive BiW Fastening |
| `xomuganaly_C2` | 9 | Analysis Application Interoperability |
| `xomugasm_C2` | 6 | Interoperability |
| `xomugcce_C2` | 9 | Component Catalog Editor Interoperability |
| `xomugcpd_C2` | 3 | Composites Interoperability |
| `xomugdmn_C2` | 24 | DMU Navigator Interoperability |
| `xomugdmo_C2` | 9 | DMU Optimizer Interoperability |
| `xomugdr_C2` | 9 | Drafting Interoperability |
| `xomugdss_C2` | 2 | Optimal CATIA PLM Usability for Shape Sculptor |
| `xomugelec_C2` | 10 | Interoperability |
| `xomugfar_C2` | 2 |  |
| `xomugfdt_C2` | 5 | Interoperability |
| `xomugfsk_C2` | 2 | Optimal CATIA PLM Usability for Sketch Tracer |
| `xomugfss_C2` | 3 | FreeStyle Interoperability |
| `xomugicm_C2` | 4 | Interoperability / Optimal CATIA PLM Usability for ICEM Shape Design |
| `xomugima_C2` | 2 |  |
| `xomugkin_C2` | 5 | DMU Kinematics Simulator Interoperability |
| `xomugkwo_C2` | 4 | Product Engineering Optimizer Interoperability |
| `xomugkwr_C2` | 20 | Knowledgeware Applications Interoperability |
| `xomugkwx_C2` | 6 | Knowledge Expert Interoperability |
| `xomugpim_C2` | 5 | Interoperability |
| `xomugpkt_C2` | 10 | Product Knowledge Template Interoperability |
| `xomugpst_C2` | 17 | Product Structure Interoperability |
| `xomugsdg_C2` | 2 | Optimal CATIA PLM Usability for Generative Shape Design |
| `xomugspa_C2` | 15 | DMU Space Analysis Interoperability / Comparing Clash Command Results |
| `xomugstru_C2` | 4 |  |
| `xomugwfs_C2` | 2 | Optimal CATIA PLM Usability for Wireframe and Surface |

## 附录 A：API 接口库（interfaces/，共 82 个）

```
_index
ABQAutomationItf
CAACompositesItf
CAT3DXmlInterfaces
CATAnalysisInterfaces
CATArrangementInterfaces
CATAssemblyInterfaces
CATBehaviorInterfaces
CATDdeSettingsInterfaces
CATFunctSystemItf
CATGSMIDLItf
CATIAV4Interfaces
CATIdeSettingsInterfaces
CATIPDAdapterInterfaces
CATMatInterfaces
CATMultiCADInterfaces
CATOBMInterfaces
CATPlantShipInterfaces
CATRdgInterfaces
CATReporterInterfaces
CATRmaInterfaces
CATRscInterfaces
CATSchPlatformInterfaces
CATSdeSettingInterfaces
CATSmarTeamIntegInterfaces
CATSmInterfaces
CATStrFunctionalInterfaces
CATTPSInterfaces
CDMAInteroperability
ComponentsCatalogsInterfaces
DMAPSInterfaces
DNBAsyActivityInterfaces
DNBD5IInterfaces
DNBDeviceActivityInterfaces
DNBDeviceInterfaces
DNBDpmInterfaces
DNBEHMInterfaces
DNBEHSInterfaces
DNBEKPInterfaces
DNBFastenerInterfaces
DNBGraphEditor
DNBHumanModelingInterfaces
DNBHumanSimInterfaces
DNBIgpArcCommands
DNBIgpOlpUI
DNBIgpSetupInterfaces
DNBManufacturingLayoutItf
DNBMHIInterfaces
DNBReportingInterfaces
DNBResourceProgramInterfaces
DNBRobotInterfaces
DNBSimActivityInterfaces
DNBSimulationInterfaces
DNBSORInterfaces
DNBStateInterfaces
DNBWorkInterfaces
Drafting2DLInterfaces
DraftingInterfaces
ElecSchematicItf
ENOCD5Interfaces
FittingInterfaces
GenKnowledgeInterfaces
index
InfInterfaces
KinematicsInterfaces
KnowledgeInterfaces
ManufacturingInterfaces
MecModInterfaces
NavigatorInterfaces
OSMInterfaces
PartInterfaces
PCBoardBase
PPRInterfaces
PrismaticMachiningInterfaces
ProductStructureInterfaces
SimulationInterfaces
SketcherInterfaces
SMTInterfaces
SpaceAnalysisInterfaces
StructureInterfaces
SurfaceMachiningInterfaces
System
```

## 附录 B：CAA 文档集（CAAScd*，共 51 个）

```
CAAScd2dlTechArticles
CAAScd2dlUseCases
CAAScdAniTechArticles
CAAScdAniUseCases
CAAScdArrTechArticles
CAAScdArrUseCases
CAAScdAsmTechArticles
CAAScdAsmUseCases
CAAScdBase
CAAScdBKTTechArticles
CAAScdBKTUseCases
CAAScdCD5
CAAScdDmiTechArticles
CAAScdDmuTechArticles
CAAScdDmuUseCases
CAAScdDriTechArticles
CAAScdDriUseCases
CAAScdFsiTechArticles
CAAScdGsiTechArticles
CAAScdGsiUseCases
CAAScdInfTechArticles
CAAScdInfUseCases
CAAScdKhwTechArticles
CAAScdKhwUseCases
CAAScdKniTechArticles
CAAScdKniUseCases
CAAScdMaiTechArticles
CAAScdMaiUseCases
CAAScdMatTechArticles
CAAScdMatUseCases
CAAScdMmrTechArticles
CAAScdMmrUseCases
CAAScdPriTechArticles
CAAScdPriUseCases
CAAScdPspUseCases
CAAScdPstTechArticles
CAAScdPstUseCases
CAAScdRscTechArticles
CAAScdRscUseCases
CAAScdSchUseCases
CAAScdSddTechArticles
CAAScdSddUseCases
CAAScdSfdTechArticles
CAAScdSfdUseCases
CAAScdSMTTechArticles
CAAScdStiTechArticles
CAAScdStiUseCases
CAAScdStrTechArticles
CAAScdStrUseCases
CAAScdTpiTechArticles
CAAScdTpiUseCases
```

## 附录 C：脚本参考集（CAAScr*，共 7 个）

```
CAAScrAutomationImages
CAAScrBase
CAAScrJavaScript
CAAScrQuickRefs
CAAScrSettings
CAAScrTechArticles
CAAScrUseCases
```

