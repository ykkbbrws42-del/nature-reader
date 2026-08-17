# Fe-N₄-C₆O₂ / PMS 论文分层精读

## 第一部分：一页速读

### 1. 一句话说明论文解决了什么问题

论文试图解决 Fe-N₄ 单原子催化剂活化过一硫酸盐（PMS）时长期存在的“活性增强往往伴随 Fe-N₄ 对称性破坏和 Fe 流失”问题，并提出用第二配位壳层 O 掺杂将电子调控与第一配位壳层结构稳定解耦。[p.1, S002–S003]

### 2. 核心假设、核心创新和最终结论

- **核心假设：** O 不必直接取代第一配位壳层 N；若在第二配位壳层取代 C，仍可通过长程 d-p 相互作用降低 Fe 中心电子密度、改变局域电场和配位场，同时保留 Fe-N₄ 骨架。[p.2, S009]
- **核心创新：** 用预配位策略分别制备第一壳层 O 掺杂 Fe-N₂O₂-C₁₀、第二壳层 O 掺杂 Fe-N₄-C₆O₂ 和未掺 O 的 Fe-N₄-C₁₀，使“掺杂元素相同、壳层位置不同”的比较成为可能。[p.2, S011；Fig. 1]
- **最终结论：** 第二壳层 O 掺杂强化 Fe-N 键并提高 Fe(IV)=O 对电子丰富污染物的本征反应性，使 Fe-N₄-C₆O₂ 同时获得较高表观活性和长期稳定性。[p.9, S035–S036；Figs. 4–6]

### 3. 最重要的三项定量结果

1. **BPA 动力学：** 在 `[Fe-N₄-C₆O₂] = 0.1 g L⁻¹`、`[BPA] = 50 μM`、`[PMS]₀ = 400 μM`、`25 °C`、`pH = 7` 下，BPA 在 30 s 内完全去除，拟一级速率常数 `k = 13.299 min⁻¹`。[p.5, S022；Fig. 4a]
2. **稳定性：** 连续处理 120 h 后 Fe 浸出率为 `8.0%`，低于 Fe-N₂O₂-C₁₀ 的 `67.4%` 和 Fe-N₄-C₁₀ 的 `30.5%`；240 h 后反应活性未下降。补充材料还报告 500 h 后结构几乎不变。[p.6, S026；Fig. 4c,e]
3. **Fe(IV)=O 本征反应性：** Fe-N₄-C₆O₂/PMS 中 Fe(IV)=O 与 BPA 的二级反应速率常数为 `4.6 × 10⁴ M⁻¹ s⁻¹`，是 Fe-N₄-C₁₀/PMS 的 `41.6` 倍；Fe(IV)=O 对 BPA 去除的贡献升至 `82.74%`。[p.8, S031；Fig. 5d,e]

### 4. 相比已有方法真正新增了什么

已有策略通常把 N 从第一配位壳层替换掉，用更强局域电场换取更快 PMS 活化；代价是破坏 M-N₄ 对称性并加速脱金属。本文真正新增的是：

1. **空间位置可控的同元素对照：** 把 O 放在第一壳层和第二壳层分别比较，而不是只比较“掺 O/不掺 O”。[p.2, S010–S011]
2. **把位点活性与材料表观活性拆开：** 第一壳层 O 掺杂的单 Fe 位点 TOF 更高，但 Fe 负载仅 `0.196 wt%`，为第二壳层样品 `2.63 wt%` 的 `7.5%`；因此其整体表观活性反而较低。[p.6, S024]
3. **把稳定性与反应性放进同一电子结构框架：** 降低 Fe 电子密度被用来解释 Fe-N 键增强；弱化配位场和降低 Fe=O σ* 能级则解释 Fe(IV)=O 反应性增强。[p.4, S019；p.8–9, S032–S034]

### 5. “直接证明—作者推断—尚未验证”分层

| 层级 | 内容 | 依据 |
|---|---|---|
| 作者直接证明 | Fe 以单原子形式分散；没有可辨识 Fe/铁氧化物晶相 | PXRD、AC-HAADF-STEM [p.2–3, S012；Fig. 1] |
| 作者直接证明 | 三种位点的 Fe 配位数约为 4；Fe-N₄-C₆O₂ 出现 1.91 和 2.09 Å 两组 Fe-N 键长 | EXAFS 拟合 [p.3–4, S014；Fig. 2] |
| 作者直接证明 | 120 h Fe 浸出率与 240 h 连续运行表现 | 连续流与 ICP 类浸出测量 [p.6, S026；Fig. 4] |
| 作者直接证明 | PMSO 抑制、EPR、竞争动力学测得的 ROS 稳态浓度和表观贡献 | [p.7–8, S029–S031；Fig. 5] |
| 作者推断 | 第二壳层恰有两个 O 且位于特定 C 位点 | EXAFS、穆斯堡尔谱、模型稳定性与计算共同支持，但不是直接原子分辨化学成像 [p.3–4, S014–S018] |
| 作者推断 | Fe 电子密度降低是 Fe-N 键增强和低浸出的主要原因 | NPA/PDOS、BOMD 与实验相关性支持，因果仍依赖模型 [p.4, S019；p.7, S028] |
| 作者推断 | Fe(IV)=O 是主导 BPA 去除的活性物种 | 多种间接探针与动力学分配支持，但没有原位直接观察完整反应周转 [p.7–8, S029–S031] |
| 尚未验证 | 大规模制备时能否保持第二壳层 O 的位置与 Fe 单原子负载一致性 | 正文未给出放大实验 |
| 尚未验证 | 真实长期水处理中的天然有机质、无机垢和微生物膜对 500 h 以上寿命的影响 | 正文主要使用模型水体和常见水基质 |
| 尚未验证 | 失活后再生、材料全生命周期、O 位点长期迁移及转化产物毒性 | 正文未系统评估 |

---

## 第二部分：论证地图

| 论证环节 | 作者结论 | 关键证据 | 证据定位 | 强度 |
|---|---|---|---|---|
| 研究背景 | M-N₄ SAC 可活化 PMS，但 PMS 的 O-H/O-O 键难断裂 | 文献背景与已知反应路径 | [p.1, S004–S005] | 背景共识 |
| 现有缺口 | 第一壳层异原子替换增强活性，却破坏对称性并加速脱金属 | 既有 Fe-S₁N₃-C、FeN₂O₂ 循环稳定性案例 | [p.1–2, S006–S007] | 文献支持 |
| 设计策略 | 第二壳层 O 可长程调电子而不替换 Fe-N₄ 的 N | 电负性与 d-p 相互作用假设；预配位合成 | [p.2, S009–S011；Fig. 1a] | 可检验假设 |
| 结构证据 | 成功构建单原子 Fe-N₄-C₆O₂，O 位于外层配位环境 | PXRD、HAADF-STEM、XANES、EXAFS、穆斯堡尔谱、模型 | [p.2–4, S012–S018；Figs. 1–2] | 多手段一致，但位置仍有模型依赖 |
| 电子结构证据 | 第二壳层 O 降低 Fe 电子密度、改变 d 带与配位场 | NPA、PDOS、EPR/Mössbauer、计算 | [p.4, S019；Fig. 2h,i] | 实验+计算关联 |
| 活性证据 | Fe-N₄-C₆O₂/PMS 具有最高表观 BPA 去除性能 | `k = 13.299 min⁻¹`；多污染物与水基质测试 | [p.5, S022–S023；Fig. 4a,b] | 直接性能证据 |
| 机理证据 | Fe(IV)=O 是 Fe-N₄-C₆O₂/PMS 的主要氧化贡献者 | 猝灭、PMSO、EPR、排除 ¹O₂、竞争动力学 | [p.7–8, S029–S031；Fig. 5a–e] | 多种间接证据交叉支持 |
| 轨道机理 | 弱配位场降低 Fe=O σ* 能级，促进对 BPA 的亲电 σ 进攻 | DFT 轨道能级和动力学常数 | [p.8–9, S032–S034；Fig. 5f] | 计算解释实验趋势 |
| 稳定性证据 | 第二壳层 O 抑制 Fe 浸出并增强 Fe-N 动态稳定性 | 120/240 h 连续流、极端 pH 浸出、BOMD/RDF | [p.6–7, S026–S028；Fig. 4c–h] | 较强，但长期结构证据部分在补充材料 |
| 最终结论 | 第二壳层工程可缓解 SAC 的活性-稳定性权衡 | 上述结构、活性、机理与稳定性证据汇合 | [p.9, S035–S036；Figs. 1–6] | 对该材料体系成立；普适性待验证 |

