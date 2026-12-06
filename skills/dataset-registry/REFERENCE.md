# 数据源路由表

不缓存易变化的数据量；下载时统计实际版本、条目粒度、标签交集和过滤后样本数。

| 数据源 | 粒度/域 | 可优先获取 | 注意 |
|---|---|---|---|
| [Materials Project API](https://docs.materialsproject.org/downloading-data/using-the-api/querying-data) | 无机晶体/计算条目 | 结构、形成能、凸包能、带隙、部分弹性/声子/介电/磁性等 | API key，查实际字段、origins 和任务级别；并非所有材料有物性 |
| [JARVIS-DFT](https://jarvis-materials-design.github.io/dbdocs/jarvisdft/) | 三维与低维材料 | 结构、能量、弹性、带隙、介电、压电、输运等 | 多种泛函，Γ 点声子不是完整声子谱；不同级别不可无条件合并 |
| [Phonix](https://phonix-db.org/) | 无机非金属、非磁性材料/计算记录 | 声子、部分晶格热导率 | 不同弛豫/温度/张量记录；查版本与适用范围 |
| [MPtrj](https://docs.materialsproject.org/services/ml-and-ai-applications/mptrj) | 晶体弛豫轨迹构型 | DFT E/F/应力等（查具体字段） | 同一母结构的多帧不是多种材料 |
| [OMat24](https://facebookresearch.github.io/fairchem/omat24/) | 无机非平衡构型及弛豫 | DFT E/F/应力 | 全量、抽样、不同 split 分开统计 |
| [FAIR Chemistry](https://facebookresearch.github.io/fairchem/introduction/) | OMol/OMC/OC/ODAC 等不同域 | 分子、分子晶体、催化、吸附相关标签 | 检查理论级别、电荷/自旋、任务头 |
| [Matminer](https://hackingmaterials.lbl.gov/matminer/dataset_summary.html) | 多来源专项数据 | 实验/计算物性、基准 | 部分仅有组成无结构，查看每个数据集说明 |
| [Starrydata](https://starrydata.nims.go.jp/starrydata2/) | 实验样品、温度曲线 | 热电/热学/磁性等 | 样品缺陷、掺杂、测量条件及结构对应关系 |
| [COD](https://www.crystallography.net/cod/) / [OQMD](https://oqmd.org/) / [Alexandria](https://alexandria.icams.rub.de/) | 结构或计算材料 | 已有结构及适用的计算标签 | 区分实验结构、预测结构、弛豫状态与许可 |
| [Matbench Discovery](https://github.com/janosh/matbench-discovery) | 基准 | 稳定性、结构、相关物性评估 | 固定官方版本、独立测试；不可当训练集泄漏 |

MP 查询模式：先查看安装的 `mp-api` 及 endpoint 的 `available_fields`，再用 `MPRester` 查询 `materials.summary.search(chemsys=..., fields=[...])`。对弹性/声子等查实际专项 endpoint；用 `origins`/task_id 确认计算源。保存 query、返回版本、材料 ID 和结构。不要将 API key 写入文件或日志。

数据准备示例：热导率微调首先检查 Phonix 的 300 K 晶格热导率及对应结构；按统一张量标量化方式处理，排除/标记未收敛、缺失或不稳定项。已有标签足够时先训练 DFT 基线，再计算缺口。
