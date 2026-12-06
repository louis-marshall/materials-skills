# Materials Data Hub 执行参考

本机默认镜像位于 `/data/shared_datasets/materials-data-hub`。任务提供其他位置时以任务位置为准。先读镜像的 `pipeline/README.md` 和发布清单，本机管线入口为 `pipeline/.venv/bin/materials-hub`，用 `--help` 核对当前功能。无镜像访问权限时用已提供的 manifest 或导出物，明确证据范围。

| 所需数据 | 本机入口与解释 |
|---|---|
| 已入库 E/F/S 和来源快照 | 根目录 `catalog.duckdb` 和 `releases/` 中的 MPtrj、OMat24 发布清单。记录单位和标签口径由管线说明及来源发布确定。 |
| 静态晶体、物性及二期轨迹 | `phase2/catalog.duckdb`。从 `reference_properties` 查静态物性，从 `frame_index` 查标签覆盖。OQMD 当前参考来源以清单为准。 |
| 冻结分区 | `splits/phase1-composition-v1/manifest.json` 和旁边的成员索引。导出时显式区分上游分区与冻结仓库分区。 |
| 二期候选池 | `phase2/screens/alexandria-pbe-pilot-v1/manifest.json`。候选成员参照一期分组做组成和母结构筛查，相容性按当前任务另判。 |

优先复跑清单现有统计，随后按任务过滤查询。区分「含指定元素」和「元素集合完全相同」。默认 EXTXYZ 导出的 `--element` 是单元素成员过滤，且要求 E/F/S。需要精确体系、仅 F/S 或既定成员的交付时，先查询并冻结帧 ID 清单，再用支持该成员和标签选择的导出程序写文件。核对交付 ID、标签和读取结果。未能由现有命令实现的统计、几何匹配或 checkpoint 暴露检查要单独记录实际执行情况。固定基底的严格指纹与跨基底等价、近似结构匹配分别记证据。该适配器只提供执行入口，数据用途按主 Skill 的任务与审计判断。