---

## 第三部分：关键图精读

### 图 1：合成与“单原子”身份

- **试图证明什么：** 预配位路线能得到多孔、无可见 Fe 晶相且 Fe 原子分散的 Fe-N₄-C₆O₂。
- **横纵轴、对照和变量：** Fig. 1c 为 PXRD，横轴 `2θ (°)`、纵轴为强度；比较 N/O-C、Fe-N₄-C₆O₂、Fe-N₂O₂-C₁₀、Fe-N₄-C₁₀ 和 Fe NPs/NC。其他面板是合成流程、TEM、HAADF-STEM 和粒径分布。
- **最关键数据：** PXRD 仅见约 `25°` 的碳载体 `(002)` 宽峰；HAADF-STEM 显示约 `1.002 ± 0.173 Å` 的孤立亮点。[p.2–3, S012]
- **如何支持结论：** 共同排除大量晶态 Fe/铁氧化物，并支持 Fe 的原子级分散。
- **替代解释/不足：** PXRD 对低含量、极小团簇不敏感；少量 HAADF 视野不能证明整批样品完全均一。需要 EXAFS 和统计性显微表征共同约束。

### 图 2：第二壳层 O 与电子结构

- **试图证明什么：** 三种 Fe-SAC 的第一配位壳层不同，并证明 Fe-N₄-C₆O₂ 保留 Fe-N₄ 主骨架但受第二壳层 O 调控。
- **横纵轴、对照和变量：** XANES 横轴为能量、纵轴为归一化吸收；EXAFS 横轴为径向距离 `R (Å)`、纵轴为傅里叶变换幅值；WT-EXAFS 同时比较 `R` 和 `k`；穆斯堡尔谱横轴为速度；PDOS 横轴为能量。
- **最关键数据：** Fe-N₄-C₆O₂ 仅需 Fe-N 散射路径、配位数约 4，并出现 `1.91 Å` 和 `2.09 Å` 两组 Fe-N 键；Fe-N₄-C₁₀ 只有约 `1.97 Å` 一组键长。[p.3–4, S014]
- **如何支持结论：** 说明 O 未像 Fe-N₂O₂-C₁₀ 那样直接形成 Fe-O 第一壳层路径，却使 Fe-N 键不等价，符合第二壳层扰动。
- **替代解释/不足：** EXAFS 是平均结构；“恰为 C₆O₂ 构型”的唯一性受拟合模型约束。其他外层 O/缺陷分布也可能给出相似平均信号。

### 图 3：PMS 活化与 Fe(IV)=O 生成

- **试图证明什么：** 不同壳层 O 掺杂如何改变 PMS 吸附、O-O 键断裂和 Fe(IV)=O 形成路径。
- **横纵轴、对照和变量：** 自由能图横轴为反应坐标，纵轴为自由能 `eV`；比较 Fe-N₂O₂-C₁₀、Fe-N₄-C₆O₂、Fe-N₄-C₁₀；变量包括 PMS 吸附构型和反应中间体。
- **最关键数据：** Fe(IV)=O 形成自由能分别为 `−2.94 eV`、`−2.31 eV`、`−1.57 eV`，均比自由基形成更有利。[p.5, S021]
- **如何支持结论：** 计算预言三种位点更倾向生成 Fe(IV)=O，且 O 掺杂提高 PMS 活化热力学驱动力。
- **替代解释/不足：** 静态 DFT 自由能依赖位点模型、溶剂和覆盖度；实际反应速率还受传质、竞争吸附与动态重构影响。图 3 不能单独证明 Fe(IV)=O 的实验存在。

### 图 4：表观活性与稳定性

- **试图证明什么：** Fe-N₄-C₆O₂ 在整体材料尺度上兼顾快速 BPA 去除和长期稳定性。
- **横纵轴、对照和变量：** Fig. 4a 横轴为时间、纵轴为 `C/C₀`，插图为 `k (min⁻¹)`；Fig. 4b 比较归一化动力学；Fig. 4c 为连续运行时间与去除效率；Fig. 4e/f 比较 Fe 浸出率；g/h 为 RDF 和 BOMD 快照。
- **最关键数据：** `k = 13.299 min⁻¹`；120 h 后 Fe 浸出仅 `8.0%`；240 h 活性不下降。[p.5–6, S022, S026]
- **如何支持结论：** 动力学、连续流和浸出测试把“活性”和“耐久性”放在同一对照体系中，直接支持平衡改善。
- **替代解释/不足：** 图 4a 误差条仅来自两次重复，统计力度弱；第一壳层样品 Fe 含量仅 `0.196 wt%`，第二壳层样品为 `2.63 wt%`，表观速率不能直接等同于单个位点本征活性。[p.6, S024]

### 图 5：主导活性物种与本征反应性

- **试图证明什么：** Fe-N₄-C₆O₂/PMS 中 Fe(IV)=O 占主导，并解释其为何比未掺 O 位点生成的 Fe(IV)=O 更活泼。
- **横纵轴、对照和变量：** 猝灭实验比较不同捕获剂；EPR 横轴为磁场；ROS 图比较稳态浓度；动力学图比较二级速率常数和贡献率；轨道图比较 π*/σ* 能级。
- **最关键数据：** PMSO 抑制 BPA 降解 `84.1%`；Fe(IV)=O 稳态浓度 `1.71 × 10⁻⁶ mol L⁻¹`；与 BPA 的二级速率常数 `4.6 × 10⁴ M⁻¹ s⁻¹`；贡献率 `82.74%`。[p.7–8, S029–S031]
- **如何支持结论：** 猝灭、探针转化、EPR、竞争动力学和轨道计算形成相互补充的证据链。
- **替代解释/不足：** PMSO/DMPO 等探针可能发生竞争吸附或被其他强氧化物种影响；贡献率依赖稳态与选择性反应假设。论文也明确承认 MeOH 抑制不能简单等同于自由基贡献。[p.7, S029]

### 图 6：污染物反应路径

