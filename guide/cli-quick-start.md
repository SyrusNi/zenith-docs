---
title: Zenith CLI 快速上手
description: 在 CPU 开发机上查看 GPU 和配额，进入临时 GPU 终端，提交训练任务并跟踪日志。
---

# Zenith CLI 快速上手

实验参数、训练曲线和模型位置的上报与查看，见[实验产物（Beta）](/workloads/experiment-artifacts)。CLI 提供 `zenith sdk install wandb`，脚本通过 SDK 上报。

在 CPU 开发机的项目盘目录里，可以开一个临时 GPU 终端，或提交一个退出终端后也会继续运行的训练任务。支持火山资源区 5 和百度资源区 10。在终端运行 `zenith --help` 查看命令分组，使用 `zenith COMMAND --help` 查看参数和简短示例。完整操作流程见本页。

## 从空白开发机安装

平台纳管的空白独占开发机也可主动请求安装，无需预先初始化、CLI、本机登记、实例 ID 或个人 Token。以受管 SSH 用户运行下列命令，将地址替换为目标平台的 HTTPS API 地址：

```sh
curl -fsS 'https://zenith.example/pt/api2/cli/install.sh' | sh
```

机器须已在平台纳管且处于运行状态，所有者已启用并具有操作权限。需要 curl、Python 3 和 Slave 已有的可信 SSH 通道；安装系统文件还需要 root 或免密 sudo。平台验证本机证明后，让 Slave 经 SSH 推送安装包。它返回的是排队结果，稍后检查是否已安装：

```sh
zenith --version
```

此下载入口需要配套 Platform 和支持受管安装的 Slave，登录和开场提示本身不会发起安装请求。普通外部机器使用控制台 **API Token → CLI 与 skill** 下载的安装 ZIP，解压后运行 `sh install.sh`。受管机器也可从控制台连接窗口请求安装或修复。

## 第一次使用

平台初始化的新独占 CPU 开发机会自动使用机器所有者的身份。进入项目盘即可运行 `zenith worker launch` 或 `zenith job submit`。运行 `zenith auth status` 可核对当前用户、平台地址和权限，机器身份显示为 `credential_source: development_machine`。CLI 自动向 Platform 获取绑定本机、有效期 1 小时的令牌。同一台机器上使用已登记账号运行的 CLI 命令会共享令牌，并协调到期前的续期。机器身份优先于已保存的个人登录；显式提供 `ZENITH_API_TOKEN` 可使用个人身份。每次通过 SSH 交互登录已初始化的 CPU 开发机时，「掠星」会播放一次，随后显示 GPU 终端、训练任务和命令帮助入口。同一会话内打开子 shell 不会重播。运行 `zenith welcome` 可手动重播。

所有在线命令统一按“显式个人 Token → 当前站点的机器身份 → 已保存的个人登录 → 浏览器授权”选择身份。首次运行普通命令时，交互式终端会先尝试机器初始化，必要时打开浏览器授权；CI、`--no-input` 和无交互环境不会自动启动授权。机器凭据被拒绝、权限不足或网络故障会直接报错，不会换身份重试业务操作。

已初始化机器发生平台发起的重启、机器内 `reboot` 或厂商侧重启后，CLI 会保持机器身份，等待平台通过可信 Slave/SSH 自动恢复。Platform 服务中断后也能续跑恢复队列。有效密钥继续复用，只有密钥丢失时才重新登记并使旧令牌失效。恢复支持 CI 和 `--no-input`，不会打开浏览器或切换个人账号。超时报告 `machine_recovery` 状态，后续命令可继续检查；无需清理密钥、删除登记或重新登录。需要配套更新 Platform、Slave 和 CLI。

新安装默认连接正式站。其他部署直接指定地址，无需给连接命名：

```sh
zenith auth login
zenith auth status
zenith --site https://zenith.example.com/pt/api2 auth login
zenith --site https://zenith.example.com/pt/api2 auth status
```

也可用 `ZENITH_SITE` 指定站点。按提示在浏览器核对账号和权限。个人 Token 可通过 `auth login --manual` 隐藏输入或 `auth login --token-stdin` 的受保护标准输入提供。验证成功后按站点保存，后续命令复用。显式 Token 输入优先于机器身份；已设置 `ZENITH_API_TOKEN` 时先取消它再输入。个人凭据保存在自己的受限目录，不要粘贴到聊天或代码里。

