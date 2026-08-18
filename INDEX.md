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

## 附录 A：API 接口库详细索引（interfaces/，共 82 个）

> 每个接口库文件夹对应一个自动化类型库；下文按文件夹列出其中的接口类（`interface_*`）与枚举（`enum_*`），类名即检索关键词。
> 文档路径示例：`online/interfaces/PartInterfaces/interface_Pad_13505.htm`

### _index  —  0 项

### ABQAutomationItf  —  109 项
- 接口类: ABQAnalysisCase, ABQAnalysisCases, ABQAnalysisModel, ABQAnalyticalRigidSurface, ABQBoundaryCondition, ABQBoundaryConditions, ABQClampBC, ABQConcentratedForce, ABQDamperConnectionProperty, ABQDataOutputRequest, ABQDataOutputRequests, ABQDisplacementBC, ABQDisplayGroup, ABQDisplayGroups, ABQExplicitDynamicsStep, ABQFastenedConnectionEnhancement, ABQFastenedPair, ABQFHOutputRequest, ABQFieldOutputRequest, ABQFieldOutputRequests, ABQFields, ABQFilmCondition, ABQFrequencyStep, ABQGasketProperty, ABQGeneralStaticStep, ABQGlobalElementAssignment, ABQGravity, ABQHeatTransferStep, ABQHistoryOutputRequest, ABQHistoryOutputRequests, ABQIAABQBaseMotionVB, ABQIAABQFrequencyLoadingVB, ABQIAABQSteadyStateLinDynStepBasicVB, ABQIAABQSteadyStateLinDynStepModalVB, ABQIAABQSteadyStateLinDynStepSubspaceVB, ABQImageQuery, ABQInitialStep, ABQInitialTemperature, ABQInteraction, ABQInteractions, ABQJob, ABQJobs, ABQLoad, ABQLoads, ABQMassScaling, ABQMassScalings, ABQMechConnBehavior, ABQOutputRequest, ABQOutputRequests, ABQPressure, ABQPretensionProperty, ABQProperties, ABQProperty, ABQRigidBodyConstraint, ABQRigidCoupling, ABQSmoothCoupling, ABQSmoothStepAmplitude, ABQSolutionCase, ABQSolutionCaseImages, ABQSolutionStep, ABQSolutionStepImages, ABQSolutionSteps, ABQSpringConnectionProperty, ABQStep, ABQSteps, ABQSurfaceToSurfaceContact, ABQTabularAmplitude, ABQTemperature, ABQTemperatureBC, ABQTemperatureHistory, ABQThermalConnBehavior
- 枚举: ABQConcForceLoad_Type, ABQDatOutputVarType, ABQEntityType, ABQLocalCsysType, AbqMsFrequencyType, AbqMsTargetMethod, ABQOutputAtSecPts, ABQOutputRequestType, ABQOutputVariableType, ABQRequestedModesOption, ABQRestartOption, ABQRestartReadOption, ABQRestartReadStepSelOption, AdjustMethod_Type, AutoTimeIncrementMethod, ContactStiffness_Type, Distribution_Type, elemBehavEnum, elemIDEnum, FixedTimeIncrementMethod, Formulation_Type, FormulationOption_Type, Incrementation_Type, InitialThickness_Type, Job_Type, MaxStiffness_Type, MemoryUnit_Type, ParallelMethodStd_Type, PositionTolerance_Type, PressureOverclosure_Type, Response_Type, Sliding_Type, SpringDef_Type, SpringDof_Type, SpringType_Type, Stabilization_Type, StabilizationStiffness_Type, TimeSpan_Type

### CAACompositesItf  —  3 项
- 接口类: CompositesMaterial, CompositesServices
- 枚举: CATCompositesTypeEnum

### CAT3DXmlInterfaces  —  3 项
- 接口类: Export3DXmlSettingAtt
- 枚举: Cat3DXmlGeomRepresentationType, Cat3DXmlPPRSaveConfig

### CATAnalysisInterfaces  —  43 项
- 接口类: AnalysisAdaptivityManager, AnalysisCase, AnalysisCases, AnalysisColorMap, AnalysisDocument, AnalysisEntities, AnalysisEntity, AnalysisExport, AnalysisGeneralSettingAtt, AnalysisGlobalSensor, AnalysisImage, AnalysisImages, AnalysisImport, AnalysisLinkedDocuments, AnalysisLocalEntities, AnalysisLocalEntity, AnalysisLocalSensor, AnalysisManager, AnalysisMeshElement, AnalysisMeshLocalSpecification, AnalysisMeshLocalSpecifications, AnalysisMeshManager, AnalysisMeshNode, AnalysisMeshPart, AnalysisMeshParts, AnalysisModel, AnalysisModels, AnalysisOutputEntities, AnalysisPostManager, AnalysisPostProANRSettingAtt, AnalysisPostProSettingAtt, AnalysisReportingSettingAtt, AnalysisSensor, AnalysisSet, AnalysisSets, AnalysisSupports, AnalysisV4Services, BasicComponent, BasicComponents
- 枚举: CATAnalysisSetSearchType, CATAnalysisSetType, CATAxisOrientationType, SPMDistributionMode