- **试图证明什么：** Fe(IV)=O 可通过 OAT、亲电加成、H 抽取/O 反弹三类路径氧化不同污染物。
- **横纵轴、对照和变量：** 该图是机制示意而非定量坐标图；变量是污染物官能团和反应位点。
- **最关键数据：** 数据本身主要位于补充材料的中间体和 DFT 路径；正文报告 BPA 溶液 TOC 在 `0.1 g L⁻¹` 催化剂下 2 min 降低 `90%`，催化剂减半时仍接近 `80%`。[p.9, S034]
- **如何支持结论：** 将检测到的中间体、反应位点计算和 Fe=O 低能 σ* 轨道统一为三类氧化模式。
- **替代解释/不足：** 图 6 是作者整合后的模型图，不是直接观测；某些并行路径或短寿命中间体可能未被捕获。TOC 快速下降很强，但其完整质量平衡和小分子终产物需查看 Source Data/补充信息。

---

## 第四部分：章节精读

### Introduction

- **本节问题：** 如何既提高 PMS 在 Fe-N₄ 位点上的 O-H/O-O 键活化，又避免第一壳层异原子替换造成的脱金属。
- **作者采用的方法：** 回顾第一壳层替换的活性优势和循环失活案例，提出第二壳层 O 的电负性和长程 d-p 调控假设。
- **关键结果：** 形成可检验设计：比较 Fe-N₂O₂-C₁₀、Fe-N₄-C₆O₂ 与 Fe-N₄-C₁₀。
- **全文作用：** 定义活性-稳定性权衡，并把“掺杂位置”设为核心自变量。
- **警惕问题：** 引言默认局域电场增强有利于 PMS 活化，但没有先排除位点密度、孔结构和 Fe 含量的影响。

### Synthesis and characterization

- **本节问题：** 是否真正构建了第二配位壳层 O 掺杂的 Fe 单原子位点。
- **方法：** 预配位合成、TEM/HAADF-STEM、PXRD、XANES/EXAFS、穆斯堡尔谱、EPR 和 DFT 模型。
- **关键结果：** Fe 原子分散；配位数约 4；第二壳层样品仅表现 Fe-N 第一壳层散射，却出现两组 Fe-N 键长与改变后的电子结构。
- **全文作用：** 为后续性能差异建立结构身份。
- **警惕问题：** “Fe-N₄-C₆O₂”是多手段约束后的最合理模型，不是对每个位点的直接成像结果；样品可能存在位点分布。

### PMS activation and pollutant degradation

- **本节问题：** 壳层位置如何影响 PMS 活化、整体 BPA 去除和不同底物选择性。
- **方法：** DFT 自由能、批式动力学、不同催化剂/底物/pH/水基质比较、归一化活性。
- **关键结果：** Fe-N₄-C₆O₂ 表观去除最快；电子丰富酚类在 1.5 min 内完全降解，`k = 5.522–10.877 min⁻¹`；含吸电子基污染物即使在 `3 mM PMS` 下 20 min 内也难以完全降解，`k = 0.0944–1.6274 min⁻¹`。[p.5, S023]
- **全文作用：** 证明反应具有非自由基、亲电子选择性，并为 Fe(IV)=O 机理提供现象线索。
- **警惕问题：** 表观活性受 Fe 含量和位点数影响；第一壳层样品单 Fe 位点 TOF 实际更高。

### Stability evaluation

- **本节问题：** 第二壳层 O 是否真正改善反应中 Fe-N 位点的长期保持。
- **方法：** 连续流运行、Fe 浸出、强酸/强碱腐蚀、RDF 与 BOMD。
- **关键结果：** 120 h 浸出 `8.0%`、240 h 活性不下降；Fe-N 热运动范围由未掺 O 位点的 `0.875–3.175 Å` 变为 `0.925–2.975 Å`。
- **全文作用：** 直接回答论文的“稳定性”主命题，并用动态结构计算连接电子结构与浸出。
- **警惕问题：** RDF 范围是动态距离分布，不应被误写成平衡键长变化；500 h 结构保持主要在补充材料。

### Mechanism investigation

- **本节问题：** 是自由基、¹O₂、电子转移还是 Fe(IV)=O 主导 BPA 去除，第二壳层 O 又如何提高 Fe(IV)=O 反应性。
- **方法：** SOD/MeOH/PMSO/TEMP 猝灭、EPR、D₂O、PMSO→PMSO₂、竞争动力学、稳态浓度测定和 DFT 轨道分析。
- **关键结果：** 排除 O₂•⁻ 和 ¹O₂ 主导；Fe-N₄-C₆O₂/PMS 中 PMSO 抑制 84.1%，Fe(IV)=O 贡献 82.74%，二级速率常数提高 41.6 倍。
- **全文作用：** 将性能优势落实到“Fe(IV)=O 的本征反应性”，而不仅是生成量。
- **警惕问题：** 活性物种分配是基于探针选择性和稳态模型的间接推断；原位谱学直接捕获仍不足。

### Discussion

- **本节问题：** 这些结果对 SAC 设计意味着什么。
- **方法：** 汇总结构、动态稳定性和轨道机理证据。
- **关键结果：** 提出第二配位壳层工程作为兼顾活性与稳定性的策略。
- **全文作用：** 从单一材料结果上升为配位壳层设计原则。
- **警惕问题：** 普适性尚未在其他金属、其他氧化剂或规模化体系中验证。

### Methods and declarations

- **本节问题：** 实验是否具备基本可重复性与数据可获得性。
- **方法：** 给出关键试剂、合成、降解、表征、EPR、动力学和计算方法；更详细参数位于 Supplementary Information。
- **关键结果：** 正文和补充材料提供研究数据，并提供 Source Data。
- **全文作用：** 支撑实验复现和数值追踪。
- **警惕问题：** 多数精确合成配比、探针动力学和计算设置依赖补充材料；当前用户提供的主文 PDF 不含这些文件。

---

## 第五部分：批判性阅读

### 1. 创新性

**论文事实：** 作者比较同一 O 元素位于第一/第二配位壳层的效果，并用预配位路线实现三个明确对照样品。

**分析判断：** 创新不在“O 掺杂”本身，而在把掺杂空间位置变成主变量，并同时讨论 Fe-N 稳定性和 Fe(IV)=O 本征反应性。概念创新较强，但结构唯一性仍受平均谱学和模型约束。

### 2. 因果链完整性

**论文事实：** 证据链为：第二壳层 O → Fe 电子密度/配位场改变 → Fe-N 动态稳定性增强 + Fe=O σ* 能级降低 → 浸出下降 + BPA 反应性提高。

**分析判断：** 链条覆盖结构、电子、动力学和稳定性，完整度较高；但若要严格证明因果，仍需原位追踪反应中真实位点结构与 Fe(IV)=O，以及排除孔结构/位点密度的残余混杂。

### 3. 表征证据

**论文事实：** 使用 PXRD、HAADF-STEM、XANES/EXAFS、穆斯堡尔谱、EPR、NPA/PDOS 和理论模型。

**分析判断：** “单原子 Fe”和“第一配位壳层约为 4”证据较强；“统一的 Fe-N₄-C₆O₂ 位点”证据中等偏强，但不能排除样品内存在第二壳层 O 数目或位置的分布。

### 4. 统计可靠性

**论文事实：** Fig. 4a 和 Fig. 5a 图注注明误差条来自两次重复实验。

**分析判断：** `n = 2` 对估计方差和异常值鲁棒性不足；大量关键比较未在主图图注中给出显著性检验。动力学差异很大，主要结论不太可能由随机误差完全解释，但精确倍数和误差范围仍应谨慎。