Go CLI 不迁移旧 Node CLI 的 profile 或凭据。个人客户端安装后重新运行 `zenith auth login`；其他站点使用 `--site` 或 `ZENITH_SITE`。凭据按站点保存在私有目录（`0700`）和文件（`0600`）中。

## 更新 CLI 和 skill

完成 `zenith auth login` 后，授权码登录和 CPU/GPU 机器身份都可以使用同一条更新命令：

```sh
zenith update
```

CLI 会显示当前平台提供的客户端版本，确认后一起更新 CLI 和配套 skill，无需另行登录 GitHub。CLI 随正式站 Release 发布，保留自己的版本号。只检查版本可用 `zenith update --check`；已明确同意升级时，可用 `zenith update --yes` 跳过交互确认。平台回退时，不会自动降级已经安装的较新客户端。

开发机预装的 CLI 也支持同一条更新命令：首次使用会为当前用户准备 CLI 和配套 skill，之后更新自己的副本，无需修改系统预装文件。更新会保留登录配置，并拒绝覆盖本地修改过的 skill；请先保存这些修改。更新后重新开启已加载旧 skill 的 Agent 会话。

## 选规格、看余额

```sh
zenith resources
zenith quota
```

`resources` 按资源区列出已分配的 GPU 规格。`Development` 和 `Training` 标出该规格可用于开发机或训练，实际分配取决于提交时的容量。比如看到 A100、每节点 4 卡，就用 `--type a100 --gpu 4`。
`quota` 显示运行中 GPU 的剩余配额、已用量和上限，下面分别列出个人和项目的剩余卡时。两条命令都支持 `--project-id ID` 和 `--output json`。

查询时的 `--project-id` 只筛选项目目录。为其他已挂载项目启动 GPU 或提交训练时，预览和实际执行都使用 `--project "$PROJECT_ID"`，并核对预览中的项目。机器身份可查询自身配额；个人登录需要相应的 `profile:read` 权限。

## 选择镜像与复用开发环境

使用 `images list` 查看镜像名称与完整 URL。一次请求返回平台、个人及有权查看的项目镜像目录，不先查规格、不逐页拼接，也不联系云端：

```sh
zenith images list
zenith images list --workload JOB --resource-zone 5
```

在同时支持镜像继承的 CLI 和 Platform 上，`worker launch` 与命令模式的 `job submit` 默认使用源开发机观测到的镜像，`--image URL` 可以覆盖。`--dry-run` 显示最终的 `image_id`。源镜像未知时会在创建前报错，要求显式选镜像；镜像仍需在目标资源区启用并允许相应工作负载使用。完整 API 请求文件通过 `--request-file` 提交时保留文件中的字段和平台默认值。

`--project-id ID` 仅筛选该有效成员项目的共享镜像，同时保留平台和个人镜像。JSON 包含 `total` 和 `complete: true`；超过 10,000 条需缩小范围。旧平台会明确报依赖错误，不回退到规格查询。

镜像统一使用 `registry.example.com/team/image:tag` 或带 `@sha256:` 摘要的完整仓库 URL，不加 `https://`。从控制台镜像页复制地址，或使用上面的 `images list` 查询。YAML 的 `image` 和 `--image URL` 使用相同值；编号、短名称、下载链接和含凭证的地址会在本地被拒绝。JSON 中的 `image_id` 对容器镜像保存的也是这个 URL。

这会复用镜像 URL；CPU 启动后在系统盘安装的软件、当前激活的环境和 Shell 变量不会被自动打包。可把兼容的环境放在共享盘并通过启动脚本激活，或先保存为合适的镜像。

## 交互式使用 GPU

```sh
zenith worker launch --type a100 --gpu 1 --dry-run
zenith worker launch --type a100 --gpu 1 -- bash
zenith worker launch --workdir /personal_fast_storage/vision --gpu 1 -- python smoke_test.py
zenith worker launch --alias debug-loader --gpu 1 -- bash
```

默认使用当前目录。也可以在 CPU 开发机上的任意目录用 `--workdir` 指定已挂载的工作目录，相对路径从当前目录解析。GPU 使用该目录所在的共享盘，并在同一目录打开终端或执行命令。输入 `exit` 会删除临时 GPU 开发机及其系统盘，挂载盘上的文件会保留。火山资源区 5 和百度资源区 10 都会在 CPU 上生成本次申请专用的临时 SSH 密钥，无需预先登记公钥，也无需传 `--identity-file`。CPU 需要 OpenSSH 的 `ssh` 和 `ssh-keygen`。火山通过 VPC 内网连接 GPU；百度使用已配置的 BLB 端点，需要支持临时密钥的 CLI、Platform 和 Slave。临时私钥保存在发起端的私有配置目录，确认实例已删除后清理；主机信任按平台实例 ID 隔离。

