# AMPK 细胞能量感受器与 LKB1 上游激酶轴（D. Grahame Hardie，诺贝尔生理学或医学奖候选调研）

- **日期 / Date**：2026-12-14 17:07（Asia/Shanghai）
- **学科 / Field**：生理学或医学（Physiology or Medicine，细胞能量代谢信号 / 代谢病）
- **状态 / Status**：Open — formal statement, NOT proved（开放命题占位，未完成证明）
- **许可证 / License**：Apache-2.0

> 诚实边界：本仓为「本年度有望获得诺贝尔奖」候选课题的调研与 Lean 占位档案。「有望获奖」是基于公开热度与影响力的选题判断，**不构成获奖预测，不代表原创科研成果**；云端无 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过，`sorry` 不代表已完成证明。

## 一、研究背景

细胞的一切耗能反应由 ATP/ADP 高比值驱动；当能量应激（缺氧、低血糖、肌肉持续收缩、禁食、饥饿）使 ATP 下降、ADP 与 AMP 上升时，细胞需要一个敏感的「燃料表（fuel gauge）」把能量不足信号转译为「开分解代谢、关合成代谢」的整体响应。AMP 激活的蛋白激酶（AMP-activated protein kinase, AMPK）就是这个核心能量感受器：它是由催化 α 亚基与调节 β、γ 亚基组成的异源三聚体，广泛存在于几乎所有真核生物，通过感知 γ 亚基上核苷酸（AMP/ADP/ATP）的拮抗结合，在能量下降时被激活，随后「开启」生成 ATP 的分解途径（脂肪酸氧化、葡萄糖摄取、糖酵解），「关闭」消耗 ATP 的合成与生长过程（脂肪酸合成、糖原合成、蛋白合成、mTORC1 驱动的细胞增殖）。

**发现与定义沿革**：1973 年，Ki-han Kim 报道乙酰辅酶 A 羧化酶（ACC，脂肪酸合成限速酶）可被一种 ATP 依赖的蛋白激酶磷酸化而失活，且该激酶被 5'-AMP 别构激活；同年 Beg 等报道 3-羟基-3-甲基戊二酰辅酶 A 还原酶（HMG-CoA reductase, HMGR，胆固醇合成限速酶）也被另一激酶失活。长期以来两组被认为是不同激酶。1978 年 Ingebritsen 等发现 HMGR 激酶本身由上游激酶磷酸化激活、被磷酸酶失活，是继 cAMP 级联之后发现的第二个蛋白激酶级联。1987 年，D. Grahame Hardie 课题组（Dundee）证明 ACC 激酶与 HMGR 激酶实为同一蛋白；1988 年以其别构激活剂 AMP 命名为 AMP-activated protein kinase（AMPK，注意不是 AMP-dependent）。Hardie 组进而把催化亚基序列与酿酒酵母葡萄糖饥饿应答的 SNF1 复合物（Marian Carlson）联系起来，确立了进化保守的能量传感同源体系。

**核心人物**：
- **D. Grahame Hardie**：邓迪大学（University of Dundee）细胞信号讲席教授，FRS（2007）、FRSE（1998）、FMedSci（2002）；1976 年在邓迪酒吧间决定追随 Kim 的 ACC 课题，此后 46 年定义并命名 AMPK 信号通路、阐明其经典能量应激激活机制、鉴定 ACC 与 AMPK 的磷酸化位点（现为通用 AMPK 激活生物标志物），并证明二甲双胍（metformin）经 AMPK/LKB1 通路起效。
- **Dario Alessi**（邓迪）：长期研究肿瘤抑制基因 LKB1（STK11），阐明 LKB1 仅以 LKB1:STRAD:MO25 异源三聚体形式才具活性；与 Hardie 协作把 LKB1 鉴定为 AMPK 的主要上游激酶。
- **Reuben J. Shaw、Lewis C. Cantley**（与 DePinho、Montminy 等）：2005 年在 *Science* 证明肝内 LKB1 缺失几乎消除 AMPK 活性、导致高血糖，并证明二甲双胍降血糖依赖肝内 LKB1。

## 二、里程碑