### CATArrangementInterfaces  —  28 项
- 接口类: ArrangementArea, ArrangementAreas, ArrangementBoundaries, ArrangementBoundary, ArrangementContour, ArrangementContours, ArrangementItemReservation, ArrangementItemReservations, ArrangementNode, ArrangementNodes, ArrangementPathway, ArrangementPathways, ArrangementProduct, ArrangementRectangle, ArrangementRectangles, ArrangementRun, ArrangementRuns, ArrBendableString, ArrBOMReport, ArrNomenclature, ArrNomenclatures, ArrNomenclatureTree, ArrSystemLineProduct, ArrWorkbench
- 枚举: CATArrangementAreaVisuMode, CATArrangementItemResVisuMode, CATArrangementRouteSection, CATArrangementRouteVisuMode

### CATAssemblyInterfaces  —  16 项
- 接口类: AsmConstraintSettingAtt, AsmGeneralSettingAtt, AssemblyBoolean, AssemblyFeature, AssemblyFeatures, AssemblyHole, AssemblyPocket, AssemblySplit
- 枚举: CatAsmAutoSwitchToDesignMode, CatAsmConstraintCreationMode, CatAsmExtendMoveToFixT, CatAsmPasteComponentMode, CatAsmQuickConstraintMode, CatAsmRedundancyMode, CatAsmUpdateMode, CatAsmUpdateStatusComputeMode

### CATBehaviorInterfaces  —  4 项
- 接口类: Behavior, BehaviorExtension, Behaviors, BehaviorVBScript

### CATDdeSettingsInterfaces  —  15 项
- 接口类: DxfSettingAtt, Ig2SettingAtt
- 枚举: CatDxfExportBlocksEnum, CatDxfExportModeEnum, CatDxfExportSheetsEnum, CatDxfExportVersionEnum, CatDxfImportCreateEndPointsEnum, CatDxfImportDimensionsEnum, CatDxfImportUnitEnum, CatIg2ExportModeEnum, CatIg2ExportSheetsEnum, CatIg2ImportCreateEndPointsEnum, CatIg2ImportDestinationViewEnum, CatIg2ImportDimensionsEnum, CatIg2ImportUnitEnum

### CATFunctSystemItf  —  25 项
- 接口类: FunctActionsGroup, FunctActionsGroups, FunctAssociation, FunctAssociations, FunctFacetManagers, FunctGenScriptMgr, FunctionalAction, FunctionalActions, FunctionalDescription, FunctionalDocument, FunctionalElement, FunctionalFacet, FunctionalFacetMgr, FunctionalObject, FunctionalObjectProxy, FunctionalObjects, FunctionalPosition, FunctionalSystemSettingAtt, FunctionalVariant, FunctionalVariants, FunctMultiRepMgr, FunctNodeGraphLayout, FunctScript, FunctScripts
- 枚举: CATFunctOrientationDirection

### CATGSMIDLItf  —  111 项
- 接口类: HybridShape3DCurveOffset, HybridShapeAffinity, HybridShapeAssemble, HybridShapeAxisLine, HybridShapeAxisToAxis, HybridShapeBlend, HybridShapeBoundary, HybridShapeBump, HybridShapeCircle, HybridShapeCircle2PointsRad, HybridShapeCircle3Points, HybridShapeCircleBitangentPoint, HybridShapeCircleBitangentRadius, HybridShapeCircleCenterAxis, HybridShapeCircleCenterTangent, HybridShapeCircleCtrPt, HybridShapeCircleCtrRad, HybridShapeCircleExplicit, HybridShapeCircleTritangent, HybridShapeCombine, HybridShapeConic, HybridShapeConnect, HybridShapeCorner, HybridShapeCurveExplicit, HybridShapeCurvePar, HybridShapeCurveSmooth, HybridShapeCylinder, HybridShapeDevelop, HybridShapeDirection, HybridShapeExtract, HybridShapeExtractMulti, HybridShapeExtrapol, HybridShapeExtremum, HybridShapeExtremumPolar, HybridShapeExtrude, HybridShapeFactory, HybridShapeFill, HybridShapeFilletBiTangent, HybridShapeFilletTriTangent, HybridShapeHealing, HybridShapeHelix, HybridShapeIntegratedLaw, HybridShapeIntersection, HybridShapeInverse, HybridShapeLawDistProj, HybridShapeLineAngle, HybridShapeLineBisecting, HybridShapeLineBiTangent, HybridShapeLineExplicit, HybridShapeLineNormal, HybridShapeLinePtDir, HybridShapeLinePtPt, HybridShapeLineTangency, HybridShapeLoft, HybridShapeMidSurface, HybridShapeNear, HybridShapeOffset, HybridShapePlane1Curve, HybridShapePlane1Line1Pt, HybridShapePlane2Lines, HybridShapePlane3Points, HybridShapePlaneAngle, HybridShapePlaneBetween, HybridShapePlaneEquation, HybridShapePlaneExplicit, HybridShapePlaneMean, HybridShapePlaneNormal, HybridShapePlaneOffset, HybridShapePlaneOffsetPt, HybridShapePlaneTangent, HybridShapePointBetween, HybridShapePointCenter, HybridShapePointCoord, HybridShapePointExplicit, HybridShapePointOnCurve, HybridShapePointOnPlane, HybridShapePointOnSurface, HybridShapePointTangent, HybridShapePolyline, HybridShapePositionTransfo, HybridShapeProject, HybridShapeReflectLine, HybridShapeRevol, HybridShapeRollingOffset, HybridShapeRotate, HybridShapeScaling, HybridShapeSection, HybridShapeSphere, HybridShapeSpine, HybridShapeSpiral, HybridShapeSpline, HybridShapeSplit, HybridShapeSurfaceExplicit, HybridShapeSweep, HybridShapeSweepCircle, HybridShapeSweepConic, HybridShapeSweepExplicit, HybridShapeSweepLine, HybridShapeSymmetry, HybridShapeThickness, HybridShapeTransfer, HybridShapeTranslate, HybridShapeTrim, HybridShapeUnfold, HybridShapeVolumeExplicit, HybridShapeWrapCurve, HybridShapeWrapSurface, Line, Plane, Point, ShapeDesignWorkbench