从已登记 CPU 启动、并完成 CLI 初始化的火山临时 GPU，可以使用自己的机器身份查询资源、查看日志和提交训练。临时 GPU 的申请与回收仍在发起端 CPU 上执行。

项目盘默认先扣个人卡时，再扣本人项目分配额，最后扣项目共享余额。只想花项目卡时时，预览和启动都加 `--funding-mode project`，并核对预览中的扣费顺序和 SSH 方式。火山个人盘使用个人卡时。

脚本模式使用 `--yes` 并在 `--` 后传远程命令。常规 SSH 路径的无终端连接要求本地 OpenSSH 已有核验过的主机密钥记录；遇到未知密钥时，先在交互终端通过可信渠道核验指纹。兼容版本的火山和百度临时 worker 都按平台实例 ID 隔离首次连接信任；同一实例的主机密钥变化仍会被拒绝。远程命令结束后，检查 CLI 是否确认回收。

```sh
zenith worker list
zenith worker login "$INSTANCE_ID"
zenith worker kill "$INSTANCE_ID" --yes
```

实例 ID 是 `worker list` 返回的 25 位小写字母或数字，例如 `0123456789abcdefghijklmno`（虚构示例）。复制列表中的实际 ID 后执行 `zenith worker login "$INSTANCE_ID"`，也可使用本机创建时设置的别名。

`worker launch` automatically starts a detached controller on the launching CPU and attaches
its foreground terminal. Keep that CPU online. Laptop sleep, laptop-to-CPU SSH loss and closing
the attached terminal only detach; the main task, GPU SSH connection and heartbeats continue.
No manual tmux setup is required. Press Ctrl-] to detach, and use `worker login ID --attach`
from the same CPU, account and configuration directory to return to the main task terminal.

Default `worker login ID` opens an independent shell. Exiting it never requests deletion.
Typing exit in the main shell reached through `--attach` ends the main task and requests deletion.
Main-task completion and `worker kill` also request deletion. The Platform also deletes a worker
when every GPU remains strictly below 5% compute utilization continuously for two hours.
Any card at or above 5% resets the idle interval. This is not VRAM usage or a two-hour average.
Login and controller heartbeats do not reset it; a low-utilization task can be reclaimed while
running. Missing, stale or incomplete samples are unknown, and CPU-only specs are excluded.
Controller loss after initial activation alone does not reclaim the GPU. To delete a retained
worker, use `worker kill`; it reports `DELETED` only after confirming deletion.

同时调试多台 GPU 时，用 `--alias` 给每台起名。在同一台 CPU 开发机、同一 CLI 配置目录下用同一平台账号打开另一个终端，`zenith worker list` 会同时显示实例 ID 和别名。可用 `zenith worker login debug-loader` 连接有可达 SSH 入口的实例，也可用 `zenith worker kill debug-loader` 回收。确认回收后即可复用别名。

在 Bash 或 Zsh 中，输入 `zenith worker launch --gpu 2 --type ` 后按 Tab，可选当前项目或个人盘能使用的双卡型号。也可在 `--offering ` 后按 Tab，按规格名称或 ID 前缀查找，选中后填入 ID。`job submit` 的命令模式也支持这两种补全。`--type` 使用每节点 GPU 数（默认 1），`--offering` 单独选定整项规格。规格候选和 `--dry-run` 都显示每节点的 vCPU 数和内存（GiB），目录未提供的数值显示为 `unknown`。

例如，在火山 CPU 开发机的 `/personal_fast_storage` 里运行 `zenith worker launch --type a100 --gpu 1`，GPU 就会挂同一份个人盘，费用走个人卡时。可以用 `--personal` 明确要求个人盘。

## 在目标工作负载上追加挂载

平台初始化后的 CPU 开发机在交互式 SSH 登录时会自动启用 Bash 和 Zsh 的 Tab 补全。输入 `zenith job submit` 或 `zenith worker launch` 的 `--mount-disk` 或 `--mount-bucket`，留一个空格再按 Tab。候选按目标项目和资源区筛选，显示存储名称、路径和读写权限。用 Tab 或方向键切换，按回车确认后填入完整 ID。想加多项时，重复输入挂载选项并按 Tab。使用高级 `--request-file` 请求且涉及多个可用资源区时，在 `request.resource_zone` 里指定目标。

