# LibraryTS 教程验证记录

本文件依次记录 LOF（2026-10-28）和 Isolation Forest（2026-11-26）两个教程的实测结果。
下文 LOF、Isolation Forest 两节的原始验证基于 `904bb757`；提交前已在当前 main 上重新执行，结果见下一节。

## 当前 main 复验（2026-11-26）

分支已 rebase 到 NetManAIOps/sktime main `895a58e`，教程提交为本分支 HEAD。
新 main 的 `PyODDetector` 实现了 `transform_scores`，即 `estimator_.decision_function(X)`（对同一批拟合点重新评分）；
LibraryTS runner 优先使用该接口，所以 **完整 CLI Benchmark 的 AUC 现在来自 `transform_scores`**，不再是 `decision_scores_`。
两个 Notebook 已同时报告“训练分数 `decision_scores_`”和“CLI `transform_scores`”两种 AUC。

| 范围 | 分数来源 | LOF ROC-AUC | IForest ROC-AUC |
|---|---|---:|---:|
| 固定单序列 TS100 | 训练分数 `decision_scores_` | 0.843473 | 0.969641 |
| 固定单序列 TS100 | CLI `transform_scores` | 0.835808 | 0.969641 |
| 完整 YAHOO（364 条有效 AUC / 367 条，序列均值） | CLI `transform_scores` | 0.735836 | 0.812915 |

完整 YAHOO 的 P/R/F1（包装类 `predict`，序列均值）：LOF 0.038311 / 0.509939 / 0.064246；IForest 0.041504 / 0.611253 / 0.068104。

- LOF：PyOD 包装类采用 novelty 重新评分，两种分数在单序列上最大相差 0.844，因此 CLI AUC 与旧路径的 0.737156 不同；P/R/F1 不受影响。
- IForest：两种分数完全一致（差值 0）。完整 AUC 0.812915 与 `904bb757` 上的 0.816004 的差异来自 CLI 训练不固定随机种子，不是分数口径变化。
- 四次清洁内核执行均为 `status=ok`、0 错误输出：LOF 教学 35.2 s、完整 338.7 s（train 76.49 s，run 39.41 s）；IForest 教学 36.2 s、完整 357.8 s（train 120.33 s，run 42.82 s）。

## LOF

验证日期：2026-10-28。运行 ID：`20261028T063601Z`。
目标仓库：NetManAIOps/sktime；代码基线：`904bb75717d5f83e9d8177affae2113c9ee3f6b3`。
Notebook 属于本次新增文件，基线 SHA 标识被调用的项目实现；执行记录另存 Notebook source SHA-256。

## 查重与新增范围

解析当前 main 的 75 个 Notebook，仅搜索 source 单元，没有 LOF 专用教程命中。
核对可见公开分支、全部 4 条公开 PR 和唯一未合并 PR #4 的 diff；#4 为 Hurst 教程，与本例不同。
通用检测、数据类型、课程 Benchmark 案例提供结构参考，没有发现强制统一教学模板。
因此新增 `examples/libraryts/` 及轻量模板，作为待维护者审阅的提案。
匿名 REST API 限流后使用公开 GitHub 页面和 git refs；私有内容不在核查范围内，飞书当前状态未核对。

## 环境与数据

Linux 6.11 / aarch64，Python 3.12.3，ARM Cortex-X925 / Cortex-A725，20 个逻辑 CPU，
物理内存 119.70 GiB。使用独立虚拟环境，
OMP/OpenBLAS/MKL 各限 1 线程，CPU 运行；数据和模型所在的 home 目录为网络文件系统。
已检查 `sktime.__file__` 指向当前 fork，`pip check` 通过。

实际版本：numpy 2.1.3, pandas 2.3.3, scipy 1.15.3, scikit-learn 1.7.2, pyod 3.6.5, sktime 0.40.1, scikit-base 0.13.2, numba 0.62.1, matplotlib 3.10.8, nbformat 5.11.1, nbclient 0.11.0, nbconvert 7.17.2, ipykernel 7.4.0, torch 2.14.0+cpu, typer 0.27.2, rich 15.0.0。

LOF 自身无需 PyTorch，但当前注册表扫描会导入 DevAD CLI/模型模块。
首次完整模式因缺少 `typer` 停在算法发现；继续阅读导入链确认还需 `rich` 和 `torch`。
补装仓库匹配的 CPU 依赖后，重新从清洁内核执行，未修改注册表或算法实现。
失败尝试保留为 `full-01`；成功完整尝试为 `full-02`。教学最终版本为 `teaching-02`。