### 5. 稳定性测试

**论文事实：** 连续运行 240 h 无明显活性下降，120 h 浸出率为 8.0%，补充材料报告 500 h 后结构几乎不变。

**分析判断：** 相比常见几轮循环，连续流证据明显更强；但 8.0% Fe 浸出并非“零浸出”，长期环境释放、安全阈值、再生和更复杂水质仍应评估。

### 6. 适用边界

**论文事实：** 对电子丰富酚类反应更快，对带吸电子基的污染物较慢；高浓度无机离子和常见水基质下保持 >85% 去除。

**分析判断：** 该体系更像选择性高价金属氧氧化，而不是对所有有机污染物都同样有效的广谱自由基 AOP。底物电子性质是重要边界条件。

### 7. 潜在局限

1. Fe-N₄-C₆O₂ 位点可能存在结构异质性。
2. 表观活性比较受到 Fe 含量和可接近位点数量影响。
3. Fe(IV)=O 主要依靠间接探针、EPR 与动力学分配识别。
4. 关键重复实验数偏少，统计报告有限。
5. 复杂真实水体、长期膜污染/结垢、材料再生和放大成本未充分研究。
6. 快速 TOC 去除很亮眼，但转化产物毒性、质量平衡及生态风险需要进一步验证。

---

## 数值审计表

| 数值 | 含义 | 核验位置 |
|---|---|---|
| `0.875–3.175 Å → 0.925–2.975 Å` | Fe-N 动态距离分布范围变化 | [p.7, S028；Fig. 4g,h] |
| `1.91 Å / 2.09 Å` | Fe-N₄-C₆O₂ 两组 Fe-N 拟合键长 | [p.3–4, S014；Fig. 2d] |
| `1.97 Å` | Fe-N₄-C₁₀ 单组 Fe-N 拟合键长 | [p.3–4, S014；Fig. 2d] |
| `−1.842 eV vs −2.137 eV` | Fe d 带中心 | [p.4, S019；Fig. 2i] |
| `13.299 min⁻¹` | BPA 拟一级速率常数 | [p.5, S022；Fig. 4a] |
| `0.196 wt% vs 2.63 wt%` | 第一壳层与第二壳层样品 Fe 含量 | [p.6, S024] |
| `8.0% / 67.4% / 30.5%` | 120 h Fe 浸出率 | [p.6, S026；Fig. 4e] |
| `>240 h` | 连续运行不失活 | [p.6, S026；Fig. 4c] |
| `1.09 × 10⁻⁶ / 1.71 × 10⁻⁶ mol L⁻¹` | 两个 Fe-N₄ 体系中 Fe(IV)=O 稳态浓度 | [p.8, S031；Fig. 5c] |
| `4.6 × 10⁴ M⁻¹ s⁻¹` | Fe-N₄-C₆O₂ 来源 Fe(IV)=O 与 BPA 二级速率常数 | [p.8, S031；Fig. 5d] |
| `41.6-fold` | 相对 Fe-N₄-C₁₀ 的 Fe(IV)=O 反应性提升 | [p.8, S031；Fig. 5d] |
| `82.74%` | Fe(IV)=O 对 BPA 去除的估计贡献 | [p.8, S031；Fig. 5e] |
| `90% in 2 min` | 0.1 g L⁻¹ 催化剂下 BPA 溶液 TOC 降低 | [p.9, S034] |


---

# 第六部分：完整中英对照附录

> 每个块仅对应一个来源单元；译文只翻译“原文”栏。背景解释、方法学提醒和证据强弱判断全部放在单独的“解读”栏。引文序号在不影响语义时省略，数字、单位、化学式、时间和倍数已单独核验。

### [p.1, S001] Abstract · 背景与缺口

**原文：** The microenvironment regulation of Fe-N4 single atom catalysts (SACs) critically governs peroxymonosulfate (PMS) activation. Although conventional heteroatom substitution in primary coordination enhances activity, it disrupts Fe-N4 symmetry and compromises stability.

**译文：** Fe-N4 单原子催化剂（SAC）的微环境调控对过一硫酸盐（PMS）活化起关键作用。尽管传统的第一配位壳层异原子取代能够提高活性，但它会破坏 Fe-N4 对称性并损害稳定性。

**解读：** 摘要首先定义活性-稳定性权衡：问题不是单纯提高活性，而是在不破坏 Fe-N4 骨架的情况下提高活性。

---

### [p.1, S002] Abstract · 设计策略与稳定性结果

**原文：** Herein, we propose oxygen doping in the secondary coordination shell to construct Fe-N4-C6O2 SAC, which amplifies the localized electric field while preserving the pristine coordination symmetry, thus trading off its activity and stability. This approach suppresses Fe-N bond structural deformation (bond amplitude reduced from 0.875–3.175 Å to 0.925–2.975 Å) during PMS activation by lowering Fe center electron density to strengthen Fe-N bond, achieving extended catalytic durability (>240 h).

**译文：** 本文提出在第二配位壳层进行氧掺杂以构筑 Fe-N4-C6O2 单原子催化剂。该结构在保持原始配位对称性的同时增强局域电场，从而兼顾活性与稳定性。该方法通过降低 Fe 中心电子密度来增强 Fe-N 键，抑制 PMS 活化期间 Fe-N 键的结构形变（键运动范围由 0.875–3.175 Å 减小至 0.925–2.975 Å），并实现超过 240 h 的催化耐久性。

**解读：** 这里的 Å 范围来自分子动力学径向分布，不是静态平衡键长。

---

### [p.1, S003] Abstract · 机理与意义

**原文：** Simultaneously, the weakened coordination field lowers the Fe=O σ* orbital energy, promoting electrophilic σ-attack of high-valent iron-oxo towards bisphenol A, and increasing its degradation rate by 41.6-fold. This work demonstrates secondary coordination engineering as a viable strategy to resolve the activity-stability trade-off in SAC design, offering promising perspectives for developing environmental catalysts.

**译文：** 同时，减弱的配位场降低了 Fe=O 的 σ* 轨道能量，促进高价铁氧物种对双酚 A 的亲电 σ 进攻，并使其降解反应速率提高 41.6 倍。本工作表明，第二配位壳层工程是解决单原子催化剂设计中活性-稳定性权衡的一种可行策略，并为环境催化剂开发提供了有前景的思路。

**解读：** 41.6 倍具体指 Fe(IV)=O 与 BPA 的二级反应速率常数，而不是所有条件下的表观降解速率。

---

### [p.1, S004] Introduction · 研究背景

**原文：** Advanced oxidation processes (AOPs) based on peroxymonosulfate (PMS) have attracted great attention for pollutant control and environmental remediation due to their high efficiency in a wide pH range.

**译文：** 基于过一硫酸盐（PMS）的高级氧化过程（AOP）因其在宽 pH 范围内具有较高效率，在污染物控制和环境修复领域受到广泛关注。

---

### [p.1, S005] Introduction · 技术背景

**原文：** Single-atom catalysts with metal-N4 sites are widely used for PMS activation because of their catalytic activity, selectivity and metal-utilization efficiency. These sites can trigger PMS activation to produce sulfate radicals, hydroxyl radicals and high-valence metal-oxo species.

**译文：** 具有 metal-N4 位点的单原子催化剂因其催化活性、选择性和金属利用效率而被广泛用于 PMS 活化。这些位点可触发 PMS 活化，生成硫酸根自由基、羟基自由基和高价金属氧物种。

