# LibraryTS 教学案例

这里补充使用现有项目实现的教学案例，中文讲解、英文代码和图例。
`_template.ipynb` 是本次贡献提出的复用骨架，不代表已获维护者批准的全仓库标准。

| 文件 | 用途 |
|---|---|
| [anomaly_detection_lof.ipynb](anomaly_detection_lof.ipynb) | LOF 原理、固定 YAHOO 序列、分数审计、图表及可选完整 Benchmark |
| [anomaly_detection_iforest.ipynb](anomaly_detection_iforest.ipynb) | Isolation Forest 原理、逐点输入审计、随机性、与 LOF 同协议对比及可选完整 Benchmark |
| [anomaly_detection_knn.ipynb](anomaly_detection_knn.ipynb) | KNN 距离型异常检测：原理、两种分数口径、k 的影响及与 LOF/IForest 同协议对比 |
| [anomaly_detection_ecod.ipynb](anomaly_detection_ecod.ipynb) | ECOD 经验分布尾部概率异常检测：原理、两种分数口径及与 KNN/LOF/IForest 同协议对比 |
| [anomaly_detection_copod.ipynb](anomaly_detection_copod.ipynb) | COPOD 基于 Copula 的异常检测，讲解偏度校正、两种分数口径及与 ECOD/KNN/LOF/IForest 的同协议对比 |
| [_template.ipynb](_template.ipynb) | 12 节教学骨架；无训练或下载副作用 |
| [requirements-lof.txt](requirements-lof.txt) | 独立 CPU 环境依赖 |
| [VALIDATION.md](VALIDATION.md) | 此贡献的实测结果、耗时与限制 |

## 安装与启动

在 **NetManAIOps/sktime fork 的仓库根目录**运行。不要用 PyPI 上另一份 sktime 替代当前 checkout。
以下命令新建独立环境；若环境名已存在，请另选名称，避免升级共享环境。

```bash
python3 -m venv ../.venv-libraryts-lof
source ../.venv-libraryts-lof/bin/activate
python -m pip install -e . -r examples/libraryts/requirements-lof.txt
```

当前 fork 的全局算法发现会导入 DevAD CLI 和模型模块，因此完整 CLI 路径还需要
`typer`、`rich`、CPU 版 `torch`；这些已列入依赖文件。LOF 的拟合和评分本身不使用 PyTorch。
这是本次运行中确认的目录发现依赖，未安装整套深度学习环境，也未修改目录发现实现。
验证平台为 Linux aarch64、Python 3.12.3；其他平台需先确认对应 CPU wheel 可用。

本例使用完整旧版 TSB-UAD Public 数据包中的 YAHOO 文件集，所需目录结构为：

```text
$TSB_UAD_HOME/
└── TSB-UAD-Public/
    └── YAHOO/
        ├── YahooA3Benchmark-TS100_data.out
        └── ... (367 .out files)
```

优先复用自己的已有缓存，设置 `TSB_UAD_HOME` 指向上述父目录。
若没有数据，请先阅读 [TSB-UAD 官方 README 的下载和引用说明](https://github.com/TheDatumOrg/TSB-UAD#installation)。
旧版官方地址为 <https://www.thedatum.org/datasets/TSB-UAD-Public.zip>，不要换成 Public-v2。
2026-10-28 下载包为 241,054,409 字节，SHA-256 为
`ff4aa83a5a111835d410d962152e8dbebcda1039b778bae45b6b9c3f46dd49a1`。
可只解压 `TSB-UAD-Public/YAHOO/`。本贡献不包含原始数据或权重；代码许可证不能替代各数据源的使用条件。

```bash
export TSB_UAD_HOME="/path/to/your/tsb-uad-cache"
# Optional interactive UI; use this environment as the notebook kernel.
python -m pip install jupyterlab
python -m jupyter lab examples/libraryts/anomaly_detection_lof.ipynb
```

也可使用已安装的 nbconvert 从清洁内核顺序执行。选择一个尚不存在的目录，结果不会覆盖历史记录：

```bash
RUN_TAG="$(date -u +%Y%m%dT%H%M%SZ)"
export LIBRARYTS_LOF_OUTPUT="$PWD/outputs/lof/$RUN_TAG"
export LIBRARYTS_LOF_FULL=0
python -m jupyter nbconvert --to notebook --execute \
  --ExecutePreprocessor.timeout=600 \
  --output="lof-${RUN_TAG}.executed.ipynb" --output-dir=/tmp \
  examples/libraryts/anomaly_detection_lof.ipynb
```

默认只拟合固定序列 `YahooA3Benchmark-TS100_data.out`，不会把它称为完整 Benchmark。
选择规则在拟合前确定：按文件名排序，取长度 500–5,000 且标签有两类的第一条，然后固定文件名和哈希。
Notebook 不静默切换到仓库内置 `yahoo.csv`，也不自动下载数据。

## 完整验证

在新的结果目录中设置 `LIBRARYTS_LOF_FULL=1` 后运行同一个 Notebook。
它先核对当前目录中的算法 ID，再通过以下真实 CLI 路径训练、加载和评价全部文件：

```bash
python playground/libraryts.py train \
  --algorithm registered-anomaly_detection-PyODLOFDetector \
  --dataset tsb-yahoo --model-id UNIQUE_MODEL_ID \
  --param contamination=0.1 --param n_neighbors=20
python playground/libraryts.py run --model-id UNIQUE_MODEL_ID \
  --out /path/to/new-results/run.json --compact
python playground/libraryts.py report --from /path/to/new-results/run.json
```

Notebook 自动使用独立模型 ID，检查退出码和 JSON 状态、数据哈希、逐序列覆盖及聚合一致性，并分别记录进程耗时。
CLI 已由 LabTS 改名为 LibraryTS；`playground/labts.py` 仍是已弃用的兼容入口。
不要用 `reproduce.py --all` 覆盖仓库历史结果，也不要把历史 `reproduced` 状态当作本次运行成功。

## 评分口径

- 本配置直接输入 `(n, 1)` 原始幅值，没有滑动窗口或归一化。相关 `SubLOF` 实现不是本例。
- 训练分数 AUC 使用 PyOD `decision_scores_`，CLI Benchmark AUC 使用 `transform_scores`（以 `decision_function(X)` 对拟合点重新评分）。
- 包装类预测采用 PyOD novelty 重新评分。它与训练标签可能不同；图中分别说明阈值用途，不把此行为当作标准 novelty 泛化实验。
- 完整 AUC 为有两类标签序列的 AUC 均值；P/R/F1 为所有序列各自指标的均值。外部 0.86 使用不同窗口协议，仅作为明确标注的参考。
- 单序列指标、完整结果、历史记录与外部参考分开保存。没有性能达标的硬编码断言。

## 产物与维护

每次目录含 `environment.json`、`run_record.json`、逐点 CSV、参数观察表和两张 PNG；完整模式另有
`benchmark/commands.json`、`data_manifest.json`、`run.json`、`per_series.csv`、报告与命令日志。
训练模型只保留于本地 `playground/models/<unique-id>/`。

提交版本清除执行输出和无关元数据。完整执行 Notebook、环境 freeze、机器信息及图像放到独立本地记录目录，
避免把个人绝对路径、数据、权重和大块图片 base64 带入 PR。
新增教程应复用模板，按实际算法修改协议说明；不要复制 LOF 专属评分路径。