### CATIAV4Interfaces  —  9 项
- 接口类: InteropSettingAtt, MigrBatchSettingAtt, SpecV4SettingAtt, V4V5SpaceSettingAtt, V4WritingSettingAtt
- 枚举: CATV4IV4V5SpecDraftMigrationEnum, CATV4IV5V4AssociativityModeEnum, CATV4IV5V4ErrorFeatureCreationEnum, CATV4IV5V4InternalCurveCreationEnum

### CATIdeSettingsInterfaces  —  1 项
- 接口类: IgesSettingAtt

### CATIPDAdapterInterfaces  —  4 项
- 接口类: E5Property, IPDTemplateProperty, MfgHubSettingAtt, MHIRelationManagement

### CATMatInterfaces  —  8 项
- 接口类: AnalysisMaterial, Material, MaterialDocument, MaterialFamilies, MaterialFamily, MaterialManager, Materials, PositionedMaterial

### CATMultiCADInterfaces  —  1 项
- 接口类: MultiCADSettingAtt

### CATOBMInterfaces  —  1 项
- 接口类: BehaviorSettingAtt

### CATPlantShipInterfaces  —  38 项
- 接口类: PspAppFactory, PspApplication, PspAttribute, PspAttributeReport, PspBuildPart, PspClass, PspCntrFlow, PspConnectable, PspConnector, PspFunctional, PspGroup, PspGroupable, PspID, PspLightBend, PspLightConnector, PspLightPart, PspListOfBSTRs, PspListOfDoubles, PspListOfLongs, PspListOfObjects, PspLogicalLine, PspObject, PspPartConnector, PspPhsyicalProduct, PspPhysical, PspPlacePart, PspResource, PspSpatial, PspStretchableData, PspTempListFactory, PspWorkbench
- 枚举: CatPspIDLApplicationID, CatPspIDLAttrDataType, CatPspIDLDomainID, CatPspIDLFlowCapability, CatPspIDLFlowReality, CatPspIDLFunctionStatus, CatPspIDLPartConnectorType

### CATRdgInterfaces  —  1 项
- 接口类: RenderingSettingAtt

### CATReporterInterfaces  —  1 项
- 接口类: RpmReport

### CATRmaInterfaces  —  1 项
- 接口类: RenderingMaterial

### CATRscInterfaces  —  7 项
- 接口类: RenderingEnvironment, RenderingEnvironments, RenderingEnvironmentWall, RenderingLight, RenderingLights, RenderingShooting, RenderingShootings

### CATSchPlatformInterfaces  —  103 项
- 接口类: SchAnnotationBreak, SchApp2DZoneFrom3DZone, SchAppClass, SchAppCntrColor, SchAppCntrData, SchAppCntrDocLink, SchAppCntrFlow, SchAppCntrName, SchAppCntrShow, SchAppCompatible, SchAppComponent, SchAppConnectable, SchAppConnection, SchAppConnector, SchAppDeleteCheck, SchAppDeleteCheck2, SchAppEnvironment, SchAppGapPriority, SchAppGroup, SchAppModelInit, SchAppMultiImage, SchAppMultiImageMaster, SchAppObjectFactory, SchAppObjectFactory2, SchAppReplace, SchAppRoute, SchAppRoute2, SchAppScalingRule, SchAppZone, SchArrowDisplay, SchBaseFactory, SchBoundaryElem, SchCatalogComponent, SchCatalogRoute, SchCntrConnect, SchCntrDocLink, SchCntrGraphic, SchCntrLocation, SchCompatible, SchCompConnector, SchCompFlow, SchCompGraphic, SchCompGroupExt, SchComponent, SchComponent2, SchComponentGroup, SchConnectable, SchDropOffView, SchematicExtension, SchematicRoot, SchFrameInfo, SchGapDisplay, SchGRR, SchGRRCntr, SchGRRComp, SchGRRFactory, SchGRRRoute, SchGRRRoute2, SchGRRRouteAlternate, SchGRRRouteEllipse, SchGRRZone, SchInternalFlow, SchListOfBSTRs, SchListOfDoubles, SchListOfLongs, SchListOfObjects, SchMovable, SchMovable2, SchNetworkAnalysis, SchObsoleteModel, SchPostReplace, SchReplace, SchRoute, SchRouteAlternateGraphic, SchRouteGraphic, SchRouteSymbol, SchSession, SchTempListFactory, SchUpdateInstances, SchWorkbench, SchZone, SchZoneGraphic, SchZoneMembership
- 枚举: CatSchIDLApplicationID, CatSchIDLArrowFrequency, CatSchIDLArrowPosition, CatSchIDLArrowStyle, CatSchIDLCntrFlowCapability, CatSchIDLCntrFlowReality, CatSchIDLCntrSymbolType, CatSchIDLDisplayMode, CatSchIDLExtensionType, CatSchIDLGapPriority, CatSchIDLGapStyle, CatSchIDLGRRRouteReshapeMode, CatSchIDLInternalFlowStatus, CatSchIDLInternalFlowType, CatSchIDLMultiImageStatus, CatSchIDLRouteAlternateGraphicStyle, CatSchIDLRouteCompressMode, CatSchIDLRouteMode, CatSchIDLRouteSymbolUpdateMode, CatSchIDLRouteUnsetGapsMode