**解读：** 本段列出可能的多类活性物种，并未预先断言本文体系一定由 Fe(IV)=O 主导。

---

### [p.1, S006] Introduction · 直接困难

**原文：** However, the high bond dissociation energies of O-H and O-O bonds in PMS pose a significant challenge to their cleavage, thereby disfavoring PMS activation at M-N4 sites. Therefore, developing high-performance catalysts to promote PMS activation is crucial for effective contaminant oxidation.

**译文：** 然而，PMS 中 O-H 键和 O-O 键较高的键解离能使其难以断裂，因此不利于在 M-N4 位点上活化 PMS。由此，开发能够促进 PMS 活化的高性能催化剂对于有效氧化污染物至关重要。

---

### [p.1, S007] Introduction · 现有方法与代价

**原文：** A common strategy is partial replacement of N in the first coordination shell with foreign elements, creating an enhanced localized electric field to facilitate activation of the O-H and O-O bonds in PMS. Unfortunately, this strategy destroys the symmetric structure of M-N4 sites and may decrease long-term stability through accelerated demetallation.

**译文：** 一种常见策略是用外来元素部分取代第一配位壳层中的 N，从而形成增强的局域电场，以促进 PMS 中 O-H 键和 O-O 键的活化。遗憾的是，该策略会破坏 M-N4 位点的对称结构，并可能因加速脱金属而降低长期稳定性。

**解读：** 这是全文的现有缺口：第一壳层工程将活性与稳定性耦合在一起。

---

### [p.2, S008] Introduction · 替代思路

**原文：** Different from first-shell doping, heteroatom doping in the second coordination shell of M-N4 sites could improve catalytic performance by modulating the electronic structure of the metal center through long-range d-p interactions while maintaining the M-N4 coordination structure.

**译文：** 不同于第一配位壳层掺杂，M-N4 位点第二配位壳层的异原子掺杂可通过长程 d-p 相互作用调节金属中心的电子结构，在保持 M-N4 配位结构的同时改善催化性能。

---

### [p.2, S009] Introduction · 核心假设

**原文：** Because the electronegativity of O (3.44) is higher than that of S (2.58), the authors anticipate that O doping can more strongly reduce the electron density of the metal center through long-range d-p interaction and establish a stronger electric-field gradient around M-N4 sites, facilitating adsorption and activation of negatively charged PMS (HSO5−). O doping in the second shell might also favor carbon-vacancy formation and suppress demetallation.

**译文：** 由于 O 的电负性（3.44）高于 S（2.58），作者预期 O 掺杂可通过长程 d-p 相互作用更显著地降低金属中心电子密度，并在 M-N4 位点周围建立更强的电场梯度，从而促进带负电 PMS（HSO5−）的吸附和活化。第二壳层 O 掺杂还可能有利于形成碳空位并抑制脱金属。

**解读：** “可能”和“预期”表明这仍是待实验检验的假设。

---

### [p.2, S010] Introduction · 研究设计

**原文：** The authors develop a pre-coordination strategy to precisely control substitution of neighboring first-shell N atoms and more distant second-shell C atoms around Fe, and compare how first- or second-shell O doping affects Fe-N4 reactivity and stability using characterization, degradation experiments, DFT and MD simulations.

**译文：** 作者开发了一种预配位策略，以精确控制 Fe 周围相邻第一壳层 N 原子和更远第二壳层 C 原子的取代，并通过系统表征、降解实验、DFT 计算和 MD 模拟比较第一或第二壳层 O 掺杂对 Fe-N4 反应性与稳定性的影响。

---

### [p.2, S011] Synthesis and characterization · 样品合成

**原文：** Fe-SACs with O doped in the first shell (Fe-N2O2-C10) or the second shell (Fe-N4-C6O2) were synthesized by a pre-coordination strategy. Different Fe-N/O complexes and SiO2-based core-shell carriers were combined, pyrolyzed and subjected to SiO2 template removal. Fe-N4-C10 without O doping and several carbon or Fe-particle controls were also prepared.

**译文：** 作者通过预配位策略合成第一壳层 O 掺杂的 Fe-N2O2-C10 和第二壳层 O 掺杂的 Fe-N4-C6O2。不同 Fe-N/O 配合物与基于 SiO2 的核壳载体组合后，经热解和 SiO2 模板去除获得目标样品。作者还制备了未掺 O 的 Fe-N4-C10 以及多种碳材料或 Fe 颗粒对照。

**解读：** 同一元素在不同壳层的对照是本文因果设计的基础。

---

### [p.2, S012] Synthesis and characterization · 形貌与单原子分散

**原文：** All three Fe-SACs showed ultrathin, uniform, hierarchically porous hollow structures. PXRD showed only a broad carbon (002) peak at 25°, with no discernible crystalline iron or iron-oxide peaks. AC-HAADF-STEM of Fe-N4-C6O2 showed bright spots with a size of 1.002 ± 0.173 Å dispersed in the O-N/C background.

**译文：** 三种 Fe-SAC 均呈现超薄、均一的分级多孔中空结构。PXRD 仅显示位于 25°、归属于碳载体 (002) 晶面的宽峰，未见可辨识的晶态铁或铁氧化物峰。Fe-N4-C6O2 的 AC-HAADF-STEM 图像显示，尺寸为 1.002 ± 0.173 Å 的亮点分散在 O-N/C 背景中。

**解读：** 这些结果支持单原子分散，但不能单独排除所有低含量小团簇。

---

### [p.2, S013] Synthesis and characterization · 价态与第一壳层差异

**原文：** XANES spectra showed that the pre-edge and absorption edge of Fe-N2O2-C10 and Fe-N4-C6O2 shifted to higher energies with increased white-line intensity, indicating that O doping changed the Fe coordination environment and reduced Fe electron density. The effect was more pronounced for Fe-N2O2-C10.

**译文：** XANES 光谱显示，Fe-N2O2-C10 和 Fe-N4-C6O2 的前边峰和吸收边向高能方向移动，白线峰强度增加，表明 O 掺杂改变了 Fe 的配位环境并降低了 Fe 的电子密度。该效应在 Fe-N2O2-C10 中更为明显。

---

### [p.3, S014] Synthesis and characterization · EXAFS 结构判定

**原文：** EXAFS fitting gave Fe coordination numbers of approximately 4 for all three Fe-SACs. Fe-N2O2-C10 contained both Fe-N and Fe-O paths, whereas Fe-N4-C6O2 and Fe-N4-C10 contained only Fe-N paths. Fe-N4-C6O2 exhibited two equally proportioned Fe-N bond lengths of 1.91 and 2.09 Å; Fe-N4-C10 had one Fe-N bond length at 1.97 Å.

**译文：** EXAFS 拟合表明三种 Fe-SAC 的 Fe 配位数均约为 4。Fe-N2O2-C10 同时包含 Fe-N 和 Fe-O 路径，而 Fe-N4-C6O2 与 Fe-N4-C10 仅包含 Fe-N 路径。Fe-N4-C6O2 出现等比例的 1.91 和 2.09 Å 两组 Fe-N 键长；Fe-N4-C10 仅有 1.97 Å 的一组 Fe-N 键长。

**解读：** 作者据此支持第二壳层有两个 O，但 EXAFS 给出的是平均结构。

---

### [p.3, S015] Synthesis and characterization · 穆斯堡尔谱