脚本可用 `zenith storage list --output json` 和 `zenith storage bucket-mounts --output json` 查找授权，然后直接传 `--mount-disk` 或 `--mount-bucket`。

```sh
zenith worker launch --mount-disk "$DISK_ID" --mount-bucket "$BUCKET_GRANT_ID" -- bash
zenith job submit --mount-disk "$DISK_ID" --mount-bucket "$BUCKET_GRANT_ID" -- bash train.sh
```

这些存储由 Platform 在新 GPU 开发机或训练副本上挂载。基础工作目录须在 CPU 的挂载盘上，额外存储只在目标工作负载上生效。`--dry-run` 会显示请求的挂载 ID，提交时由 Platform 核对资源区和当前授权。持久开发机可在 `zenith instances create --file` 的配置中填写 `mount_disk_ids` 和 `bucket_mount_ids`，训练的高级 `--request-file` 也接受这两个字段；新工作流配置使用 `mount_disks` 和 `mount_buckets`。

## 在 GPU 开发机里提交训练

已初始化机器身份、并挂载项目盘的火山或百度 GPU 开发机都可以直接提交训练。百度使用资源区 10；在具备该功能的 Platform、Slave 和 CLI 上，新建的独占 GPU 开发机会通过原有 SSH 初始化流程安装 CLI 并登记机器身份。进入项目盘中的代码目录后，使用同一组 `job submit` 命令：

```sh
zenith job submit --gpu 1 --dry-run -- bash train.sh
zenith job submit --gpu 1 -- bash train.sh
zenith job submit --gpu 1 --image "$IMAGE_URL" -- bash train.sh
```

默认镜像来自**当前 GPU 开发机**。即使它使用了与原 CPU 不同的镜像，任务也沿用当前 GPU 的镜像；显式传 `--image URL` 才会覆盖。预览中的 `image_id` 是实际提交使用的值。GPU 镜像未知时，需要显式选镜像，不会回退到 CPU 或规格默认镜像。代码从当前挂载项目目录读取，系统盘上的后续安装和当前 Shell 变量不会自动打包。

已有独占 GPU 如果尚未初始化机器身份，配套更新后可直接执行 `zenith auth login` 自动登记 GPU 机器身份，无需授权码。使用个人身份时，仍可通过个人登录和 `job submit --from GPU_PLATFORM_ID` 指定来源。GPU 机器身份可以查询、操作授权存储和提交训练，不能从 GPU 内继续创建或删除开发机。共享 SSH 授权的机器不会自动登记机器身份。

## 提交训练

```sh
zenith job submit --type a100 --gpu 8 --nodes 2 --dry-run -- bash train.sh
zenith job submit --type a100 --gpu 8 --nodes 2 -- bash train.sh
zenith job list
zenith job status "$JOB_ID"
zenith job logs "$JOB_ID" -f
zenith job cancel "$JOB_ID"
```

两个 8 卡节点共申请 16 卡。预览列出所选规格、卡数、项目和工作目录，实际拓扑以平台调度结果为准。训练命令在共享工作目录执行。`--` 后的参数按原样传入，Shell 管道等语法可显式使用 `-- sh -c '...'`。

日志跟踪会等待排队、按厂商能力刷新有界日志，直到训练结束或按 Ctrl-C。可加 `--worker-id` 选择副本。Ctrl-C 只退出查看。新任务从排队到出现在 `job list` 都使用提交时返回的 Zenith ID。`job status`、`job logs` 和 `job cancel` 可以在命令后依次传多个 ID。

## 生成并复用训练配置

在源开发机已挂载的项目目录中，使用支持新工作流格式的 CLI：

```sh
zenith job config --gpu 1 -- python train.py
zenith job submit --dry-run
zenith job submit
zenith job submit --config experiments/train.yaml --nodes 2 --image "$IMAGE_URL" -- bash train.sh
```

`job config` 只生成当前目录的 `zenith_config.yaml`，不会提交训练，也不会覆盖已有文件。它记录项目、工作目录和显式指定的镜像，并保存 GPU 选择、节点数、命令、环境变量及额外挂载设置。未传命令时，文件里的 `command` 列表为空，需填写后再提交。`envs` 初始为空，不会复制当前 Shell 环境。

之后 `job submit` 默认读取当前目录的文件；其他 `.yaml` 或 `.yml` 文件用 `--config FILE` 或 `-c FILE`。不支持 JSON 工作流，也不读取旧的 JSON 默认文件。显式命令行参数覆盖文件设置，`--` 后的命令替换已保存的命令。配置中的相对 `workdir` 以配置文件目录为基准，额外挂载选项追加到配置列表。仅查当前目录，不向父目录查找；默认文件格式错误时会报错。用 `--image URL` 保存指定镜像；未指定时记录源机器镜像。提交时若配置省略 `image`，则沿用当前源机器镜像。

