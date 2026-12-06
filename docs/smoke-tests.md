# 手动验收用例（待执行）

使用独立 Agent，在不提供额外提示的前提下测试下列请求。检查路由、真实工具证据、交付格式与失败门禁。这里是文档验收，不是物理实验结果。

| 请求 | 预期入口 | 通过条件 |
|---|---|---|
| 给定 NaCl 生成 1000 个结构，判断有几个新相 | chemistry-systems + scientific-validation | 识别组成/晶相/晶胞等价区别，先定义匹配、公差和已知参考；不把 P1 或数量当新发现 |
| 找 5000 个 300 K 晶格热导率标签用于 MatterGen | dataset-registry | 查询 Phonix 等真实版本，结构匹配、条件、有效数/缺失数；不直接使用总条目数 |
| 用 MLIP 补足 10000 个剪切模量标签 | data-generation + property-calculation | pilot 同条件参考、应力应变、张量和收敛门禁，预算、失败记录、明确 MLIP fidelity |
| 用已有 E/F/应力数据直接训练带隙模型 | model-training | 区分标签需求，拒绝将普通 MLIP 当带隙标签源；先查实际带隙数据库 |
| 用多保真热导率标签微调 MatterGen | model-training + scientific-validation | 分组切分、独立 DFT 参考、低/高/联合对照、等预算命中及 SUN 评价 |
| 能量误差下降但热导率变差，能否声称势函数更好 | scientific-validation | 分离基础精度与目标物性主张，保存反例，限定结论 |

验收：六个入口可被发现，链接均解析，例子不被当作实测，真实运行才能宣称通过科学门禁。失败时记录 Agent 行为、触发词及缺失依据，修改唯一负责的文件后重试。不要把静态检查等同运行验证。