**原文：** 57Fe Mössbauer spectra of Fe-N4-C6O2 and Fe-N4-C10 contained only doublets and no singlet or sextet associated with α-Fe, FexC or FexO. Fe-N4-C6O2 was fitted with three doublets assigned to different Fe-N environments, while Fe-N4-C10 required four doublets.

**译文：** Fe-N4-C6O2 和 Fe-N4-C10 的 57Fe 穆斯堡尔谱仅包含双峰，未出现与 α-Fe、FexC 或 FexO 相关的单峰或六重峰。Fe-N4-C6O2 可由归属于不同 Fe-N 环境的三个双峰拟合，而 Fe-N4-C10 需要四个双峰。

---

### [p.3, S016] Synthesis and characterization · 结构模型筛选

**原文：** Considering the presence of doped O atoms in the second coordination shell, the authors constructed three possible Fe-N4-C6O2 models. The configuration with O atoms in opposite b and d positions was selected because it was the most stable according to formation energies.

**译文：** 考虑到第二配位壳层存在掺杂 O 原子，作者构建了三种可能的 Fe-N4-C6O2 模型。根据形成能，O 原子位于相对 b 和 d 位点的构型最稳定，因此被选作后续计算模型。

**解读：** 这是基于能量筛选的模型选择，不是直接实验定位。

---

### [p.3, S017] Synthesis and characterization · 电子顺磁与缺陷

**原文：** Fe-N4-C6O2 showed a stronger Lorentz-curve EPR signal than Fe-N4-C10, indicating more unpaired electrons. The authors attribute this to O introduction weakening the ligand field and to carbon-vacancy formation redistributing electrons among neighboring C atoms.

**译文：** Fe-N4-C6O2 的洛伦兹型 EPR 信号强于 Fe-N4-C10，表明存在更多未成对电子。作者将其归因于 O 引入削弱配位场，以及碳空位形成后电子在相邻 C 原子间重新分布。

**解读：** 信号变化是直接观察；其具体来源是作者结合模型作出的解释。

---

### [p.4, S018] Synthesis and characterization · 第二壳层形成路径

**原文：** The proposed formation mechanism involves doped O atoms replacing second-shell C atoms, loss of C-C linkage and deviation of Fe-N bond lengths, followed by release of colliding C atoms as N2 and formation of carbon vacancies, transforming Fe-N4 into Fe-N2+2.

**译文：** 作者提出的形成机制包括：掺杂 O 原子取代第二壳层 C 原子，引起 C-C 连接丢失和 Fe-N 键长偏移；随后发生碰撞的 C 原子以 N2 相关过程离开并形成碳空位，使 Fe-N4 转变为 Fe-N2+2 构型。

**解读：** 这是计算与结构模型支持的形成机理，不是原位观察到的合成过程。

---

### [p.4, S019] Synthesis and characterization · 电子结构结论

**原文：** NPA and PDOS analyses indicated that second-shell O doping reduced Fe electron density and narrowed the d-band through changes in the N-ligand electronic structure. The Fe d-band center shifted to −1.842 eV from −2.137 eV for Fe-N4-C10, closer to the Fermi level.

**译文：** NPA 和 PDOS 分析表明，第二壳层 O 掺杂通过改变 N 配体的电子结构降低 Fe 电子密度并缩窄 d 带。Fe 的 d 带中心由 Fe-N4-C10 的 −2.137 eV 移至 −1.842 eV，更接近费米能级。

**解读：** 这是理论电子结构结果，用于解释 PMS 活化趋势。

---

### [p.4, S020] PMS activation and pollutant degradation · PMS 吸附构型

**原文：** DFT calculations showed that the highly positive Fe center in Fe-N2O2-C10 promoted PMS adsorption and rapid peroxide-bond cleavage but elongated Fe-N and Fe-O bonds to 2.161–2.826 Å, potentially causing demetallation. Fe-N4-C6O2 and Fe-N4-C10 formed several PMS complexes, with O2-O3 activation occurring only in one configuration.

**译文：** DFT 计算表明，Fe-N2O2-C10 中较高正电性的 Fe 中心促进 PMS 吸附和过氧键快速断裂，但同时使 Fe-N 和 Fe-O 键伸长至 2.161–2.826 Å，可能导致脱金属。Fe-N4-C6O2 和 Fe-N4-C10 可形成多种 PMS 复合物，其中只有一种构型发生 O2-O3 键活化。

---

### [p.5, S021] PMS activation and pollutant degradation · Fe(IV)=O 形成热力学

**原文：** The calculated free-energy changes for Fe(IV)=O formation were −2.94 eV for Fe-N2O2-C10, −2.31 eV for Fe-N4-C6O2 and −1.57 eV for Fe-N4-C10. These values suggested that Fe(IV)=O formation was easier than radical formation in all three Fe-SAC/PMS systems.

**译文：** 计算得到 Fe(IV)=O 的形成自由能变化分别为：Fe-N2O2-C10 中 −2.94 eV、Fe-N4-C6O2 中 −2.31 eV、Fe-N4-C10 中 −1.57 eV。这些数值表明，在三种 Fe-SAC/PMS 体系中，Fe(IV)=O 的形成均比自由基形成更容易。

**解读：** 这是计算预测，随后需要实验活性物种证据验证。

---

### [p.5, S022] PMS activation and pollutant degradation · BPA 表观动力学

**原文：** BPA was completely removed within 30 s with a pseudo-first-order rate constant of 13.299 min−1 at 0.1 mg mL−1 Fe-N4-C6O2 and 400 μM PMS. Fe-N4-C6O2 outperformed the other Fe-SACs and several homogeneous, nanoparticle and reported M-SAC systems.

**译文：** 在 Fe-N4-C6O2 浓度为 0.1 mg mL−1、PMS 浓度为 400 μM 时，BPA 在 30 s 内被完全去除，拟一级速率常数为 13.299 min−1。Fe-N4-C6O2 的表现优于其他 Fe-SAC 以及若干均相、纳米颗粒和已报道 M-SAC 体系。

**解读：** 0.1 mg mL−1 等于 0.1 g L−1。该比较是材料尺度的表观活性比较。

---

### [p.5, S023] PMS activation and pollutant degradation · 底物选择性

**原文：** Electron-rich phenolic pollutants were completely degraded within 1.5 min with k values of 5.522–10.877 min−1. Pollutants bearing electron-withdrawing groups were difficult to completely degrade within 20 min even at 3 mM PMS, with k values of 0.0944–1.6274 min−1.

**译文：** 富电子酚类污染物可在 1.5 min 内完全降解，k 值为 5.522–10.877 min−1。带吸电子基团的污染物即使在 PMS 浓度为 3 mM 时，也难以在 20 min 内完全降解，其 k 值为 0.0944–1.6274 min−1。

**解读：** 这种选择性支持亲电子非自由基氧化，但不是单独的活性物种证明。

---

### [p.6, S024] PMS activation and pollutant degradation · 位点活性与负载量

**原文：** The BPA turnover frequency per Fe site followed Fe-N2O2-C10 > Fe-N4-C6O2 > Fe-N4-C10. Although the Fe-site TOF of Fe-N2O2-C10 was 10.6 times that of Fe-N4-C6O2, its Fe content was only 0.196 wt%, 7.5% of the 2.63 wt% in Fe-N4-C6O2, resulting in lower apparent activity.

