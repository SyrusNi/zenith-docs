---
title: 实验产物（Beta）
description: 使用 Zenith SDK 上报参数、训练指标和产物引用，在实验 project 中比较曲线、共享结果并恢复未同步数据。
---

# 实验产物（Beta）

**实验产物**把脚本上报的参数、指标、摘要和产物引用整理为 **project → runs**。你可以在同一 project 中比较多次实验，并向指定同事分享结果。已有训练日志不会自动转换成曲线，需要先在脚本中接入 SDK。

| 项目 | 说明 |
| --- | --- |
| 界面路径 | 个人侧栏 **我的训练任务** 下方的 **实验产物（Beta）** |
| 上报来源 | 已初始化且有上报权限的 CPU/GPU 开发机，或由 Zenith 提交、支持实验上报的训练任务 |
| 本地环境 | Python 3.10+ 虚拟环境，安装当前站点提供的 Zenith SDK |
| 查看范围 | 自己创建的实验 project，以及创建者明确向你分享的 project |

这里的 **实验 project** 用于整理实验记录，与管理成员、卡时和存储的[资源项目](/projects/overview)分别管理。一个开发机或训练任务可以产生多个 run；每个 run 有独立的 Zenith run ID。停止或删除来源机器、结束训练任务，不会删除平台已经接收的实验记录。

## 安装 SDK

先按 [CLI 快速上手](/guide/cli-quick-start)安装并登录 Zenith CLI。在已初始化的开发机上，激活用于训练的 Python 虚拟环境，再安装：

```sh
python3 -m venv .venv
. .venv/bin/activate
zenith sdk install wandb
```

已有虚拟环境时直接激活它，不必重复创建。也可以用 `zenith sdk install wandb --python /path/to/venv/bin/python` 指定环境。命令从当前站点获取 SDK，并校验签名和文件摘要；站点尚未提供 SDK 时，请联系平台管理员确认开放情况。

该 SDK 的发行包名是 `zenith-wandb`，在脚本中使用 `import wandb`。它支持常用的参数和标量指标上报接口。已安装官方 `wandb` 或其他同名模块的环境，请另外创建虚拟环境；安装器不会自动替换这些模块，也不会修改系统 Python。

训练任务需要在运行镜像或可用的持久化虚拟环境中**预先安装 SDK**，并使用兼容的 Platform、Slave 和 CLI。不要假设在开发机系统盘里临时安装的软件会自动进入训练镜像。训练环境还需要支持 Ed25519 签名的 OpenSSL 3；开发机上报使用已安装的 Zenith CLI 自动处理身份。

## 上报第一次实验

将下面的 `dir` 替换为自己已经挂载的持久化目录，再把 `run.log` 放入实际训练循环：

```python
import wandb

with wandb.init(
    project="vision-baseline",
    name="first-run",
    dir="/path/to/persistent/experiments",
    config={"learning_rate": 0.001, "batch_size": 32},
) as run:
    print(f"Zenith run ID: {run.id}")
    for step, loss in enumerate([0.8, 0.5, 0.3]):
        run.log({"train/loss": loss, "validation/accuracy": 1 - loss}, step=step)
    run.summary["best_accuracy"] = 0.7
```

- `project` 使用自己名下的实验 project 名称；不存在时会创建为仅自己可见。也可以指定自己拥有的现有实验 project ID。仅被分享的 project 不允许写入。
- `config` 保存实验参数；`run.log` 上报有限数值的标量指标，`step` 应随训练进度递增。同一步的多个指标可放在同一个字典里。
- `name` 便于识别，`run.id` 是平台自动生成的标识。每次成功的新 `wandb.init()` 默认创建新的 run；重试同一次尚未完成的初始化不会额外创建记录。
- `dir` 保存待同步数据，也可以通过 `WANDB_DIR` 或 `ZENITH_EXPERIMENT_DIR` 指定。请使用支持文件锁和 SQLite 的持久存储，保留该目录供恢复使用。