### CATSdeSettingInterfaces  —  1 项
- 接口类: StepSettingAtt

### CATSmarTeamIntegInterfaces  —  3 项
- 接口类: StiDBChildren, StiDBItem, StiEngine

### CATSmInterfaces  —  2 项
- 接口类: CatalogSHMObjectSettingAtt, ViewCharacteristicCurvesSettingAtt

### CATStrFunctionalInterfaces  —  36 项
- 接口类: EndCutESSObjectSettingAtt, SddProduct, SfdProduct, SfmConnectionParameters, SfmEndcut, SfmEndcutManager, SfmFactory, SfmFunctionFactory, SfmManager, SfmMember, SfmMember2Points, SfmMemberCurve, SfmMemberPlane2Curves, SfmMemberPointLength, SfmMemberPointUpToLimit, SfmMemberSurfSurf, SfmObject, SfmObjectExt, SfmOpening, SfmOpeningContoursMgr, SfmOperationFactory, SfmPositioningStrategyManager, SfmProfile, SfmReferences, SfmSlot, SfmSlots, SfmSplitPlate, SfmSplitPlates, SfmStandardContourParameters, SfmStandardOpening, SfmStandardPosStrategyParameters, SfmStiffener, SfmStiffenerOnFreeEdge, SfmSuperPlate, SfmWeld, SfmWelds

### CATTPSInterfaces  —  62 项
- 接口类: Annotation, Annotation2, AnnotationFactory, AnnotationFactory2, Annotations, AnnotationSet, AnnotationSets, AnnotationSetTmpNOAIsolating, AnnotationSetTransformIntoAssemblySet, AssemblyAnnotationSets, AssociatedRefFrame, Capture, CaptureFactory, Captures, CompositeTolerance, ControledRadius, CoordDim, DatumSimple, DatumTarget, DefaultAnnotation, Dimension3D, DimensionLimit, DimensionPattern, DMUTolSettingAtt, EnvelopCondition, FlagNote, FreeState, FTAInfraSettingAtt, FTASettingAtt, MaterialCondition, MedianFeature, Noa, NonSemanticDatum, NonSemanticDatumTarget, NonSemanticDimension, NonSemanticGDT, NumericalDisplayFormat, ParticularTolElem, ProjectedToleranceZone, ReferenceFrame, Roughness, SemanticGDT, SemanticGDTCommonZone, SemanticGDTFrameExtension, SemanticGDTNxDisplay, ShiftedProfileTolerance, TangentPlane, Text, TolerancePerUnitBasisRestrictiveValue, ToleranceUnitBasisValue, ToleranceZone, TPSParallelOnScreen, TPSView, TPSViewFactory, TPSViews, UserSurface, UserSurfaces, Weld
- 枚举: CatAnnotationSetType, CATFTADimConfigureSnapping, CATFTADimCreateOn, CATFTALeaderAssociativity

### CDMAInteroperability  —  1 项
- 接口类: CDMASettingAtt

### ComponentsCatalogsInterfaces  —  1 项
- 接口类: CatalogDocument

### DMAPSInterfaces  —  13 项
- 接口类: Activities, Activity, Item, Items, LibTabSettingAtt, Outputs, ProcessDocument, Resource, ResourceCollection, Resources, TreeTabSettingAtt, VerifTabSettingAtt
- 枚举: ItemAssignmentType

### DNBAsyActivityInterfaces  —  1 项
- 接口类: AsySimActivity

### DNBD5IInterfaces  —  2 项
- 接口类: ImportD5SettingAtt
- 枚举: FrameVisibility

### DNBDeviceActivityInterfaces  —  2 项
- 接口类: MoveHomeAct, MoveJointsAct

### DNBDeviceInterfaces  —  7 项
- 接口类: BasicDevice, D5Device, DevAnalysisSettingAtt, DeviceJointRelations, DeviceSim, DOFState, HomePosition

### DNBDpmInterfaces  —  3 项
- 接口类: MfgAssembly, MfgAssemblyFactory
- 枚举: DNBIAMfgAssemblyType

### DNBEHMInterfaces  —  2 项
- 接口类: EHMInsertionActPlugMapViewData, PlugMapViewSettingAtt

### DNBEHSInterfaces  —  1 项
- 接口类: EHSUpdateSmoothnessFactor

### DNBEKPInterfaces  —  1 项
- 接口类: EKPServices

### DNBFastenerInterfaces  —  11 项
- 接口类: CurveFastener, DNBFastenerItemServices, DNBFastenerManagement, DNBFastenerNewMfgPosServices, Fastener, FastenerGroup, FastenerSet, FastenerWorkBench, PointFastener
- 枚举: DNBAssignStatus, DNBPPRRemoveStatus