**译文：** 按单个 Fe 位点计算的 BPA 转化频率依次为 Fe-N2O2-C10 > Fe-N4-C6O2 > Fe-N4-C10。尽管 Fe-N2O2-C10 的 Fe 位点 TOF 是 Fe-N4-C6O2 的 10.6 倍，但其 Fe 含量仅为 0.196 wt%，是 Fe-N4-C6O2 中 2.63 wt% 的 7.5%，因此前者的表观活性更低。

**解读：** 这一段避免了把“最佳材料表观活性”误写成“最高单位位点活性”。

---

### [p.6, S025] PMS activation and pollutant degradation · 高负载失败

**原文：** Increasing the Fe-precursor proportion to raise the Fe content of Fe-N2O2-C10 instead caused significant metal agglomeration and decreased catalytic reactivity, suggesting that first-shell O doping disfavored stabilization of high-loading Fe single atoms.

**译文：** 为提高 Fe-N2O2-C10 的 Fe 含量而增加 Fe 前驱体比例，反而导致明显的金属团聚和催化反应性下降，说明第一壳层 O 掺杂不利于稳定高负载 Fe 单原子。

---

### [p.6, S026] Stability evaluation · 连续运行与浸出

**原文：** After 120 h of continuous treatment, Fe leaching was 8.0% for Fe-N4-C6O2, compared with 67.4% for Fe-N2O2-C10 and 30.5% for Fe-N4-C10. Fe-N4-C6O2 showed no decline in reactivity after 240 h, and its structure was reported to remain almost unchanged after 500 h.

**译文：** 连续处理 120 h 后，Fe-N4-C6O2 的 Fe 浸出率为 8.0%，而 Fe-N2O2-C10 和 Fe-N4-C10 分别为 67.4% 和 30.5%。Fe-N4-C6O2 在反应 240 h 后未出现反应性下降；论文还报告其在运行 500 h 后结构几乎保持不变。

**解读：** 500 h 结构证据位于补充材料；主文 Fig. 4c 直接展示 240 h 去除效率。

---

### [p.6, S027] Stability evaluation · 极端 pH 稳定性

**原文：** Under extreme acidic and basic conditions, Fe leaching from Fe-N4-C6O2 was lower than or similar to Fe-N4-C10. The demetallation rate of Fe-N2O2-C10 was 4.5 or 99 times that of Fe-N4-C10 under acidic or alkaline conditions, respectively.

**译文：** 在极端酸性和碱性条件下，Fe-N4-C6O2 的 Fe 浸出低于或接近 Fe-N4-C10。Fe-N2O2-C10 在酸性和碱性条件下的脱金属速率分别是 Fe-N4-C10 的 4.5 倍和 99 倍。

---

### [p.7, S028] Stability evaluation · 动态键稳定性

**原文：** At room temperature, Fe-N4-C10 showed Fe-N radial-distribution peaks over 0.875–3.175 Å. Fe-N2O2-C10 showed N fluctuations over 1.775–3.525 Å and O fluctuations over 1.775–3.175 Å. The Fe-N thermal-motion range in Fe-N4-C6O2 decreased to 0.925–2.975 Å.

**译文：** 在室温下，Fe-N4-C10 的 Fe-N 径向分布峰覆盖 0.875–3.175 Å。Fe-N2O2-C10 中 N 的波动范围为 1.775–3.525 Å，O 的波动范围为 1.775–3.175 Å。Fe-N4-C6O2 中 Fe-N 的热运动范围减小至 0.925–2.975 Å。

**解读：** 作者据此推断第二壳层 O 通过降低 Fe 电子密度强化 Fe-N 相互作用并抑制浸出。

---

### [p.7, S029] Mechanism investigation · 自由基与非自由基初筛

**原文：** SOD and EPR excluded a major contribution from O2•−. Methanol caused only slight inhibition, indicating weak contributions from SO4•− and •OH, but the authors note that methanol inhibition can also arise from competitive adsorption or reaction with other ROS. PMSO suppressed 84.1% of BPA degradation in Fe-N4-C6O2/PMS.

**译文：** SOD 和 EPR 结果排除了 O2•− 的主要贡献。甲醇仅造成轻微抑制，表明 SO4•− 和 •OH 的贡献较弱；但作者同时指出，甲醇抑制也可能来自竞争吸附或与其他 ROS 的反应。在 Fe-N4-C6O2/PMS 体系中，PMSO 抑制了 84.1% 的 BPA 降解。

**解读：** PMSO 强抑制支持 Fe(IV)=O，但探针竞争效应仍需考虑。

---

### [p.8, S030] Mechanism investigation · EPR 与 ¹O₂ 排除

**原文：** PMSO2 conversion in Fe-N4-C10/PMS and Fe-N4-C6O2/PMS was close to 100%, and an EPR signal near g = 2.0025/2.0027 was enhanced and shifted after PMS activation. TEMP addition and H2O/D2O comparison indicated a negligible contribution from singlet oxygen.

**译文：** 在 Fe-N4-C10/PMS 和 Fe-N4-C6O2/PMS 体系中，PMSO2 转化率接近 100%；PMS 活化后，接近 g = 2.0025/2.0027 的 EPR 信号增强并发生位移。TEMP 加入实验和 H2O/D2O 比较表明单线态氧的贡献可以忽略。

---

### [p.8, S031] Mechanism investigation · 稳态浓度与贡献率

**原文：** Steady-state Fe(IV)=O concentrations were 1.09 × 10−6 mol L−1 in Fe-N4-C10/PMS and 1.71 × 10−6 mol L−1 in Fe-N4-C6O2/PMS. The second-order rate constant of Fe(IV)=O with BPA increased from 1.08 × 103 to 4.6 × 104 M−1 s−1, a 41.6-fold increase, and its estimated contribution to BPA removal reached 82.74%.

**译文：** Fe-N4-C10/PMS 和 Fe-N4-C6O2/PMS 中 Fe(IV)=O 的稳态浓度分别为 1.09 × 10−6 和 1.71 × 10−6 mol L−1。Fe(IV)=O 与 BPA 的二级反应速率常数由 1.08 × 103 提高至 4.6 × 104 M−1 s−1，提高 41.6 倍；其对 BPA 去除的估计贡献达到 82.74%。

**解读：** 41.6 倍来自 4.6 × 10⁴ / 1.08 × 10³ 的比值。

---

### [p.8, S032] Mechanism investigation · 配位场与自旋解释

**原文：** The authors argue that O doping and carbon vacancies increase the spin state and weaken the coordination field, lowering Fe 3d and Fe=O orbital energies and thereby improving Fe(IV)=O oxidative reactivity.

**译文：** 作者认为，O 掺杂和碳空位提高了自旋态并削弱配位场，从而降低 Fe 3d 和 Fe=O 轨道能量，并提高 Fe(IV)=O 的氧化反应性。

**解读：** 这是由穆斯堡尔谱趋势、配体场理论和 DFT 共同支持的机理解释。

---

### [p.9, S033] Mechanism investigation · 前线轨道与亲电进攻

**原文：** DFT showed that low-lying π* and σ* antibonding orbitals of the Fe=O fragment can accept electrons from pollutant substrates. In Fe-N4-C6O2-derived Fe(IV)=O, the lower σ* orbital favors electrophilic σ-attack on electron-rich contaminants.