数据来自 [TSB-UAD 官方项目](https://github.com/TheDatumOrg/TSB-UAD) 的旧版 Public 数据包。
包大小 241,054,409 字节，SHA-256：
`ff4aa83a5a111835d410d962152e8dbebcda1039b778bae45b6b9c3f46dd49a1`。
YAHOO 共 367 条、572,966 点；364 条有两类标签，3 条全正常。
各文件均核对两列格式、有限数值和 0/1 标签，逐文件哈希保存在运行清单。

教学序列在拟合前按文件名排序和长度/标签规则选定：
`YahooA3Benchmark-TS100_data.out`，1,680 点、10 个异常。
SHA-256：`ac3f7814454389d5c34ef6cb1c298d9a2f8448e75c0dbaab2a0fa6e9621f77b0`。
没有按指标选择序列。参数固定为 `n_neighbors=20, contamination=0.1`；LOF 不提供随机种子参数。

## 四组数值分别报告

| 范围 | ROC-AUC | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| 外部 TSB-UAD 参考（窗口协议） | 0.86 | — | — | — |
| 仓库历史完整结果（2026-09-29，非本次执行） | 0.737155726001 | — | — | — |
| 本次完整 YAHOO，364 条有效 AUC / 367 条 | 0.737155726001 | 0.038311459236 | 0.509938821113 | 0.064245588726 |
| 本次固定单序列教学 | 0.843473053892 | 0.045454545455 | 0.600000000000 | 0.084507042254 |

单序列 AP=0.435891300259；TP=6、FP=126、FN=4、TN=1544。
完整 AUC 为有效序列 AUC 算术均值，P/R/F1 为全部序列各自指标的均值，均非逐点池化结果。
当前完整 AUC 与外部参考差 -0.122844273999，仓库绝对容差为
0.15，容差判定为 `True`。
这只是原有判定规则，不表示原始幅值与窗口参考协议等价。未修改容差，未添加性能达标断言。

## 输入、分数和标签审计

- 对全部 367 个持久化模型检查底层拟合矩阵：形状均为 `(n, 1)`，数值和顺序与各自原始文件完全一致。
  没有滑动窗口、标准化或分数 min-max；没有把另一组等长样本当作训练样本。
- `transform_scores` 在本实现抛出 `NotImplementedError`；没有进入 DevAD 分支。
  runner 实际读取 `estimator_.decision_scores_`，等于 sklearn `-negative_outlier_factor_`。
  全部序列连续分数有限，无二值预测回退。
- 包装类的稀疏 `ilocs` 由 PyOD novelty 重新评分后阈值化产生；AUC 则使用训练分数。
  单序列训练标签 168 个、包装类报警 132 个，36 个位置不同；不是同一组标签。
  图中分开画训练分数与重新评分，阈值标注各自用途。
- 独立加载全部模型重新计算未舍入指标，与 CLI aggregate 在绝对误差 `1e-12` 内一致。
  CLI 逐序列表保留 6 位小数，Notebook 对该表与 aggregate 的数值核对容差为 `1e-6`。
- 当前 main 已把旧 settings 的窗口描述修正为原始幅值，并说明与外部参考的差异。
  source locator 仍写 F=0.62，而官方 TSB-UAD LOF/YAHOO 表为 F=0.11；本例不引用不一致的 F 值。

源码位置：[`PyODLOFDetector`](../../sktime/detection/adapters/pyod.py)、
[`PyODDetector._fit`](../../sktime/detection/adapters/_pyod.py)、
[`trainer`](../../playground/trainer.py)、[`runner 的分数提取与聚合`](../../playground/runners.py)。
当前协议是逐序列拟合后对同一序列评分的离线检测；未验证在线检测或留出集泛化。

## 实测耗时

所有值为本次 `time.perf_counter()` 墙钟秒数。进程时间包含启动、读写及计算。
Notebook 墙钟包含清洁内核启动/关闭及全部单元，HTML 导出另计；不包含安装、下载或编写时间。

| 阶段 | 秒 |
|---|---:|
| 最终教学 Notebook 全程 | 16.612411 |
| 其中单序列 fit | 1.009673 |
| 其中预测与分数审计 | 0.012618 |
| 其中绘图 | 0.589101 |
| 完整模式 Notebook 全程 | 270.069626 |
| 完整模式目录发现 | 169.770535 |
| 完整 CLI train | 61.533868 |
| 完整 CLI run（重新加载并评价） | 18.936351 |
| 完整 train + run | 80.470219 |
| CLI report | 0.608611 |
| 事后逐模型审计（不含 import） | 14.332242 |
| 轻量模板清洁内核执行 | 3.329572 |
| 初次环境安装（含下载） | 1080.995861 |
| 补装 typer / rich（含下载） | 27.988785 |
| 补装 CPU torch（含下载） | 574.549591 |
| 数据包下载 | 19.248324 |
| 仅解压 YAHOO | 8.970922 |

最初失败完整尝试全程 88.977722 秒，
停在目录发现，未执行完整训练；该时间不计入成功运行。
仓库历史 29.5 秒不属于本次时间；机器、缓存、依赖和文件系统差异使其不能直接当作性能目标。

## 验收和产物

教学和完整模式各 9 个代码单元、模板 1 个代码单元，均以 nbclient 清洁内核顺序执行，0 错误输出；
源文件和执行产物均通过 `nbformat.validate`。两张图已实际查看，确认时间轴、图例、异常区间和分数口径。
完整 CLI 的 discovery/train/run 返回 `status=ok`，全部命令退出码为 0。
Notebook 源文件清空输出，无个人绝对路径、原始数据、模型或图片 base64。

本地记录布局（不将大体积产物提交进仓库）：

```text
20261028T063601Z/
  research.md, environment-freeze.txt, lscpu.txt, timing_summary.json
  data_manifest.json, full_runtime_audit.json
  teaching-02/lof.executed.ipynb, lof.html, execution.json
  teaching-02/outputs/run_record.json, single_series_points.csv, *.png
  full-02/lof.executed.ipynb, lof.html, execution.json
  full-02/outputs/benchmark/commands.json, run.json, per_series.csv, summary.json, report.md
  template-01/lof.executed.ipynb, execution.json
```

本次完整模型 ID：`gpl-lof-tutorial-20261028T072103Z-984949e3`，保存在本地 `playground/models/`。
复现命令见 [README](README.md)，每次使用新结果目录和模型 ID；历史文件保持不变。
只验证上述服务器环境，未在 Colab 或其他操作系统验证。

---

## Isolation Forest

验证日期：2026-11-26。运行 ID：`20261126-iforest`（教学 `teaching-01`，完整 `full-01`，均一次通过）。
代码基线同上：`904bb75717d5f83e9d8177affae2113c9ee3f6b3`；环境、数据包和固定教学序列与 LOF 相同。
参数固定为 `n_estimators=100, contamination=0.1`。

### 随机性

`PyODIForestDetector` 构造器不暴露、也不向 PyOD 传递 `random_state`。
Notebook 在每次 fit 前设置 NumPy 全局种子；同一种子重复拟合得到完全相同的分数。
固定单序列上 5 个种子（0–4）的 ROC-AUC 范围为 0.9652–0.9761，报警数均为 168。
完整 CLI 不设置种子，因此完整模式中同一序列的 AUC（TS100 为 0.964042）与 Notebook 单序列值可有小幅差异。

### 数值分别报告

| 范围 | ROC-AUC | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| 外部 TSB-UAD 窗口化 IForest 参考（不同协议） | 0.62 | — | — | — |
| 外部 TSB-UAD IForest1 逐点参考 | 0.81 | — | — | — |
| 仓库历史 IForest1 完整结果（2026-10-15，非本次执行） | 0.814612 | 0.041635 | 0.608641 | 0.068145 |
| 本次完整 YAHOO，364 条有效 AUC / 367 条 | 0.816004 | 0.041523 | 0.608251 | 0.068084 |
| 本次固定单序列教学 | 0.969641 | 0.053571 | 0.900000 | 0.101124 |

单序列 AP=0.499490；TP=9、FP=159、FN=1、TN=1511。聚合方式与 LOF 相同（序列级均值）。
同一数据和评分口径下，完整 YAHOO 平均 AUC：IForest 0.816004，LOF 0.737156；单序列 IForest 0.969641，LOF 0.843473。

### 输入、分数和标签审计

- 拟合输入为 `(n, 1)` 原始幅值，没有滑动窗口、标准化或特征工程。
- AUC/AP 使用 `estimator_.decision_scores_`；P/R/F1 使用包装类 `predict` 的 `ilocs`。
- 与 LOF 不同，IForest 的训练标签与包装类预测在教学序列上 **0 处不同**（LOF 为 36 处）。

### 实测耗时

| 阶段 | 秒 |
|---|---:|
| 教学 Notebook 全程 | 99.509315 |
| 其中 import 与初始化（网络文件系统冷启动） | 78.499211 |
| 其中单序列 fit | 4.390528 |
| 完整模式 Notebook 全程 | 420.216953 |
| 完整模式目录发现 | 213.030849 |
| 完整 CLI train | 96.879111 |
| 完整 CLI run | 28.692243 |
| 完整 train + run | 125.571354 |
| CLI report | 0.761 |

教学和完整模式各 11 个代码单元，清洁内核 0 错误输出，产物通过 `nbformat.validate`。
本次完整模型 ID：`gpl-iforest-tutorial-20261126T025650Z-a1ca9585`，保存在本地 `playground/models/`。

---

## KNN

验证日期：2026-12-17。执行环境：开拓1000超算 Slurm 作业 1381468（a01 分区，x86_64 计算节点，CPU 计算），
Python 3.12.4 独立 venv，依赖版本与上文一致（pyod 3.6.5, scikit-learn 1.7.2, numpy 2.1.3, torch 2.14.0+cpu）。
代码为本分支提交 `c146b18` 所在树（经 `ea3c62a` 快照执行；Notebook 内记录的 repo SHA 为远端快照提交）。
同次运行中 LOF、IForest 单序列指标与此前 aarch64 结果逐位一致。参数：`n_neighbors=5, contamination=0.1`；KNN 为确定性算法。

| 范围 | 分数来源 | ROC-AUC | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|
| 固定单序列 TS100 | 训练 `decision_scores_` | 0.945928 | — | — | — |
| 固定单序列 TS100 | CLI `transform_scores` | 0.951557 | 0.049505 | 0.500000 | 0.090090 |
| 完整 YAHOO，364 条有效 AUC / 367 条 | CLI `transform_scores` | 0.789581 | 0.054552 | 0.556411 | 0.086897 |
| 仓库基线（2026-10-15，LibraryTS 自测，非论文值，旧训练分数路径） | `decision_scores_` | 0.797499 | 0.054552 | 0.556411 | 0.086897 |

- PyOD KNN 的 `decision_function(X)` 对拟合点重新查询时，1680 个点全部把自身返回为近邻；训练分数则排除自身。
  因此两种分数不同（单序列最大差 2.718），训练标签 168 个、包装类报警 101 个，67 处不同；P/R/F1 不受分数口径影响，与历史一致。
- `n_neighbors=1` 时 CLI 分数全为 0：CLI AUC 退化为 0.5、包装类无报警；k=5/20/50 时训练/CLI AUC 为 0.946/0.952、0.966/0.963、0.966/0.966。
- 教学 Notebook 64.8 s，完整模式 228.3 s（目录发现 196.7 s，train 13.0 s，run 6.2 s）；两者 0 错误输出。

执行后将本 Notebook 的对比图改为“每个方法一个子图、百分位排名显示”（原图中 KNN 曲线被极端值压缩而不可见），仅影响图形显示，不影响上述指标；该改动未重新执行。

## ECOD

验证日期：2026-12-17。Slurm 作业 1382058，环境同 KNN；代码为 `ea3c62a`。参数：`contamination=0.1`；ECOD 无可调参数、确定性。

| 范围 | 分数来源 | ROC-AUC | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|
| 固定单序列 TS100 | 训练 / CLI（一致） | 0.965509 | 0.047619 | 0.800000 | 0.089888 |
| 完整 YAHOO，364 条有效 AUC / 367 条 | CLI `transform_scores` | 0.802093 | 0.042431 | 0.614443 | 0.069238 |
| 仓库基线（2026-10-15，LibraryTS 自测，非论文值） | `decision_scores_` | 0.802093 | 0.042431 | 0.614443 | 0.069238 |

- PyOD ECOD 重新评分时把训练数据与输入拼接后重算经验分布；同序列重评分与训练分数最大差 8.9e-16，标签 0 处不同，完整结果与基线一致。
- `contamination` 取 0.05/0.1/0.2 只改变报警数（84/168/336），AUC 不变。
- 教学 Notebook 62.4 s，完整模式 30.6 s（目录发现命中缓存 5.7 s，train 9.2 s，run 5.0 s）；两者 0 错误输出。

### 当前协议下的完整 YAHOO 对比（CLI `transform_scores`，序列均值）

| 方法 | ROC-AUC | F1 |
|---|---:|---:|
| IForest | 0.812915 | 0.068104 |
| ECOD | 0.802093 | 0.069238 |
| KNN | 0.789581 | 0.086897 |
| LOF | 0.735836 | 0.064246 |

执行后将 ECOD Notebook 的对比图同样改为“每个方法一个子图、百分位排名显示”，仅影响图形显示，不影响上述指标；该改动未重新执行。

---

## 2026-12-30：迁移到新 main（`c800efd`）后的复核与 COPOD

上游 main 从 `7b74504` 更新到 `c800efd`，共 172 个文件，`runners.py` 新增滚动窗口、切分和 K-Fold 评估。异常检测默认仍是 `eval_mode=full`。
五个教程的提交已原样拣选到新 main 上（分支 `docs/ad-tutorials`，无冲突）。
执行环境：spark 本机（aarch64），Python 3.12.3 venv，pyod 3.6.5、scikit-learn 1.7.2、numpy 2.1.3。
通过 `PYTHONPATH` 指向本分支，Notebook 记录的 `sktime.__file__` 和 repo SHA（`0034d6a`）均已核对。

### 新 main 下的完整 YAHOO 回归（CLI `train` + `run`，367 条，364 条有效 AUC）

| 方法 | 参数 | ROC-AUC | F1 | 与上次比较 |
|---|---|---:|---:|---|
| IForest | `n_estimators=100` | 0.813418 | 0.067975 | 上次 0.812915；CLI 未固定随机种子，属正常波动 |
| ECOD | — | 0.802093 | 0.069238 | 逐位一致 |
| COPOD | — | 0.795230 | 0.066739 | 与仓库基线 0.7952 逐位一致 |
| KNN | `n_neighbors=5` | 0.789581 | 0.086897 | 逐位一致 |
| LOF | `n_neighbors=20` | 0.735836 | 0.064246 | 逐位一致 |

所有方法的 `contamination` 都是 0.1。单次 train + run 用时 63–107 s。

### 教学 Notebook 复核

- KNN、ECOD 教学 Notebook 在新 main 上重新执行，0 错误输出，单序列指标与 12-17 结果一致（KNN CLI AUC 0.951557，ECOD 0.965509）。
- 12-17 改过的对比图（每个方法一个子图，按百分位排名显示）已实际执行，各方法曲线均可见。
  TS100 周期性强，排名曲线高频振荡，真实异常的标注不够醒目。下一步考虑在异常附近放大显示。

## COPOD

验证日期：2026-12-30。环境同上，代码为 `0034d6a`。参数：`contamination=0.1`；COPOD 无其他可调参数、确定性。

| 范围 | 分数来源 | ROC-AUC | AP | Precision | Recall | F1 |
|---|---|---:|---:|---:|---:|---:|
| 固定单序列 TS100 | 训练 / CLI（一致） | 0.905569 | 0.438271 | 0.041667 | 0.700000 | 0.078652 |
| 完整 YAHOO，364 条有效 AUC / 367 条 | CLI `transform_scores` | 0.795230 | — | 0.040749 | 0.594935 | 0.066739 |
| 仓库基线（2026-10-15，LibraryTS 自测，非论文值） | — | 0.795230 | — | 0.040749 | 0.594935 | 0.066739 |

- 训练分数与 CLI 重新评分最大差 8.9e-16，训练标签与包装类报警 0 处不同（均为 168 个）。
- `contamination` 取 0.05/0.1/0.2 只改变报警数（84/168/336），AUC 不变。
- 与 ECOD 的差别：PyOD 3.6.5 中 COPOD 合并为 `max(S, (L+R)/2)`，ECOD 为 `max(S, L, R)`。即使是单列输入，两者也会不同。
  在 TS100 上两者训练分数的 Pearson 相关为 0.839、Spearman 相关为 0.856，单序列 AUC 为 COPOD 0.906、ECOD 0.966。
  完整 YAHOO 上 COPOD 比 ECOD 低 0.007。
- 教学 Notebook 约 39 s；完整模式 346 s（完整 benchmark 315 s，含目录发现）。两者 0 错误输出。
- 本次完整模式模型 ID：`gpl-copod-tutorial-20261229T175032Z-344aea8b`。