### DNBGraphEditor  —  1 项
- 接口类: PertNode

### DNBHumanModelingInterfaces  —  22 项
- 接口类: SWKAnthro, SWKAnthroVariable, SWKBody, SWKBodyElement, SWKCenterOfGravity, SWKDOF, SWKErgo, SWKErgoCarry, SWKErgoLiftLower, SWKErgoPushPull, SWKErgoRULA, SWKIKConstraint, SWKIKManager, SWKLineOfSight, SWKLineOfSightNode, SWKManikin, SWKManikinPart, SWKNode, SWKSegment, SWKSegmentNode, SWKVision
- 枚举: SWKPostureSpec

### DNBHumanSimInterfaces  —  29 项
- 接口类: AutoWalkActivity, CollisionFreeWalk, HtsCCPSettingAtt, HtsGeneralSettingAtt, HtsJointSpeedSettingsAtt, HtsTaskDisplaySettingAtt, HumanActivityGroup, HumanActivityGroupFactory, HumanActsFactory, HumanCallTask, HumanProgram, HumanTask, HumanTaskList, MoveToPostureActivity, PickActivity, PlaceActivity, WalkActivity, WorkerActivity
- 枚举: HTSActivityGroupMotionBasis, HTSBodyPoseOptions, HTSEndEffector, HTSHand, HTSManikinReferential, HTSMotionBasis, HTSPickType, HTSSearchIntensity, HTSStrideOptions, HTSSwingOptions, HTSWalkMotionBasis

### DNBIgpArcCommands  —  4 项
- 接口类: AMPPath, AMPTag, ARCTag, ARCTagGroup

### DNBIgpOlpUI  —  2 项
- 接口类: IgpOlpSettingAtt, OLPTranslator

### DNBIgpSetupInterfaces  —  20 项
- 接口类: CallRobotTaskActivity, DeviceTask, DeviceTaskFactory, GenericAction, GenericActionFactory, MountActivity, MountManager, MoveActionActivity, Operation, OperationProfile, RobotMotion, RobotTask, RobotTaskCloneFactory, RobotTaskFactory, Tag, TagFactory, TagGroup, TagGroupFactory, TCPTraceActivity, UnmountActivity

### DNBManufacturingLayoutItf  —  3 项
- 接口类: AttachmentCont, DNBAttachment, DNBAttachmentFactory

### DNBMHIInterfaces  —  3 项
- 接口类: MHILoadParameters, MHIOpenAccess, MHISaveAccess

### DNBReportingInterfaces  —  1 项
- 接口类: FASReportingSettingAtt

### DNBResourceProgramInterfaces  —  3 项
- 接口类: ActiveTask, ResourceProgramManager, Task

### DNBRobotInterfaces  —  21 项
- 接口类: AuxDevicesMgt, CalibOffsets, GenericAccuracyProfile, GenericMotionProfile, GenericObjFrameProfile, GenericToolProfile, ParameterProfiles, ParameterProfilesFactory, RobAnalysisHeartBeatUsageSettingAtt, RobAnalysisSettingAtt, RobControllerFactory, RobGenericController, RRSSettingAtt, TCPTrace, TCPTraceManager, TCPTraceManagerGraphics
- 枚举: AccuracyType, DNBAuxilliaryDeviceType, DNBTCPTraceLegends, DNBTCPTraceReps, MotionBasis

### DNBSimActivityInterfaces  —  3 项
- 接口类: DelayAct, GrabAct, ReleaseAct

### DNBSimulationInterfaces  —  11 项
- 接口类: AnalysisSettingAtt, SimTraceSettingAtt, SimulationInitState, SimulationSettingAtt
- 枚举: DNBActBehaviorType, DNBAnalysisLevel, DNBHlnkBehaviorType, DNBSimGraphUpdateMode, DNBSimInitStateAttr, DNBSimNavigationMode, DNBVisualizationMode

### DNBSORInterfaces  —  1 项
- 接口类: OrderGenerator

### DNBStateInterfaces  —  3 项
- 接口类: DNB3DState, DNB3DStateManagement, DNB3DStates

### DNBWorkInterfaces  —  6 项
- 接口类: WIBuyOff, WIChangeNotification, WIDataCollection, WIText, WITextAccessEI, WorkGeneralSettingAtt

### Drafting2DLInterfaces  —  17 项
- 接口类: Layout2DFactory, Layout2DRoot, Layout2DSettingAtt, Layout2DSheet, Layout2DSheets, Layout2DView, Layout2DViews
- 枚举: CatClippingFrameReframeOnMode, CatDedicatedFilterType, CatInsureViewNamesUniquenessScope, CatView2DModeVisu, CatViewBackgroundMode, CatViewFilterCreationMode, CatViewSide, CatViewType, CatVisuBackgroundMode, CatVisuIn3DMode