**译文：** DFT 表明，Fe=O 片段的低能 π* 和 σ* 反键轨道可接受污染物底物提供的电子。对于源自 Fe-N4-C6O2 的 Fe(IV)=O，较低的 σ* 轨道有利于其对富电子污染物进行亲电 σ 进攻。

---

### [p.9, S034] Mechanism investigation · 污染物路径与矿化

**原文：** The proposed pollutant-oxidation routes comprise oxygen-atom transfer, electrophilic addition and H-abstraction/O-rebound. BPA-solution TOC decreased by 90% in 2 min at 0.1 g L−1 Fe-N4-C6O2 and remained close to 80% when the catalyst concentration was halved.

**译文：** 作者提出的污染物氧化路径包括氧原子转移、亲电加成和 H 抽取/O 反弹。当 Fe-N4-C6O2 浓度为 0.1 g L−1 时，BPA 溶液的 TOC 在 2 min 内降低 90%；催化剂浓度减半时，TOC 降低仍接近 80%。

**解读：** 反应路径来自中间体和计算的综合模型；TOC 数据支持快速深度氧化。

---

### [p.9, S035] Discussion · 主结论

**原文：** The authors report Fe-N4-C6O2 SAC formed by replacing second-shell C atoms with O and conclude that it activates PMS efficiently and stably by enhancing the local electric field without destroying first-shell coordination symmetry.

**译文：** 作者报道了通过以 O 取代第二配位壳层 C 原子形成的 Fe-N4-C6O2 单原子催化剂，并得出结论：该材料通过增强局域电场且不破坏第一配位壳层对称性，实现了高效、稳定的 PMS 活化。

---

### [p.9, S036] Discussion · 设计原则

**原文：** Second-shell O doping strengthens Fe-N bonds by reducing Fe electron density and lowers Fe=O σ* orbital energy by weakening the coordination field, promoting electrophilic attack on electron-rich contaminants. The authors present second-shell doping as a strategy to address the trade-off between high activity and durable stability.

**译文：** 第二壳层 O 掺杂通过降低 Fe 电子密度增强 Fe-N 键，并通过削弱配位场降低 Fe=O 的 σ* 轨道能量，从而促进对富电子污染物的亲电进攻。作者将第二壳层掺杂提出为解决高活性与持久稳定性权衡的一种策略。

**解读：** 对本体系的结论证据较充分；能否推广至其他金属和氧化剂仍需验证。

---

### [p.10, S037] Methods · 材料与水质

**原文：** Oxone and BPA were obtained commercially; other chemicals are listed in the Supplementary Methods. Chemicals were used as received and dissolved in ultrapure water with resistivity of 18.25 MΩ cm−1.

**译文：** Oxone 和 BPA 购自商业供应商；其他化学品列于补充方法中。所有化学品未经进一步处理直接使用，并用电阻率为 18.25 MΩ cm−1 的超纯水溶解。

---

### [p.10, S038] Methods · 催化剂制备

**原文：** Fe-SAC preparation used silica-based core-shell carriers, Fe coordination complexes, rotary evaporation, N2 pyrolysis and NaOH removal of the SiO2 template. The precise reagent amounts and preparation details are provided in the Supplementary Methods.

**译文：** Fe-SAC 制备使用基于 SiO2 的核壳载体、Fe 配位配合物、旋转蒸发、N2 气氛热解以及 NaOH 去除 SiO2 模板。精确试剂用量和制备细节见补充方法。

---

### [p.10, S039] Methods · 表征方法

**原文：** Characterization included field-emission SEM, HR-TEM, PXRD, XPS, Raman spectroscopy, ICP-OES, elemental analysis, AC-HAADF-STEM, X-ray absorption spectroscopy and 57Fe Mössbauer spectroscopy.

**译文：** 表征手段包括场发射 SEM、HR-TEM、PXRD、XPS、拉曼光谱、ICP-OES、元素分析、AC-HAADF-STEM、X 射线吸收光谱和 57Fe 穆斯堡尔谱。

---

### [p.10, S040] Methods · 降解实验

**原文：** BPA and other-pollutant degradation experiments were performed with controlled catalyst, pollutant and PMS concentrations. pH effects, coexisting ions, quenchers and multiple water matrices were evaluated, and analytical procedures are detailed in the Supplementary Methods.

**译文：** BPA 及其他污染物降解实验在受控的催化剂、污染物和 PMS 浓度下进行。作者评价了 pH、共存离子、猝灭剂和多种水基质的影响；分析步骤详见补充方法。

---

### [p.10, S041] Methods · EPR

**原文：** EPR measurements used aqueous catalyst/PMS samples transferred to quartz tubes after reaction, and the measurements were conducted at 77 K.

**译文：** EPR 测量使用反应后的催化剂/PMS 水样，将样品转移至石英管中，并在 77 K 下进行测量。

---

### [p.10, S042] Methods · 计算与动力学

**原文：** Apparent rate constants, turnover frequency, k-value and TOC were calculated as described in the Supplementary Methods. DFT calculations used Gaussian 16 and Molpro 2019, while molecular-dynamics simulations were implemented with the QP2K/Quickstep package.

**译文：** 表观速率常数、转化频率、k 值和 TOC 按补充方法计算。DFT 计算使用 Gaussian 16 和 Molpro 2019，分子动力学模拟使用 QP2K/Quickstep 软件包实现。

**解读：** 正文中的软件名称按原文保留；完整泛函、基组和模型设置需查补充材料。

---

### [p.10, S043] Methods · 连续流与 ROS 定量

**原文：** Long-term testing used a mixed-cellulose-ester membrane containing deposited Fe-SAC. Steady-state ROS concentrations and contribution ratios were derived from competition kinetics and probe-compound reactions as detailed in the Supplementary Methods.

**译文：** 长期测试使用沉积有 Fe-SAC 的混合纤维素酯膜。ROS 稳态浓度和贡献比例根据竞争动力学与探针化合物反应推导，具体方法见补充方法。

**解读：** 活性物种贡献率依赖探针选择性和稳态假设。

---

### [p.10, S044] Data availability · 数据声明

**原文：** All study data are included in the article and Supplementary Information. Source data are provided with the paper.

**译文：** 本研究的全部数据均包含在论文及其补充信息中。论文同时提供源数据。

---

### [p.12, S045] Declarations · 利益冲突与开放获取

**原文：** The authors declare no competing interests. The article is published under the Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License.

**译文：** 作者声明不存在竞争性利益。本文依据知识共享署名-非商业性使用-禁止演绎 4.0 国际许可协议发布。

---

# 主图索引

### F001｜合成、形貌与单原子分散

**来源：** p.3；置于 S012 附近

![合成、形貌与单原子分散](assets/fig1.png)

### F002｜配位环境与电子结构

**来源：** p.4；置于 S019 附近

![配位环境与电子结构](assets/fig2.png)

### F003｜PMS 活化自由能与 Fe(IV)=O 形成

**来源：** p.5；置于 S021 附近

![PMS 活化自由能与 Fe(IV)=O 形成](assets/fig3.png)

### F004｜表观活性、浸出与动态稳定性

**来源：** p.6；置于 S028 附近

![表观活性、浸出与动态稳定性](assets/fig4.png)

### F005｜活性物种、贡献率与前线轨道

**来源：** p.8；置于 S033 附近

![活性物种、贡献率与前线轨道](assets/fig5.png)

### F006｜污染物氧化路径

**来源：** p.9；置于 S034 附近

![污染物氧化路径](assets/fig6.png)