1. **1973 ACC/HMGR 激酶初发现**：Carlson & Kim（1973）ACC 激酶被 AMP 别构激活并提出「能量受限时抑制耗能的脂肪酸合成」假说；Beg 等（1973）HMGR 激酶；Ferrer 等（1985）确认 5'-AMP 为真正激活剂（早期 ADP 要求被归因于腺苷酸激酶污染）。
2. **1987–1988 同一实体与命名**：Carling 等（Hardie 组，1987）证明 ACC 激酶与 HMGR 激酶为同一多功能激酶；Munday 等（1988）命名 AMPK；Hardie & Carling（1989）底物与序列特异性（磷酸化糖原合酶、磷酸化酶激酶）。
3. **1996 运动肌肉激活**：Winder & Hardie（1996）发现骨骼肌收缩/运动激活 AMPK，首次把该通路与运动代谢变化联系起来，提示其为长期寻找的运动代谢开关。
4. **2003 上游激酶 LKB1 鉴定**：Hawley、Boudeau、Reid 等（Hardie/Alessi 组，*J. Biol.* 2:28，DOI 10.1186/1475-4924-2-28）证明 LKB1:STRADα/β:MO25α/β 复合物为 AMPK 上游激酶，磷酸化 α 亚基 Thr172；Woods、Johnstone、Carling 等（*Curr. Biol.* 13:2004–2008，2003）同期独立报道；该发现首次把代谢激酶 AMPK 与肿瘤抑制基因 LKB1（Peutz-Jeghers 综合征，Hemminki 1998 鉴定）相连。
5. **2005 CaMKKβ 钙敏臂**：Hawley 等（*Cell Metab.* 2:9–19，2005）证明钙/钙调素依赖蛋白激酶激酶 β（CaMKKβ）为不依赖 AMP、响应胞内 Ca²⁺ 升高的替代上游激酶，扩大了 AMPK 的输入信号。
6. **2005 肝糖稳态与二甲双胍**：Shaw、Lamia、Vasquez、Koo、Bardeesy、DePinho、Montminy、Cantley（*Science* 310:1642–1646，DOI 10.1126/science.1120781）证明成年小鼠肝内敲除 LKB1 几乎完全丢失 AMPK 活性、出现高血糖与糖异生/脂生成基因上调，且广泛使用的 2 型糖尿病药物二甲双胍降血糖依赖肝内 LKB1，把基础能量传感与全球最常用降糖药的机制直接接通。

## 三、待解命题（开放调研问题，非可证定理）

> 本仓为细胞代谢信号档案，`candidateStatement` 为占位 `True`，`sorry` 未完成证明，不代表已给出可证定理。

核心调研问题：能否把 AMP:ATP/ADP 依赖的 AMPK 异源三聚体激活（α 催化、β 调节、γ 结合核苷酸）经 LKB1:STRAD:MO25 复合体（及 CaMKKβ 钙敏臂）的机制，连同其下游「分解开/合成关」程序（ACC 抑制、脂肪酸氧化、GLUT4 转位摄糖、mTORC1 抑制），表述为一个完整、定量闭合的细胞能量平衡模型，并由此预测二甲双胍依赖 LKB1 的肝降糖效应？具体包括：γ 亚基多位点 AMP/ADP/ATP 拮抗结合与 Thr172 去磷酸化保护的定量动力学、AMPK 对 mTORC1（经 TSC2/Raptor）与脂合成（ACC、SREBP）的交叉调控系数、运动/禁食/二甲双胍/水杨酸等不同输入在同一节点上的整合权重，以及组织（肝、肌、脂肪、肿瘤）间差异如何嵌入统一模型。

## 四、预期贡献与应用场景、生产工艺

- **2 型糖尿病与代谢病**：AMPK 激活改善肝糖输出、增加肌肉葡萄糖摄取、降低肝脂，是二甲双胍、噻唑烷二酮（部分）与新一代直接 AMPK 激动剂（如 AICAR、MK-8722 等）的共同机制靶点；为肥胖、脂肪肝（NAFLD/MASLD）、胰岛素抵抗提供药物开发节点。
- **运动与健康代谢**：AMPK 介导耐力训练的 GLUT4 上调、线粒体生物发生（PGC-1α）与脂肪酸氧化适应，解释「运动获益」的分子基底，服务运动医学与代谢健康干预。
- **肿瘤抑制与代谢重编程**：LKB1 缺失见于多种散发肿瘤，AMPK 抑制 mTORC1、限制合成代谢，是连接代谢应激与肿瘤抑制的节点，为 LKB1/AMPK 缺陷肿瘤提供合成致死与代谢靶向思路。
- **工艺/研究要点**：AMPK 活性以 α-Thr172 磷酸化与 ACC-Ser79 磷酸化（p-ACC）为通用 Western 生物标志物；体外以重组人 αβγ 三聚体、AMP 与底物（SAMS 肽/ACC 片段）测激酶活性；上游用纯化 LKB1:STRAD:MO25 复合体或 CaMKKβ 磷酸化激活；细胞层面用 AICAR、二甲双胍、寡霉素、收缩/缺氧等应激与 p-AMPK/p-ACC 读数；动物模型用肝/肌特异性 LKB1 或 AMPK 亚基敲除小鼠验证糖脂表型。