### DraftingInterfaces  —  86 项
- 接口类: DraftingSettingAtt, DrawingArrow, DrawingArrows, DrawingComponent, DrawingComponents, DrawingCoordDim, DrawingCoordDims, DrawingDimension, DrawingDimensions, DrawingDimExtLine, DrawingDimLine, DrawingDimValue, DrawingDocument, DrawingGDT, DrawingGDTs, DrawingLeader, DrawingLeaders, DrawingPageSetup, DrawingPicture, DrawingPictures, DrawingRoot, DrawingSheet, DrawingSheets, DrawingTable, DrawingTables, DrawingText, DrawingTextProperties, DrawingTextRange, DrawingTexts, DrawingThread, DrawingThreads, DrawingView, DrawingViewGenerativeBehavior, DrawingViewGenerativeLinks, DrawingViews, DrawingWelding, DrawingWeldings, PrintArea
- 枚举: Cat3DColorInheritanceMode, CatBlankingMode, CatDftWeldFinishSymbol, CatDftWeldingTail, CatDimAnalyse, CatDimDualDisplay, CatDimFake, CatDimFrame, CatDimFramedElement, CatDimFramedGroup, CatDimLineGraphRep, CatDimLineRep, CatDimMode, CatDimOrientation, CatDimReference, CatDimScore, CatDimSymbols, CatDimType, CatDrawingStandard, CatDrawingViewType, CatDrwNewSheetFrom, CatFilletRepresentation, CatHiddenLineMode, CatImageViewMode, CatJustification, CatPictureFormat, CatPointsProjectionMode, CatProjViewType, CatRepresentationMode, CatSheetGenViewsPosMode, CatSheetProjectionMethod, CatSymbolType, CatTableBorderType, CatTableComputeMode, CatTableInvertMode, CatTablePosition, CatTextAnchorPosition, CatTextFlipMode, CatTextFrameType, CatTextProperty, CatThreadLinkedTo, CatThreadType, CatWeldAdditionalSymbol, CatWelding, CatWeldingField, CatWeldingSide, CatWeldingSymbol, RasterLevelOfDetail

### ElecSchematicItf  —  2 项
- 接口类: ElecSchematicObject, ElecSchWire

### ENOCD5Interfaces  —  17 项
- 接口类: CD5Engine, CD5EngineV6R2014x, CD5EngineV6R2015, CD5ID, CD5IDs, CD5Properties, CD5Property, CD5SaveItem, CD5SaveItems, CD5SaveOperation, CD5Structure, CD5Template, CD5Templates, CD5TemplateType, CD5TemplateTypes
- 枚举: CD5SaveItem_Status, CD5SaveOperation_Scope

### FittingInterfaces  —  19 项
- 接口类: FittingSettingAtt, ManipSettingAtt, Sampled, Sampleds, SampledsNode, Shot, Shots, Shuttle, Shuttles, Track, Tracks
- 枚举: CATFittingShuttleVector, CATManipAutoInsertMode, CATManipClashMode, CatSampledAnalysisMode, CatSampledSplitType, CatShuttleMoveMode, CatShuttleVector, DMUTrackMoveMode

### GenKnowledgeInterfaces  —  18 项
- 接口类: ExpertCheck, ExpertCheckRuntime, ExpertReportObject, ExpertReportObjects, ExpertRule, ExpertRuleBase, ExpertRuleBaseComponentRuntime, ExpertRuleBaseComponentRuntimes, ExpertRuleBaseRuntime, ExpertRuleRuntime, ExpertRuleSet, ExpertRuleSetRuntime, KWECorrectFunction
- 枚举: CatDescriptionLengthType, CatOutPutFormatType, CatShowResultType, CatSolveType, CatVisualizationType

### index  —  0 项

### InfInterfaces  —  90 项
- 接口类: Application, Camera, Camera2D, Camera3D, Cameras, CGRAdhesionSettingAtt, Document, DocumentationSettingAtt, Documents, DraftingPageSetup, File, FileComponent, Files, FileSystem, Folder, Folders, GeneralSessionSettingAtt, LightSource, LightSources, MacrosSettingAtt, Move, PageSetup, Position, Printer, Printers, PrintersSettingAtt, Reference, References, SearchSettingAtt, SelectedElement, Selection, SelectionSets, SendToService, SettingControllers, SpecsAndGeomWindow, SpecsViewer, SystemConfiguration, TextStream, TreeVizManipSettingAtt, Viewer, Viewer2D, Viewer3D, Viewers, Viewpoint2D, Viewpoint3D, VisPropertySet, VisualizationSettingAtt, VrmlSettingAtt, Window, Windows, Workbench
- 枚举: CatArrangeStyle, CATBackFaceCullingMode, CatBannerPosition, CatCameraType, CatCaptureFormat, CatClippingMode, CATDocContextualPriority, CatFileSelectionMode, CATFullSceneAntiAliasingMode, CATGenConferencing, CATGenDataSave, CATGenUIStyle, CatImageRotation, CatLightingMode, CATMultiSelectionMode, CatNavigationStyle, CatPaperOrientation, CatPaperSize, CatPrintColor, CatPrinterDirState, CatPrintLineCap, CatPrintLineSpecification, CatPrintQuality, CatPrintRenderingMode, CatProjectionMode, CatRenderingMode, CATSearchContextScope, CATSelectionFilter, CatSpecsAndGeomWindowLayout, CatSpecsLayout, CatTreeOrientationEnum, CatTreeSizeTypeEnum, CatTreeTypeEnum, CatVisLayerType, CatVisPropertyPick, CatVisPropertyShow, CatVisPropertyStatus, CatVisPropertyType, CatWindowState

### KinematicsInterfaces  —  9 项
- 接口类: Dressup, Dressups, Joint, Joints, KinematicsWorkbench, Mechanism, MechanismCommand, MechanismCommands, Mechanisms

