# 物性计算方法路由

| 目标 | 方法/后端 | 必查门禁 |
|---|---|---|
| 平衡结构 | MLIP 或 DFT，ASE/atomate2 | 最大力、残余应力、优化收敛；与参考晶相匹配 |
| 形成能/凸包能 | DFT 或经校准的 MLIP；pymatgen PhaseDiagram | 同理论级别/能量参考、竞争相覆盖、按原子归一化；0 K 稳定性不等同可合成 |
| 体积模量 | EOS 或弹性张量 | 体积采样、应变范围、拟合残差、压力和结构状态 |
| 剪切/弹性 | 小应变→应力→Cij→Voigt/Reuss/Hill | 紧弛豫、应变收敛、张量对称性、应力符号/单位、适当力学稳定判据 |
| 谐波声子 | Phonopy/DFPT；DFT 或 MLIP 力 | 超胞与位移收敛、完整 q 网格、ASR、极性材料 NAC、虚频诊断 |
| 晶格热导率 | Phono3py：位移构型→力→FC2/FC3→BTE；或 MD Green–Kubo/NEMD | 温度、超胞/q 网格、相稳定、散射项、统计误差；MLIP 力常数精度；明确晶格/总热导 |
| 热膨胀 | QHA 或 NPT MD | 体积与温区、自由能模型/统计误差、相变适用性 |
| 迁移能垒 | CI-NEB，ASE/DFT | 起终态弛豫、路径/图像数、力收敛、不同迁移路径及缺陷浓度 |
| 扩散系数 | MD→MSD 长时区间拟合 | 足够跳跃、时间/尺寸/多种子、维度和置信区间；去漂移、展开坐标 |
| 离子电导率 | MSD/Nernst–Einstein 或电流相关 | 区分自扩散与集体相关、离子数密度与电荷、温度 |
| 缺陷形成能 | DFT 或适用 MLIP | 化学势、超胞、缺陷电荷态、费米能级/有限尺寸修正（带电 DFT）；MLIP 不默认支持电荷态 |
| 带隙/磁矩/电子输运/介电 | 电子结构 DFT/DFPT、Boltzmann 输运等 | 泛函、SOC、磁态、k 网格、电子输运假设；普通 MLIP 不直接提供 |

## DFT 参考协议

“高精度 DFT”须明确目标物性和误差容限，选泛函、赝势、ENCUT、k 网格、SCF/力/应力阈值及磁性/DFT+U/SOC 等；对目标量而非只对总能验证收敛。记录版本、输入文件和原始输出。DFT 仍是近似，实验与理论的物相/温压/样品差异需要说明。

## 实现来源（按分支读取）

- [MP methodology](https://docs.materialsproject.org/methodology/materials-methodology)（稳定性、弹性、电子结构等方法）；[VASP Wiki](https://www.vasp.at/wiki/)（计算参数和收敛）；[ASE](https://ase-lib.org/)（计算器、优化、NEB）。
- [atomate2](https://materialsproject.github.io/atomate2/)；[MLIP ElasticMaker](https://materialsproject.github.io/atomate2/reference/atomate2.forcefields.flows.elastic.ElasticMaker.html)（应力-应变工作流）。
- [Phonopy](https://phonopy.github.io/phonopy/)；[Phono3py workflow](https://phonopy.github.io/phono3py/workflow.html)；[pypolymlp 接口](https://phonopy.github.io/phono3py/pypolymlp.html)。
- [LAMMPS thermal conductivity howto](https://docs.lammps.org/Howto_kappa.html)；[AtomisticSkills phonon skill](https://github.com/learningmatter-mit/AtomisticSkills/blob/main/.agents/skills/mat-phonon/SKILL.md)（后端选型和基准对照；具体模型需实测）。
