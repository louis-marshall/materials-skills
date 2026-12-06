# 体系与搜索空间参考

| 体系 | 表示与关键约束 | 常见研究目标 | 数据/模型入口 |
|---|---|---|---|
| 三维无机晶体 | 晶格 L、分数坐标 X、元素 Z、PBC | 晶相、弹性、晶格热导、离子输运 | MP、JARVIS、Alexandria、OMat24；DiffCSP/MatterGen |
| 分子/聚合物 | 非周期或相应 PBC、键连通、电荷、自旋、构象 | 构象、反应、分子动力学 | OMol25；任务匹配的分子势函数 |
| 分子晶体 | 分子完整性与周期堆积、色散 | 多晶型、堆积能、力学 | OMC25；验证分子间相互作用 |
| 表面/催化 | slab、真空、表面终止、吸附覆盖率 | 吸附能、反应能垒 | Open Catalyst；表面适用势函数 |
| 缺陷/掺杂 | 超胞、缺陷类型、位点、浓度、电荷态 | 形成能、扩散、性能改性 | 缺陷专项数据；DFT/MLIP（适用时） |
| 二维/界面 | 真空、层数、堆叠/失配；二维面积/厚度约定 | 剥离、界面能、二维力学 | JARVIS-2D、专项数据 |
| MOF/多孔 | 框架、孔隙、客体、气体温压 | 吸附、选择性 | ODAC/MOF 数据；GCMC 等 |

例：Na-Cl 是化学体系；NaCl 是组成；岩盐相与高压 B2 是不同结构原型。晶体的原胞、常规胞、超胞、原点和轴变换可以是同一物理结构。空间群须由几何和元素重算，并检查公差敏感性；结构匹配也应报告公差。固定 1:1 组成生成几千个候选不等于发现几千种新材料。

- [MP: understanding structures](https://docs.materialsproject.org/methodology/materials-methodology/understanding-structures-and-properties-in-the-materials-project)（非唯一晶胞表示）。
- [pymatgen](https://pymatgen.org/)（Structure、SpacegroupAnalyzer、StructureMatcher、PhaseDiagram；按安装版本查 API）。
- [FAIR Chemistry task domains](https://facebookresearch.github.io/fairchem/introduction/)（域与理论级别）。
- [MatterGen](https://github.com/microsoft/mattergen)；[DiffCSP](https://github.com/jiaor17/DiffCSP)（使用前核对 checkpoint、支持的约束和数据域）。