### KnowledgeInterfaces  —  42 项
- 接口类: Angle, BoolParam, Check, ConstraintSatisfaction, DesignTable, Dimension, EnumParam, FeatureGenerator, Formula, FreeParameter, FreeParameters, IntParam, KnowledgeActivateObject, KnowledgeObject, KnowledgeSheetSettingAtt, LanguageSheetSettingAtt, Law, Length, List, ListParameter, Loop, Optimization, OptimizationConstraint, OptimizationConstraints, Optimizations, Parameter, Parameters, ParameterSet, ParameterSets, RealParam, Relation, Relations, ReportGenerationSheetSettingAtt, Rule, SetOfEquation, StrParam, ToleranceSheetSettingAtt, Unit, Units, UnitsSheetSettingAtt
- 枚举: CatAlgorithmType, CatOptimizationType

### ManufacturingInterfaces  —  48 项
- 接口类: MachiningProcess, ManufacturingActivity, ManufacturingActivitySyntax, ManufacturingActivitySyntax2, ManufacturingActivityToolPath, ManufacturingAPTGenerator, ManufacturingComputePMAParameters, ManufacturingCopyTransformation, ManufacturingFactories, ManufacturingFeature, ManufacturingFeatureFactory, ManufacturingFeatures, ManufacturingGeneratorData, ManufacturingHole, ManufacturingInsert, ManufacturingMachinableArea, ManufacturingMachinableAreaMngt, ManufacturingMachinableFeature, ManufacturingMachinableGeometry, ManufacturingMachine, ManufacturingMachiningAxis, ManufacturingOperation, ManufacturingOutput, ManufacturingOutputGenerator, ManufacturingParameter, ManufacturingPattern, ManufacturingPattern2, ManufacturingPrecedence, ManufacturingPrecedences, ManufacturingProcess, ManufacturingProgram, ManufacturingProgram2, ManufacturingProgram3, ManufacturingResourceFactory, ManufacturingSetup, ManufacturingSetup2, ManufacturingSetup3, ManufacturingTool, ManufacturingToolAssembly, ManufacturingToolAssembly2, ManufacturingToolCorrector, ManufacturingToolMotion, ManufacturingUserRepresentation, ManufacturingView, MfgActivities, MfgActivityStrategyParameters, MfgToolMotions
- 枚举: CatManufacturingPrecedenceType

### MecModInterfaces  —  59 项
- 接口类: AxisSystem, AxisSystems, BiDimFeatEdge, Bodies, Body, Boundary, Constraint, Constraints, CylindricalFace, Edge, Face, Factory, FixTogether, FixTogethers, GeometricElements, HybridBodies, HybridBody, HybridShape, HybridShapeInstance, HybridShapes, InstanceFactory, MonoDimFeatEdge, NotWireBoundaryMonoDimFeatVertex, OrderedGeometricalSet, OrderedGeometricalSets, OriginElements, Part, PartDocument, PartInfrastructureSettingAtt, PartServices, PlanarFace, RectilinearBiDimFeatEdge, RectilinearMonoDimFeatEdge, RectilinearTriDimFeatEdge, Shape, ShapeInstance, Shapes, Sketches, Solid, TriDimFeatEdge, TriDimFeatVertexOrBiDimFeatVertex, Vertex, ZeroDimFeatVertexOrWireBoundaryMonoDimFeatVertex
- 枚举: CATAxisSystemAxisType, CATAxisSystemMainType, CATAxisSystemOriginType, CatConstraintAngleSector, CatConstraintDistConfig, CatConstraintDistDirection, CatConstraintMode, CatConstraintOrientation, CatConstraintRefAxis, CatConstraintRefType, CatConstraintSide, CatConstraintStatus, CatConstraintType, CatPartElementsNamingMode, CatPartSurfaceElementsLocation, CatPartUpdateMode

### NavigatorInterfaces  —  22 项
- 接口类: AnnotatedView, AnnotatedViews, DMUDataFlow, DMUReview, DMUReviews, Group, Groups, Hyperlink, Hyperlinks, Marker2D, Marker2Ds, Marker3D, Marker3Ds, MarkerSettingAtt, N4DNavigatorSettingAtt, NavigatorWorkbench
- 枚举: CatAnnotatedViewBehavior, CatDMUGroupPreviewHiddenObjectsDisplayMode, CatMarker2DType, CatMarker3DType, CatMarkerTextOrientation, CatSacSettingsEnum

### OSMInterfaces  —  7 项
- 接口类: ProductScene, ProductScenes, Scene, SceneProductData, Scenes, SceneWorkbench
- 枚举: CatSceneType