旧版包含 `offering_id` 和 `request` 的完整 API 请求文件改用 `zenith job submit --request-file train.json`。该高级入口保留原有完整请求语义，不读取工作流默认配置；旧文件直接传 `--config` 会提示迁移。它可以从已配置客户端提交，使用文件中的 `entrypoint`、`image_id`、`envs`、`replicas` 等字段。配置生成和工作流提交仍须通过当前机器、项目、镜像与挂载权限检查。

迁移旧脚本时，把 `train.sh` 放在共享项目盘，把脚本头里的任务名、GPU 型号和卡数写在 `job submit` 的命令行上。训练启动时读取项目盘上的脚本。例如：

```sh
zenith job submit --name baseline --type a100 --gpu 4 -- bash train.sh --epochs 10
```

平台接受任务后立即返回 Zenith 任务 ID，排队期间也可以退出终端。如果提交时断网，用终端打印的 `zenith operations recover` 命令找回原提交。再次运行 `job submit` 默认会创建新任务。

## 个人 Token 权限

两种用法都需要有效 operator 角色，以及 `instances:read`、`projects:read`、`storage:read`、`catalog:read` 和 `operations:read`。

- 开临时 GPU 终端还需要 `instances:create`、`instances:delete`和 `ssh:read`。两侧均不需要 `ssh-keys:read`。
- 提交训练还需要 `jobs:create`。查看训练状态或日志需要 `jobs:read`，取消训练需要 `jobs:cancel`。

## 已有 CPU 或 GPU 自动初始化

在独占 CPU 或 GPU 开发机上，以平台 SSH 登录使用的同一 Unix 用户执行普通登录：

```sh
zenith auth login
```

已有 CPU 或 GPU 机器凭据时，CLI 直接用它获取或续期机器令牌，无需个人 Token、授权码或浏览器，也支持 `zenith auth login --no-input`。后续命令读取当前本机凭据，使用同一站点绑定的身份。机器凭据被拒绝或服务不可用时会报错，不会自动切换个人授权。

即使从未初始化，只要平台已登记这台开发机的归属，支持此流程的 CLI 和 Platform 也能通过平台已有的 SSH 通道核验当前机器，按实际类型登记 CPU 或 GPU 机器身份并登录。整个过程无需授权码、浏览器、个人 Token、实例 ID 或手写等待时间，也支持 `--no-input`。成功后后续命令默认使用本机身份，不会创建个人 Token。

CPU 登录后可申请临时 GPU：

```sh
zenith auth status
zenith worker launch --type a100 --gpu 1 -- bash
```

这样启动的火山临时 GPU 会自动获得自己的 GPU 机器身份。已有 GPU 开发机也可自行执行 `auth login` 登记 GPU 机器身份，然后在挂载项目盘中执行 `job submit`；GPU 不会获得 CPU 的开发机创建和删除权限。短期机器令牌会自动续期。初始化失败或中断后修复原因，再执行 `zenith auth login`。平台确认本机不属于已登记开发机时，普通交互登录继续使用浏览器授权；核验不可用或权限被拒绝时会报错。

已有个人登录的用户也可显式选择个人身份后为 CPU 补初始化；`auth init-cpu` 仅针对 CPU，GPU 使用上面的 `auth login`：

```sh
zenith auth init-cpu
```

此能力适用于平台已登记归属、正在运行且状态新鲜的火山和百度独占 CPU/GPU 开发机，不限于临时 GPU。所有者账号必须启用且有操作权限，平台须能通过其管理的 SSH 通道访问相同 Unix 用户。共享密钥机器不支持。首次无凭据初始化需要配套 Platform 更新及支持本机核验的 Slave，GPU 还要求 Slave 支持 GPU 凭据初始化。单独更新 CLI 不会让旧正式站具备此能力。平台通过当前机器内的短期随机校验文件确认实例，不按主机名或 IP 猜测。手动使用个人 Token 的 `auth init-cpu` 仍需 `instances:initialize-cli` 和 `ssh-keys:read`。

显式 `ZENITH_API_TOKEN` 或个人 Token 输入优先；已保存的个人登录排在本机身份之后。机器身份只能连接其登记站点。重复初始化保留已有机器凭据。