凭据由当前来源自动获取。个人 API Token 不能单独代替开发机或训练来源身份；不要把 Token、私钥或签名链接放进参数、摘要或产物引用。开发机需要当前有效的 `experiments:write` 机器权限，配置入口见[机器 CLI 权限](/guide/cli-workflows#个人管理机器-cli-权限)。

分布式训练仅由主进程（通常为 rank 0）初始化并上报同一个 run，其他进程不要重复初始化它。已有官方 W&B 脚本需核对使用的接口：媒体、Table、Histogram、`watch`、Sweeps 和文件上传等功能尚不支持，不能把 SDK 当作完整的官方客户端替换。

## 查看和比较曲线

1. 打开 **实验产物（Beta）**，按 **我创建的**、**我参与的**、**我收藏的** 或 **全部** 找到实验 project。“全部”只包含当前允许你查看的 project。
2. 打开 project。工作区首次加载时会选中首屏 run 并展示常见指标；也可以点击 run 名称单独查看。
3. 勾选要比较的 run，通过 **显示指标** 添加或移除图表。同一 run 在列表和曲线中保持相同颜色，切换页码或工作区/表格视图会保留选择。
4. 使用 **Runs** 查看完整记录表，在下方查看参数、最新值、产物引用及 **Run 详情与同步状态**。
5. 点击某张图表的 **CSV**，导出所选 run 对应指标的完整历史。图上曲线可能抽样显示，CSV 会逐页读取完整历史。

对比数量没有固定的四条上限。某个 run 没有上报所选指标时，不会被当成数值 0；某条曲线读取失败时，可单独重试，已成功的曲线仍可查看。上报状态与云端训练任务状态分别展示，不能只根据曲线停止更新来判断训练已经结束。

## 整理、共享与收藏

创建者可通过 **创建 project** 或 **管理 project** 设置名称和可见人。脚本中指定自己名下的 project 名称，也会自动归组。

**添加 run** 可把自己尚未归组的记录加入 project。每个 run 同时只属于一个实验 project；移除关联会保留记录，之后仍可重新整理。

分享后，可见人能够读取这个 project 的曲线、参数、摘要和产物引用；不会因此获得开发机或训练任务操作权、日志权限或文件访问权。分享不授予上报权限。取消分享后，对方会失去该 project 的查看权限；收藏也不会绕过可见范围。

## 记录模型或 checkpoint 的位置

先用训练代码把文件保存到有权限访问的持久存储，再在活动 run 中记录引用。例如：

```python
from pathlib import Path

checkpoint = Path("/path/to/persistent/checkpoints/model.pt")
run.log_artifact_reference("checkpoint", checkpoint.resolve().as_uri())
```

引用只记录位置，**不会上传或备份文件，也不会授予文件访问权限**。停止或删除机器前，仍需自行确认模型和 checkpoint 已保存在持久存储中。

支持 `file`、`s3`、`oss`、`tos`、`gs` 和 `https` URI，必须包含路径。不要填写用户名、密码、查询参数、片段或预签名下载链接。本地路径推荐用 `Path(...).resolve().as_uri()`，自动处理空格、中文和保留字符的编码。

## 续接已有 run

保留原来的 Zenith run ID，在有权限的来源上显式续接：

```python
import wandb

with wandb.init(
    project="vision-baseline",
    id="替换为原 Zenith run ID",
    resume="must",
    dir="/path/to/persistent/experiments",
) as run:
    run.log({"train/loss": 0.15})
```

`resume="must"` 和 `resume="allow"` 都需要已经存在且允许续接的 Zenith run ID，不能用自定义 ID 新建记录。原 run 的 project、所有者和参数必须兼容；跨来源续接需要原写入者已经结束，或等待其写入租约到期。同一个 run 不应被多个进程同时写入。

**续接实验上报不会恢复模型 checkpoint、优化器或数据加载进度**，这些仍由训练代码负责。

## 断网、退出与补传

SDK 先把数据写入 `dir` 下的本地缓存，再批量同步。`run.sync()` 可在不中止 run 的情况下同步已提交数据；`run.finish()`、上下文退出和正常进程退出会尝试完成同步。同步失败时会报告错误并保留缓存，强制终止进程则无法保证执行退出处理。

网络恢复后，使用 SDK 输出的**具体缓存目录**补传：

```sh
python -m wandb sync /path/to/persistent/experiments/zenith-wandb/cache-id --resume
```

补传会重新验证当前来源并续接原 run，不会把另一个账号或任务的权限带过来。若上次结束记录仍待同步，先补传，再继续使用同一 run ID。必要时可在另一台有权限的来源上显式恢复，但原写入者须已结束或租约到期。

只存在于本地、尚未被平台接收的数据，无法从已经删除的容器文件系统中找回。训练进程可能重启时，还应将 `ZENITH_EXPERIMENT_IDENTITY_DIR` 设为自己私有的持久目录；不要与共享实验数据混放，也不要删除后重复使用已经消耗的初始化材料。

## 没有曲线时检查什么

| 现象 | 下一步 |
| --- | --- |
| 没有 project 或 run | 确认脚本实际执行了 `wandb.init`，检查输出的 run ID、站点和当前账号；仅有训练日志不会生成记录 |
| SDK 无法安装 | 确认 Python 3.10+ 虚拟环境、CLI 登录和站点的 SDK 开放情况，检查是否已经安装其他 `wandb` 模块 |
| 上报被拒绝 | 核对来源运行状态、所有权和机器 CLI 权限；停止、删除或权限被收回后，旧凭据不能继续上报 |
| 指标不存在 | 检查是否调用 `run.log`、指标名是否一致；缺失指标不会自动填零 |
| 最后上报时间没有更新 | 检查脚本错误和本地 `run.sync_status`，保留缓存并在网络恢复后补传；平台无法获知尚未上传的本地积压 |
| 某条曲线或导出失败 | 在对应图表重试；切换账号或失去 project 可见权限后，原查询不能继续读取 |
| 页面提示采集未启用 | 已保存的记录仍可见，页面会暂停历史曲线读取；新接入或后续上报需等待当前站点开放 |

需要协助时，提供站点、实验 project、Zenith run ID、发生时间和脱敏错误。凭据、私钥和完整缓存内容留在自己可控的存储中。