### PartInterfaces  —  100 项
- 接口类: Add, Affinity, AngularRepartition, Assemble, AutoDraft, AutoFillet, AxisToAxis, BooleanShape, Chamfer, CircPattern, CloseSurface, ConstRadEdgeFillet, Defeaturing, DefeaturingFilletFilter, DefeaturingFilter, DefeaturingFilters, DefeaturingFilterWithRange, DefeaturingHoleFilter, Draft, DraftDomain, DraftDomains, DressUpShape, EdgeFillet, FaceFillet, Fillet, Groove, Hole, Intersect, Limit, LinearRepartition, Loft, Mirror, MultiHole, MultiPad, Pad, Pattern, Pocket, Prism, RectPattern, Remove, RemoveFace, Repartition, ReplaceFace, Revolution, Rib, Rotate, Scaling, Scaling2, SewSurface, Shaft, ShapeFactory, Shell, SketchBasedShape, Slot, SolidCombine, Split, Stiffener, SurfaceBasedShape, Sweep, Symmetry, Thickness, ThickSurface, Thread, TransformationShape, Translate, Trim, TritangentFillet, UserPattern, UserRepartition, VarRadEdgeFillet
- 枚举: CatCDHoleMode, CatChamferMode, CatChamferOrientation, CatChamferPropagation, CatCircularPatternParameters, CatCSHoleMode, CatDraftMode, CatDraftMultiselectionMode, CatDraftNeutralPropagationMode, CatFilletBitangencyType, CatFilletBoundaryRelimitation, CatFilletEdgePropagation, CatFilletTrimSupport, CatFilletVariation, CatHoleAnchorMode, CatHoleBottomType, CatHoleThreadingMode, CatHoleThreadSide, CatHoleThreadStandard, CatHoleType, CatLimitMode, CatMergeMode, CatPrismExtrusionDirection, CatPrismOrientation, CatRectangularPatternParameters, CatSewingIntersectionMode, CatSplitSide, CatThreadPolarity, CatThreadSide, CatThreadStandard

### PCBoardBase  —  7 项
- 接口类: PCBArea, PCBBoard, PCBComponent, PCBHoleAndPattern, PCBObject, PCBWorkbench
- 枚举: CatElectronicType

### PPRInterfaces  —  3 项
- 接口类: PPRActivity, PPRDocument, PPRProducts

### PrismaticMachiningInterfaces  —  1 项
- 接口类: ManufacturingPrismaticMachiningArea

### ProductStructureInterfaces  —  11 项
- 接口类: Analyze, AssemblyConvertor, Product, ProductDocument, Products, Publication, Publications
- 枚举: CatFileType, CatProductSource, CatRepType, CatWorkModeType

### SimulationInterfaces  —  1 项
- 接口类: Replay

### SketcherInterfaces  —  15 项
- 接口类: Axis2D, Circle2D, ControlPoint2D, Curve2D, Ellipse2D, Factory2D, GeometricElement, Geometry2D, Hyperbola2D, Line2D, Parabola2D, Point2D, Sketch, Spline2D
- 枚举: CatGeometricType

### SMTInterfaces  —  19 项
- 接口类: DMOOffset, DMOOffsets, DMOThickness, DMOThicknesses, FreeSpace, FreeSpaces, Merges, OptimizerWorkBench, PartComp, PartComps, Silhouette, Silhouettes, Simplifications, SweptVolume, SweptVolumes, ThreeDCuts, VibrationVolumes, Wrapping, Wrappings

### SpaceAnalysisInterfaces  —  34 项
- 接口类: Clash, Clashes, ClashResult, ClashResults, Conflict, Conflicts, Distance, Distances, Inertia, Inertias, Measurable, MeasureSettingAtt, Section, SectioningSettingAtt, Sections, SPAWorkbench
- 枚举: CatClashComputationType, CatClashExportType, CatClashImportType, CatClashInterferenceType, CatConflictComparison, CatConflictStatus, CatConflictType, CatDistanceComputationType, CatDistanceMeasureType, CatGridPositionMode, CatMeasurableName, CatSectionBehavior, CatSectionClippingMode, CatSectionGridStyle, CatSectionPlaneNormal, CatSectionPlaneOrigin, CatSectionType, CatSecWindowOpenMode

### StructureInterfaces  —  33 项
- 接口类: ColorESSObjectSettingAtt, ColorSTDObjectSettingAtt, MaterialESSObjectSettingAtt, PathESSRessourcesSettingAtt, PPGExecLogSettingAtt, StrAnchorPoint, StrAnchorPoints, StrComputeServices, StrCutback, StrCutoutFeature, StrFeatureFactory, StrFoundation, StrFoundations, StrMember, StrMemberExtremity, StrMembers, StrNibblingFeature, StrObject, StrObjectExt, StrObjectFactory, StrPlate, StrPlates, StrSection, StrWorkbench, TypeESSObjectSettingAtt
- 枚举: CatStrCreationMode, CatStrCutbackType, CatStrLinkMode, CatStrMaterialOrientation, CatStrMemberExtremity, CatStrPlacementPoint, CatStrPlaneMode, CATStrSectionProperties

### SurfaceMachiningInterfaces  —  2 项
- 接口类: ManufacturingSurfaceGeomArea, ManufacturingSurfaceMachiningArea

### System  —  27 项
- 接口类: AccesslogStatisticsSettingAtt, AnyObject, CacheSettingAtt, CATBaseDispatch, CATBaseUnknown, Collection, CommandStatisticsSettingAtt, DisconnectionSettingAtt, DLNameSettingAtt, DynLicenseSettingAtt, ErrorlogStatisticsSettingAtt, FileAccessStatisticsSettingAtt, GeneralStatisticsSettingAtt, GlobalStatisticsSettingAtt, IDispatch, IUnknown, LicenseSettingAtt, MemoryWarningSettingAtt, PCSStatisticsSettingAtt, ServerStatisticsSettingAtt, SessionStatisticsSettingAtt, SettingController, SettingRepository, SystemService, WorkbenchStatisticsSettingAtt
- 枚举: CATScriptLanguage, CatScriptLibraryType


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