## 五、局限与风险

- 「有望获奖」为公开热度与影响力选题判断，不预测获奖、非原创成果；本仓未检索到可公开核实的正式诺奖提名记录，提名保密 50 年。
- **认可边界（非诺奖）**：Hardie 获 2008 年卡罗林斯卡学院 Rolf Luft 内分泌与代谢奖、2010 年英国生物化学学会 Novartis 奖章、2015 年美国生理学会 Solomon Berson 杰出讲座、2023 年生物化学会 Sir Philip Randle 讲座；当选英国皇家学会（2007）。本方向**未获** Gairdner、Wolf、Clarivate 引文桂冠或科学突破奖背书。
- **划界**：区别于 1992 年 Sutherland（cAMP 第二信使）、1998 年 Furchgott/Ignarro/Murad（NO）、2001 年胰岛素信号相关与已覆盖的 mTOR（mTORC1 为 AMPK 下游靶之一）、已覆盖的瘦素/胃饥饿素/GLP-1 等外周激素；AMPK 是细胞内能量电荷（AMP:ATP）感受器，而非激素受体或第二信使系统；LKB1 仅为 AMPK 13 个相关激酶（ARKs）的主激酶，LKB1 的肿瘤抑制效应是否完全经 AMPK 介导仍有争议。
- 直接 AMPK 激动剂的全身毒性（心肌、糖酵解失控）与组织选择性尚未解决；AMPK 在不同组织的双向/条件效应（促或抑肿瘤）仍存争议；二甲双胍除 AMPK 外还经线粒体呼吸链复合物 I 等多条途径起效，通路归属未完全闭合。
- 信号通路类工作竞争者众多、归属分散，诺奖是否授予及是否拆分（Hardie 与 Alessi、Shaw/Cantley）存在不确定性；Hardie 迄今未获诺贝尔生理学或医学奖。
- `candidateStatement` 占位 True、`sorry` 未证，云端无 Lean/Mathlib，不保证 `lake build`。

## 六、关键资料 References

- Hawley S. A., Boudeau J., Reid J. L., Mustard K. J., Udd L., Mäkelä T. P., Alessi D. R., Hardie D. G., *Complexes between the LKB1 tumor suppressor, STRAD alpha/beta and MO25 alpha/beta are upstream kinases in the AMP-activated protein kinase cascade*, J. Biol. 2:28 (2003), DOI 10.1186/1475-4924-2-28, PMID 14511394: https://doi.org/10.1186/1475-4924-2-28
- Shaw R. J., Lamia K. A., Vasquez D., Koo S.-H., Bardeesy N., DePinho R. A., Montminy M., Cantley L. C., *The Kinase LKB1 Mediates Glucose Homeostasis in Liver and Therapeutic Effects of Metformin*, Science 310(5754), 1642–1646 (2005), DOI 10.1126/science.1120781: https://www.science.org/doi/10.1126/science.1120781
- Hardie D. G., Hawley S. A., Scott J. W., *AMP-activated protein kinase – development of the energy sensor concept*, J. Physiol. / historical review (PMC1817788): https://pmc.ncbi.nlm.nih.gov/articles/PMC1817788/
- Hardie D. G., *AMP-activated protein kinase — a journey from 1 to 100 downstream targets*, Biochemical Journal 479(22), 2327 (2022): https://portlandpress.com/biochemj/article/479/22/2327/232102
- Steinberg G. R., Hardie D. G., *New insights into activation and function of the AMPK*, Nature Reviews Molecular Cell Biology (2022): https://www.nature.com/articles/s41580-022-00547-x
- University of Dundee 官方人物页（Hardie 生平、荣誉清单、AMPK 定义）: https://www.dundee.ac.uk/people/grahame-hardie
- Royal Society, Professor Grahame Hardie FRS（AMPK 能量感受器、运动激活、二甲双胍/水杨酸）: https://royalsociety.org/people/grahame-hardie

## 七、仓库结构

- `README.md`：本中文摘要（研究背景、里程碑、待解命题、预期贡献、局限与风险、References）。
- `README.en.md`：与中文章节逐条对齐的英文摘要。
- `Topic.lean`：Lean 4 开放命题占位 stub（`candidateStatement : Prop := True`；`theorem candidate := by sorry`）。
- `lakefile.toml`：Lake 构建配置，`defaultTargets` 与 `lean_lib` 名为 `NobelDaily`。
- `lean-toolchain`：固定工具链 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore`：忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`、`/.lakebuild`。
- `CHANGELOG.md`：0.1.0 初始条目（中英双语）。

## 许可证

本仓库采用 Apache-2.0 许可证。档案仅记录公开信息，不构成获奖预测，不代表原创科研成果。
