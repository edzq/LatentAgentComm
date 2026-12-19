# Survey 更新评估（2026-12-19）

## 结论与已有定位

建议做一次实质更新，覆盖 2026-09-19 至 2026-12-19，并补查旧截止日前遗漏的工作。这是初步检索和更新评估，不是已完成的系统综述；原 README 的 42 篇计数尚未重新逐条核验，本次不改写其 verified/cutoff 声明。

本地 README 与 Survey/main.tex 的定位一致：研究 LLM agents 之间通过 embeddings、hidden states、KV caches、模态接口和临时权重更新传递信息。核心价值是区分语义通信、系统缓存复用与单模型 latent reasoning，并比较 context visibility、异构对齐、fusion、拓扑、训练成本、字节成本与因果证据。已有稿件并非只有 paper list，而是 evidence map。

Git 中最近两次提交均在 2026-09-18；README 和 TeX 也明确使用这个截止日。Survey 目录目前未被 Git 跟踪。README 中 data/、docs/、scripts/ 等是规划目录，当前并不存在。TeX 的 bibliography 指向 references，但目录里没有 references.bib，ZIP 也只有 main.tex；现有材料不足以正常生成完整参考文献。

## XKV 前向引用线索

[mlsanity 的 XKV 页面](https://mlsanity.com/paper/2608.20617/)在本次搜索结果中列出截至 12 月 15 日的 7 篇 citing papers：LatentPort、Swarm Telepathy、LatentCommBench、SYNC、LatBridge、Civil-Relay 和 PreLat。这是单一第三方索引的收录数，不是完整引用总数，也不能据此计算九月至今增长量。

这 7 篇的存在与主题均已用下表的 arXiv 页面交叉核对。直接引用关系尚未全部逐篇核验：本次已在 LatentCommBench 的参考文献中看到 XKV 的完整条目（Liu et al., 2026, arXiv:2608.20617）。不要把“被引用”“作为实验基线”“独立复现”“直接扩展”混成一类。

## 优先阅读清单

除 LatentCommBench 检查了正文与方法表，以下主要基于论文官方摘要与元数据作初筛，不代表完成全文方法审查。性能结果均为作者在各自设置中的报告。

| 工作 / 首发日期 | 为什么影响本 survey | 初步处理建议 |
|---|---|---|
| [LatentPort](https://arxiv.org/abs/2609.25053), 09-07 | 不只转移 attention KV，还转移 hybrid 模型的持久 recurrent/convolution state | 旧截止日前遗漏；先放状态迁移边界。仅一个架构匹配模型对、teacher-forced continuation，不能据此认定 sender-private 语义通信 |
| [CacheBack](https://arxiv.org/abs/2609.32046), 09-25 | receiver 提供信息需求，用于筛选与压缩 sender 状态 | 核心方法候选；新增 receiver conditioning 轴，区分反馈式筛选与 XKV 的双缓存联合建模 |
| [Swarm Telepathy / SwaT](https://arxiv.org/abs/2610.15095), 10-10 | cross-family、prefill-free KV transfer；包含 VLM 到 text-only receiver 的设置 | 核心候选；比较 receiver 是否需要 prefill、支持的模型几何、映射训练与完整时延 |
| [SYNC](https://arxiv.org/abs/2610.19696), 10-14 | sender 传共享符号索引，receiver 用自身词方向写入 hidden states | 边界/混合接口；线上 payload 是离散索引，不能直接按连续消息纳入原定义 |
| [LatBridge](https://arxiv.org/abs/2610.27813), 10-20 | 模型替换后复用共享 Bridge 与未变接口 | 核心候选；将 model replacement、接口复用和增量接入成本纳入 alignment 讨论 |
| [LatentLens](https://arxiv.org/abs/2611.31582), 11-23 | 固定 agent harness 后隔离 latent interface 的贡献，诊断 realignment、信息可访问性与传播 | 因果评测部分重点；正负结果必须限定到被测方法与模型设置 |
| [Civil-Relay](https://arxiv.org/abs/2611.40679), 11-30 | VLM→LLM 的视觉语言分布差异；用视觉条件下的 planning cache 改进通信 | 核心候选；区分 prefill states 和生成规划后的 states，计入规划 decode 成本 |
| [LatentCommBench](https://arxiv.org/abs/2612.03355), 12-02，v2 12-12 | 统一 shared-input/private-evidence 设置、single/text anchors、latency/payload 与机制诊断 | 必须更新。其 7 个被测方法是 LatentMAS、KITE、KVComm、CacheBack、C2C、DenseComm、Draft-KV；XKV 出现在相关工作中，不在这 7 个方法中 |
| [PreLat](https://arxiv.org/abs/2612.02983), 12-02，v2 12-07 | question-conditioned prefill→latent slots→receiver soft tokens；private evidence、消息交换控制及未联合训练的模型对 | 必须更新；为“有条件的正面证据”提供对照，核查 sender adapter、蒸馏文本基线、配对增益与接入成本 |
| [Lossless but Meaningless](https://arxiv.org/abs/2612.28783), 12-17 | 用 causal ablation、decodability、attention utilization 区分保留信息与可用信息 | 因果评测重点；非常新的 preprint，结果不外推到所有 latent channels |

## 正文应怎样更新

1. **保留主框架，更新经验结论。** 不再笼统说缺少共同 benchmark；改为已有统一评测尝试，但覆盖模型、方法、任务和设置仍不完整。LatentCommBench 的负面结论不等于它实验否定了 XKV。
2. **把“何时有效”作为主线。** 并列整理正面方法报告、控制实验和负面诊断，至少区分 shared-input 与 private-evidence、训练与免训练、训练匹配的文本基线、receiver 信息需求与模型能力差异。PreLat 的正面报告与 LatentCommBench 的负面报告不是同条件下的直接矛盾。
3. **增加 receiver conditioning 与接口生命周期。** 比较 sender-only、显式 receiver-query feedback、joint sender/receiver state；比较 pair-specific translator、shared hub、model-specific reader 及模型替换后的接口成本。
4. **增加消息形成阶段。** prefill-only、latent recursion、draft/planning decoding 分别计时，避免把不生成自然语言的接口都算作完全无解码成本。
5. **复核 scope。** SYNC 在线传离散符号，LatentPort 主要展示推理状态迁移；二者拓宽地图，但不应机械增加 core semantic methods 数量。
6. **用证据矩阵补充 E0–E7 梯子。** 文本胜出、效率匹配、mismatch control、private information、独立复现是不同维度，未必构成严格包含关系；未报告与检验后无效应需要分开。

## 建议实施顺序

先恢复完整 bibliography，建立机器可读 paper records 和按具体论断记录的证据表；以 XKV citing papers 为第一轮入口，再对 C2C、LCF、LatentMAS、Interlat 和既有 survey 做前向/后向滚雪球检索。追加 KITE、Draft-KV 等由 LatentCommBench 暴露的新线索，避免只沿自身论文引用图产生覆盖偏差。

每条记录至少保存 primary URL、版本、日期、引用关系核验状态、是否实验比较 XKV、context visibility、训练条件、payload 字节、时延口径、mismatch/random/zero/self controls、正文证据位置和检索日期。完成全文筛选后，再同步更新 README 计数、TeX 方法表、经验结论与 cutoff。

本次只新增这份评估文件，未将初筛候选自动写入已验证语料，也未修改原稿或创建提交。
