---
title: CLI 与 Agent Skills 工作流
description: 安装并安全使用 Zenith CLI 和 Agent Skills，完成查询、开发机操作、存储、SSH 与操作恢复。
---

# CLI 与 Agent Skills 工作流

Zenith CLI 是面向脚本和自动化的个人 API 客户端。Agent Skills 使用同一个 CLI，帮助支持的 Agent 按照相同的权限和恢复规则执行任务。本页覆盖当前已验证的个人工作流；平台管理员、项目管理员和厂商 API 不会因为安装 CLI 而获得额外权限。

如果你在 CPU 开发机上申请 GPU 或提交训练，请先阅读[Zenith CLI 快速上手](/guide/cli-quick-start.html)。

Use `zenith job config` to save a reusable YAML training configuration. `job submit` reads `zenith_config.yaml` in the current directory; explicit options and commands override saved settings. Review the selected image, project and resources with `--dry-run` before submitting.

## Source development image

With a CLI and Platform supporting source image inheritance, `worker launch` and command-mode `job submit` default to the source development machine's observed image. Pass `--image URL` to override it and review the effective `image_id` in `--dry-run`. A missing source image stops creation and requires an explicit image. Submissions from an initialized Volcengine or Baidu GPU development machine with a mounted project disk use that GPU's observed image, even when it differs from the original CPU image. They never fall back to the CPU image or offering default. Existing GPU machines without enrollment can use a personal login and `--from GPU_PLATFORM_ID`. The selected image must still be authorized and enabled for the target resource zone and workload.

Image inheritance reuses the image reference. It does not capture software installed later on the source system disk or copy shell environment variables. Keep reusable environments on compatible shared storage, or save a suitable image. Advanced training request files retain explicit storage controls; omitted controls follow the mount-source rule below. Persistent `instances create` retains its API defaults.

## 开始前准备

平台纳管的空白独占 CPU/GPU 可以下载请求脚本，让 Slave 经可信 SSH 推送安装包，无需预先初始化、安装 CLI 或提供个人 Token。安装命令和适用条件见[从空白开发机安装](/guide/cli-quick-start.html#从空白开发机安装)。命令返回“已请求”表示已排队，完成后用 `zenith --version` 核对结果。

本地电脑和普通外部机器可在控制台 **API Token → CLI 与 skill** 下载对应系统的安装 ZIP，解压后运行 `sh install.sh`。网页使用当前登录会话，无需先创建 API Token，也无需 GitHub 仓库访问权限。下方的 Release 附件流程用于有仓库访问权限、需要手动校验安装文件的用户。

- 原生 CLI 支持 macOS/Linux 的 amd64、arm64；运行时无需 Node.js、npm 或 Go。SSH 连接需要本机 OpenSSH。Windows 不在原生发布目标中。
- CLI 和配套 skill 随正式站 Release 发布；通过 Release 附件手动安装时，从有权限访问、包含客户端附件的同一平台 Release 下载归档、签名清单、安装器、安装说明、NOTICE 和 SHA-256 文件。客户端版本见 `zenith-cli-release.json`，不一定与平台版本号相同。
- 个人账号可以直接通过浏览器授权 CLI。自动化使用已有个人 Token 时，在控制台 **账号设置 → API Token** 创建；手动创建的 Token 只显示一次，默认只读且有效期 90 天，最长 365 天。按下方命令表选择最小范围。
- 普通客户端首次登录默认连接正式站；连接其他站点时使用受信任的 HTTPS 地址，可包含公开的 `/pt/api2` 前缀。不要在命令参数、聊天消息或代码中写入 Token。

选择系统与架构对应的原生归档和签名清单，并下载同一 Release 的安装器与 SHA-256 文件。先按 `zenith-cli-native-SHA256SUMS` 校验下载文件，再解压并安装。以下示例中的 `VERSION` 是客户端版本，`OS-ARCH` 是系统与架构（例如 `linux-amd64`、`darwin-arm64`）：

```bash
mkdir zenith-native-install
tar -xzf zenith-cli-VERSION-OS-ARCH.tar.gz -C zenith-native-install
cd zenith-native-install
sh ../zenith-cli-install.sh ../zenith-cli-VERSION-OS-ARCH.tar.gz ../zenith-cli-VERSION-OS-ARCH.json
export PATH="$HOME/.local/bin:$PATH"
zenith --version
zenith --help
zenith api operations --output json
```

安装器验证签名、操作系统、架构、版本、契约和 skill 校验和。默认安装到 `~/.local/bin/zenith` 和 `~/.agents/skills/zenith`，可指定绝对 `--prefix PATH` 与 `--skill-dir PATH`。现有非托管命令和修改过的 skill 不会被覆盖，请先自行移开。旧 Node CLI 不通过 update 迁移到原生版，也不迁移旧安装状态；请先处理未完成操作，再全新安装。

The installer registers CLI and its matching skill together. The default skill directory is `~/.agents/skills/zenith`; `--skill-dir PATH` selects the final skill directory. Version, API contract and file hashes are checked together. Existing local skill edits stop replacement; back them up outside skill discovery before retrying. The separate skill archive remains available for manually managed hosts. See [Skills installation](https://github.com/bjzgcai/Zenith/blob/main/skills/INSTALL.md).

登录后，可检查当前平台提供的客户端版本，并一起更新 CLI 和配套 skill：

```sh
zenith update --check
zenith update --yes
```

平台回退时不会自动降级已安装的较新客户端。需要手动回退时，使用保留的完整签名归档和清单，向相同目录重新安装；保留未完成操作的 journal 和本地 skill 修改。开发机预装 CLI 首次使用时会为当前用户离线准备 CLI 与配套 skill，后续 `zenith update` 更新用户副本，系统预装文件继续保留。

## 站点与登录

登录、普通业务命令和更新统一按“显式个人 Token → 当前站点的机器身份 → 已保存的个人登录 → 浏览器授权”选择身份。新安装默认连接正式站，其他部署直接指定 HTTPS 地址：

```sh
zenith auth login
zenith auth status --output json
zenith --site https://zenith.example.com/pt/api2 auth login
zenith --site https://zenith.example.com/pt/api2 auth status --output json
```

`--site` 优先于 `ZENITH_SITE`。凭据按站点保存，机器凭据只能访问其绑定站点。`ZENITH_API_TOKEN` 优先于本地机器和个人凭据，但不写入本地文件。已有个人 Token 可通过 `auth login --manual` 隐藏输入或 `auth login --token-stdin --no-input` 的受保护标准输入提供；显式输入前先取消环境 Token。个人 Token 以 `znt_` 开头，CLI 拒绝浏览器会话 JWT 和管理员凭据。

普通命令没有凭据时，仅在交互式终端自动尝试机器初始化，必要时打开浏览器。CI、`--no-input` 和无交互环境不会自动发起授权。从 SSH 终端登录时，在自己的电脑上打开打印的链接，输入验证码并核对账号和权限。验证成功后保存个人登录，后续命令复用。交互命令遇到已保存个人登录失效时，会在业务请求前重新授权。机器拒绝、权限不足或网络故障直接报错，不换身份重试，也不盲目重放已发送的变更。

换账号时对同一站点执行 `auth logout` 再 `auth login`。登出先撤销已保存的个人 Token，再清理本地凭据；撤销失败时保留凭据供重试。共享该 Token 的客户端也会受到影响。环境 Token 和机器登记单独管理。

Go CLI 不迁移旧 Node CLI 的 profile 或凭据。个人客户端安装后重新运行 `zenith auth login`；其他站点使用 `--site` 或 `ZENITH_SITE`。个人登录默认保存在 `~/.config/zenith/logins.json`，按站点记录地址和 Token；Token 以明文保存，目录权限为 `0700`，文件权限为 `0600`。`ZENITH_CONFIG_DIR` 可指定私有配置目录，环境变量 Token 不写入该文件。

Token 范围、所有权、项目成员关系、配额和厂商能力仍由 Platform 每次请求重新判断，登录方式不扩大权限。

## 开发机身份

已初始化的独占 CPU/GPU 自动使用本机身份，`auth status` 的 `credential_source` 为 `development_machine`。已保存个人登录优先级低于本机身份；需要覆盖时显式提供个人 Token。令牌在同一登记账号的 CLI 进程间共享并协调续期。

已初始化机器发生平台发起的重启、机器内 `reboot` 或厂商侧重启后，CLI 会保持机器身份，等待平台通过可信 Slave/SSH 自动恢复。Platform 服务中断后也能续跑恢复队列。有效密钥继续复用，只有密钥丢失时才重新登记并使旧令牌失效。恢复支持 CI 和 `--no-input`，不会打开浏览器或切换个人账号。超时报告 `machine_recovery` 状态，后续命令可继续检查；无需清理密钥、删除登记或重新登录。需要配套更新 Platform、Slave 和 CLI。

配套 CLI、Platform 和 Slave 支持后，已登记但未初始化的火山/百度独占 CPU/GPU 可执行 `zenith auth login --no-input`。Platform 通过受管 SSH 核验临时随机文件，并按账本归属和实际机器类型初始化，不需要浏览器、授权码或个人 Token。所有者须启用且有操作权限，共享 SSH 机器不支持；核验被拒绝或失败时停止，不自动转个人登录。

CPU 身份可以申请和回收临时 GPU；GPU 可以查询、访问授权存储和从挂载项目盘提交训练，不能创建或删除开发机。完整步骤见[快速上手](/guide/cli-quick-start.html)。

## 个人管理机器 CLI 权限

CLI/skill 0.2.11 与 Platform API 4.18 支持在 **账号设置 → 机器 CLI 权限** 管理自己名下的 CPU/GPU 默认权限及单台机器覆盖，也可以使用以下命令：

```sh
zenith auth permissions defaults
zenith auth permissions machines --query training
zenith auth permissions show
zenith auth permissions set --scopes profile:read,jobs:read --dry-run
zenith auth permissions set --scopes profile:read,jobs:read --yes
zenith auth permissions set --none --yes
zenith auth login --personal
zenith auth permissions set-default --kind CPU --scopes profile:read,jobs:read,jobs:create --personal --yes
zenith auth permissions reset --instance "$INSTANCE_ID" --personal --yes
```

机器身份只能查看、收紧本机当前权限；增加权限、修改默认策略或管理其他机器需要个人授权。恢复默认权限如果会扩大当前权限，同样需要个人授权。`--personal` 明确使用环境中的个人 Token 或已保存的个人登录，跳过机器身份选择和初始化；权限不足不会自动换身份重试。

在受管机器上，`show`、`set`、`reset` 默认选择本机；个人身份编辑单机时指定 `--instance`，默认策略使用 `set-default --kind CPU|GPU`。单机覆盖会替换默认权限，`--none` 明确清空业务权限，`reset --instance` 则取消覆盖并跟随默认策略。清空业务权限后，机器仍可查看或收紧自身权限。`reset --kind CPU|GPU --personal --yes` 恢复该类型的内置默认选择。机器搜索最多返回 50 台，可缩小搜索范围定位。

保存前可用 `--dry-run` 预览，真正保存须加 `--yes`。发生版本冲突或响应丢失时，先重新查看当前策略，再决定下一次修改。保存后，已有机器 Token 的后续请求及排队任务的执行前权限检查使用新策略，无需重新登录；已发出的操作和已签发的云端临时凭据不受影响。机器类型上限、资源所有权、账号及项目授权仍须满足。

个人 Token 需要 `cli-permissions:read` 和 `cli-permissions:write`。新浏览器 CLI 授权已包含这两个范围；旧 Token 可由本人在控制台调整，或通过 `auth logout` 撤销已保存登录后，再运行 `auth login --personal` 授权。

## 训练排队与删除等待

CLI 0.2.11 的 `job status`、`job logs --follow` 可显示平台提供的实际排队原因。操作回执的 `RUNNING` 只表示仍在处理，并不表示训练进程已经运行；可重试时间是最早重试边界，不是预计开跑时间。旧平台未返回排队原因时，CLI 不推断原因。

临时 GPU 删除的“等待”表示平台仍在确认云端资源消失。客户端等待超时或断开不会撤销平台已接受的回收任务；平台重启后会继续恢复。回执成功后资源仍持续存在时，平台核对同一目标后继续回收；结果未知时先核实原请求。云端或平台不可用时无法保证立即删除，请用原意图恢复并核对最终资源状态。

## 查询、资源区与 JSON 脚本

一次操作先读取当前身份、范围与额度，再选择确切目标：

```bash
zenith capabilities --output json
zenith whoami --output json
zenith quota show --output json
zenith card-hours show --output json
zenith projects list --output json
zenith offerings list --output json
zenith offerings list --project-id "$PROJECT_ID" --output json
zenith offerings images "$OFFERING_ID" --workload DEV_INSTANCE --output json
zenith instances list --all --output json
```

`offerings list --project-id ID` 按某个已加入的活跃项目读取规格，适合确认项目专属规格和 8 卡开发机授权；它不能与 `--scope organization` 同时使用。返回的 `project_ids` 是当前账号可见的项目授权，`project_development_enabled=true` 表示该项目已获准使用 8 卡开发机。旧版本平台可能不返回这些新增字段，缺失时应按未知处理，不能当作已授权。项目授权本身不预留容量或预付时段，个人与项目配额、卡时和队列准入仍会检查。

管理员单独为你的账号开放 GPU 规格时，使用 `zenith offerings list` 查看个人创建的可用规格。获得个人 8 卡开发机特许后，按返回的 `available` 和各资源区可用性选择规格。组织视图（`--scope organization`）只用于查看组织范围，个人特许请在默认视图核对。

从结果中选择并设置后续示例的 `PROJECT_ID`、`OFFERING_ID`、`VENDOR` 和 `PROVIDER_ID`。开发机目标使用同一行的 `vendor` 与 `vendor_instance_id`，不能用显示名称或 Platform 内部 `id` 代替 provider ID。`--scope projects` 可显式读取本人及已加入项目可见的机器，但不增加操作或 SSH 权限；开发机操作和 SSH 仍限本人所有。

API **2.11.0** 可先从 `capabilities` 的 `data.resource_zones` 读取资源区 `id`、`label` 和 `storage_scope`（`resource-zone:<id>`）。这个目录不含厂商字段，也不代表已分配规格或可创建资源；已有厂商坐标仍保留兼容。不同资源区的文件相互独立，同一个 `storage_scope` 也不保证区内所有资源池共用文件系统，选择资源区不会自动迁移文件。

资源区编号沿用控制台公开命名。下表是资源区与 API 中 `vendor` 字段的兼容映射，只有 Platform 返回明确 provider 区域时才使用对应关系；不要从 `vendor` 值或存储路径猜测具体区域：

| 控制台资源区 | API 中的 `vendor` 值                                |
| ------------ | --------------------------------------------------- |
| 资源区 1–4   | `ctyun`；仅在实际 provider 区域可归属时使用对应编号 |
| 资源区 5     | `volcengine`                                        |
| 资源区 6     | `lanqi`                                             |
| 资源区 10    | `baidu`                                             |

`--resource-zone` 用于 `offerings admission` 的明确选择，并非所有命令通用的筛选参数：

```bash
zenith offerings admission "$OFFERING_ID" --workload instance \
  --project-id "$PROJECT_ID" --resource-zone 5 --execution-class standard --output json
```

准入预检返回 `allowed`、`blocked` 或 `unknown`，并保留原因与 `retryable`；它不预留容量。有效编号仍可能没有匹配路由、在线工作节点或可用额度。收到 `blocked` / `unknown` 时不要擅自换区域或优先级。`standard` 和 `low_priority` 是当前有效优先级，旧值 `normal` 会被拒绝；还要核对所选规格在该资源区支持的执行类别。存储清单没有已核实的资源区信息，CLI 不会补造映射。

读取规格的 `capabilities_by_resource_zone` 和开发机的 `capabilities` 时，保留 `worker_status`（`online` / `draining` / `offline`）与可空的操作标志。标志 `true` 只表示技术支持，`false` 表示不支持，`null` 或缺失表示未知，均不授予权限或保证容量。规格只列出存在路由的资源区；某区缺少一种工作负载路由时，该类型创建标志为 `false`、执行类别为空数组。执行类别在工作节点离线时仍可能有值，不能用它推断在线。规格的 `resize` 也不证明已有开发机能改配到它。Use `jobs get` or `jobs get-by-id` to read the current task capabilities.

准入结果的 `data.routes[].storage` 是存储配置预览：个人/公共可用标志和路径说明配置，`project_supported` 与路径模板只说明项目存储支持，不证明当前项目已有授权绑定。路径和 `storage_scope` 可能为 `null`，应保留未知；`mount_verified=false`、`preview_only=true`，`unchecked` 数组仍包含 `storage_mounts`。预检不创建文件、挂载或预留资源，有路径也不能证明实际挂载成功。字段说明见[个人 API 与 AI 接入](/reference/personal-api)。

默认终端输出只展示主要字段和有界摘要，完整字段与记录使用 `--output json`。脚本应读取 JSON，不要解析表格、品牌标志或进度文字。JSON 格式版本为 `schema_version: 1`：

| `kind`      | 应读取的字段                                                            |
| ----------- | ----------------------------------------------------------------------- |
| `success`   | `data` 中的查询结果                                                     |
| `operation` | `operation` 中的回执；开发机操作另看 `operation.verification`           |
| `error`     | `error.code`、可选 `status` / `retry_after`，以及可能保留的 `operation` |

例如空存储列表是成功结果，不是权限失败：

```json
{ "schema_version": 1, "kind": "success", "data": { "disks": [] } }
```

JSON 结果（包括错误）写入标准输出；同时检查进程退出码。退出 0 表示命令完成，仍须核对回执状态、准入结果和 `effect_verified`。退出 2 为语法错误或未实现，3 为认证失败，4 为权限不足，5 为冲突，6 为请求/网络/超时等错误，7 为待定或 `UNKNOWN`，130 为本地中断，1 为内部错误。不得仅因得到可解析 JSON 就判定成功。

开发机列表默认每页 50 条，`--all` 仍受 100 页、10,000 条上限限制。读取 `data.pagination.complete`、`truncated` 与 `next_page`；达到上限不等于完整清单。列表只包含状态为“平台管理”、未删除、未过期的观测记录，保留 `last_seen_at` 和 `stale`；完整分页也不代表实时完整云端库存。`offerings images` 的单页分页完整性可能为 `null`，不能把未知当作完整；完整镜像发现使用下方的 `images list`。

## 只查看镜像

`images list` 只发一次请求读取镜像目录，不先查规格、不逐页拼接，也不联系云端：

```sh
zenith images list
zenith images list --resource-zone 5
zenith images list --workload JOB --q pytorch
```

该入口使用 `catalog:read`，直接返回平台启用的镜像、自己的镜像及当前项目成员可见的镜像。它不依赖已分配规格、算力容量或厂商连接状态。`--project-id ID` 仅将项目共享镜像限制为该有效成员项目，同时保留平台和个人镜像。`--output json` 包含完整清单、`total` 与 `complete: true`，并保留精确资源区和厂商。超过 10,000 条时需用资源区或 `--q` 缩小范围；错误不会返回不完整的成功结果。旧 Platform 会明确报依赖错误，不回退到规格查询。

火山和百度的 GPU 工作流统一使用完整容器镜像 URL：`registry.example.com/team/image:tag`，或以 `@sha256:` 固定摘要的地址。YAML 的 `image` 与 `--image URL` 使用相同值；不加 `https://`，不接受镜像记录 ID、短名称、下载链接或含凭证的地址。可从控制台镜像页复制地址，或查询 `images list`。终端显示名称和 `Image URL`；其他厂商的原生引用标为 `Image reference`。JSON 中的 `image_id` 对容器镜像保存的就是 URL。

目录可见不代表具备创建权限、空闲算力或云侧仓库拉取权限。创建时仍会核对资源区、工作负载、配额和镜像授权。`offerings images ID` 保留按规格查询及分页的底层用途，与直接目录入口分开。

## 查看已登记的服务

如果管理员已为站点登记训练报告服务，可以先查看它提供的操作，再用 Platform 任务 ID 读取自己的报告。以下操作需要 `jobs:read`。

```sh
zenith service list
zenith service describe training-reports
zenith service call training-reports get-report --arg job_id="$JOB_ID"
```

Platform 根据任务归属发放短期凭证。CLI 用它直连登记的服务。站点新增服务后，重新运行 `service list` 即可发现。

## 开发机启停、重启与改配

先核对目标所有权、当前状态、配额和所选规格。每次新的授权操作使用新的 intent，同一次意图的恢复必须保持原 intent 和参数；写操作要求显式 `--yes`，不会再弹出确认提示：

```bash
zenith instances start "$VENDOR" "$PROVIDER_ID" \
  --intent start-dev-session --yes --wait --timeout-ms 90000 --output json
zenith instances stop "$VENDOR" "$PROVIDER_ID" \
  --intent stop-dev-session --yes --wait --timeout-ms 90000 --output json
zenith instances restart "$VENDOR" "$PROVIDER_ID" \
  --intent restart-dev-session --yes --wait --timeout-ms 90000 --output json
zenith instances resize "$VENDOR" "$PROVIDER_ID" \
  --offering-id "$OFFERING_ID" --intent resize-dev-session \
  --yes --wait --timeout-ms 90000 --output json
```

以上是分别执行的操作示例，不是要求连续运行的脚本。停止、重启会中断进程，改配也可能中断服务。改配只接受已分配的同型号不同卡数规格，不支持 CPU 开发机，也不会自动替你执行停机再开机；火山、百度与阿里云资源区要求先停机至 `STOPPED` 后再改配，CLI 的 `--dry-run` 与提交前预检会直接拦截未停机、CPU、同卡数或跨型号请求。Platform 在请求时重新判断权限、配额、卡时与厂商资格。

先查看改配计划时使用：

```bash
zenith instances resize "$VENDOR" "$PROVIDER_ID" \
  --offering-id "$OFFERING_ID" --dry-run --output json
```

`--dry-run` 仅做允许的读取，不需要 `--yes` 或 `--intent`，不能与 `--wait` 共用；它不锁定容量或保证最终准入。每个子命令的 `--help` 提供当前安装版本的精确语法。

`--wait` 的总时限包含前置读取、提交/恢复、回执轮询和新观测确认，默认 30 秒。成功回执后，CLI 要求比首次成功后观测更新、且 `stale=false` 的状态，才确认启动或停止效果。重启只能确认更新的 `RUNNING` 观测，不能证明重启过程；恢复的改配无法从旧回执重建原 GPU 规格，两者均可能返回 `verification.status=limited` 和 `effect_verified=false`。回执成功不证明机器已可 SSH 或应用已健康。

## 命令、范围与效果速查

### 原始 25 项的当前状态

最初的 25 项包含两项手动挂载操作；它们已经撤出个人 API，不能为了完成旧清单恢复 Token 权限。下面逐项列出其当前状态。已实现行的范围包含 CLI 前置读取与回执恢复所需的最小范围，`+` 表示都需要；有效 Token、当前账号角色、所有权、项目授权和准入检查仍必须满足。

| operationId                      | CLI 命令                           | Token 范围                                                                 | 效果                                                                                  |
| -------------------------------- | ---------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `getCapabilities`                | `zenith capabilities`              | 无额外 scope（仍需 Token）                                                 | 读取身份、Token 范围、能力与契约版本；需有效 Token。                                  |
| `getMyProfile`                   | `zenith whoami`                    | `profile:read`                                                             | 读取本人资料。                                                                        |
| `getMyQuotaUsage`                | `zenith quota show`                | `profile:read`                                                             | 读取有效配额与用量，不增加额度。                                                      |
| `getMyCardHours`                 | `zenith card-hours show`           | `profile:read`                                                             | 读取卡时及扣费来源，不是现金余额。                                                    |
| `listMyProjects`                 | `zenith projects list`             | `projects:read`                                                            | 读取本人项目列表。                                                                    |
| `getMyProject`                   | `zenith projects get`              | `projects:read`                                                            | 按稳定项目 ID 读取详情。                                                              |
| `listComputeOfferings`           | `zenith offerings list`            | `catalog:read`                                                             | 读取平台管理员已分配规格，不预留容量。                                                |
| `listDevMachines`                | `zenith instances list`            | `instances:read`                                                           | 读取本人或明确项目可见的开发机观测列表。                                              |
| `getDevMachine`                  | `zenith instances get`             | `instances:read`                                                           | 按厂商和 provider ID 读取开发机观测。                                                 |
| `startDevMachine`                | `zenith instances start`           | `instances:start` + `instances:read` + `operations:read`                   | 启动本人开发机，仍需通过准入及卡时检查。                                              |
| `stopDevMachine`                 | `zenith instances stop`            | `instances:stop` + `instances:read` + `operations:read`                    | 停止本人开发机，会中断工作负载。                                                      |
| `restartDevMachine`              | `zenith instances restart`         | `instances:restart` + `instances:read` + `operations:read`                 | 重启本人开发机，会中断工作负载。                                                      |
| `resizeDevMachine`               | `zenith instances resize`          | `instances:resize` + `instances:read` + `operations:read` + `catalog:read` | 变更为已分配规格，可能中断服务；不会自动增加停启步骤。                                |
| `getMyProjectStoragePaths`       | `zenith projects storage-paths`    | `storage:read`                                                             | Implemented; Uses the published personal API permissions and exact resource identity. |
| `setMyProjectStoragePath`        | `zenith projects set-storage-path` | `storage:configure`                                                        | Implemented; Uses the published personal API permissions and exact resource identity. |
| `listMyMountDisks`               | `zenith storage list`              | `storage:read`                                                             | 读取已分配逻辑磁盘，不改变挂载或机器状态。                                            |
| `attachStorageAndRestart`        | 已撤出个人 API，无 CLI 命令        | `storage:mount` 已退役                                                     | 仅平台管理员控制台可调整存储并重启；会中断进程。                                      |
| `configureStoppedInstanceMounts` | 已撤出个人 API，无 CLI 命令        | `storage:mount` 已退役                                                     | 仅平台管理员控制台可配置已停止开发机的挂载；提交后保持停机。                          |
| `getMySshAccess`                 | `zenith ssh info`                  | `ssh:read`                                                                 | 读取本人的结构化 SSH 信息，不建立连接。                                               |
| `listMyPublicKeys`               | `zenith ssh keys list`             | `ssh-keys:read`                                                            | 读取本人公钥元数据和指纹。                                                            |
| `registerMyPublicKey`            | `zenith ssh keys import`           | `ssh-keys:write` + `ssh-keys:read`                                         | 核对已有指纹后登记本地公钥，不注入机器。                                              |
| `getMyPublicKey`                 | `zenith ssh keys get`              | `ssh-keys:read`                                                            | 读取一条本人公钥记录。                                                                |
| `deleteMyPublicKeyRegistration`  | `zenith ssh keys remove`           | `ssh-keys:write`                                                           | 删除平台公钥登记；已安装公钥和已有 SSH 会话保留。                                     |
| `requestMyPublicKeyInjection`    | `zenith ssh inject`                | `ssh:inject` + `ssh-keys:read`                                             | 请求异步补注入本人公钥；使用单独状态接口。                                            |
| `getMyPublicKeyInjectionStatus`  | `zenith ssh injection-status`      | `ssh-keys:read`                                                            | 读取公钥注入状态，不再次请求注入。                                                    |
| `getMyOperation`                 | `zenith operations get`            | `operations:read`                                                          | 读取本人操作回执，不创建操作。                                                        |
| `findMyOperationByKey`           | `zenith operations recover`        | `operations:read`                                                          | 用保存的 intent 或原键找回回执，不再次提交。                                          |

`zenith operations wait` 复用回执读取，`zenith ssh connect` 复用 SSH 信息并启动本地 OpenSSH，均不增加一个 API operation。

### Current personal API coverage

API **4.12.0** 提供 **71** 项需要认证的操作，每项都有对应的 CLI 命令。表中也保留了已撤出的操作，供升级时核对。使用 `zenith api operations --output json` 查看本机安装版本的操作清单，使用各命令的 `--help` 查看用法。

| operationId                         | CLI 命令                            | Token 范围                                       | 效果                                                                                  |
| ----------------------------------- | ----------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------- |
| `listExternalServices` | `zenith service list` | `jobs:read` | 列出当前站点已登记的外部服务。 |
| `getExternalService` | `zenith service describe` | `jobs:read` | 查看服务地址和已登记的只读操作。 |
| `issueExternalServiceToken` | `zenith service call` | `jobs:read` | 校验本人任务的归属后，用短期凭据调用指定服务的一项只读操作。 |
| `deleteDevMachine` | `zenith instances delete` | `instances:delete` + `instances:read` + `operations:read` | 按厂商和实例 ID 删除本人的开发机及系统盘。挂载的项目和共享存储保留。 |
| `deleteDevMachineById` | `zenith instances delete-by-id` | `instances:delete` + `instances:read` + `operations:read` | 按平台实例 ID 删除本人的开发机，效果与上一项相同。 |
| `listOfferingImages`                | `zenith offerings images`           | `catalog:read`                                   | 已实现；读取规格镜像，分页完整性可能未知。                                            |
| `listImageCatalog`                  | `zenith images list`                | `catalog:read`                                   | 已实现；一次请求读取平台、个人和有权查看的项目镜像目录，无规格发现或分页。            |
| `initializeCurrentCpuIdentity`      | `zenith auth init-cpu`              | `instances:initialize-cli`、`ssh-keys:read`      | 核验当前独占 CPU 并初始化机器身份，等待登记完成后使用 CPU 机器身份。                        |
| `listMyBucketMounts`                | `zenith storage bucket-mounts`      | `storage:read`                                   | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getMyInstanceMounts`               | `zenith instances mount-info`       | `instances:read`、`storage:read`                 | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getMyInstanceMountsById`           | `zenith instances mount-info-by-id` | `instances:read`、`storage:read`                 | Implemented; Uses the published personal API permissions and exact resource identity. |
| `listDatasets`                      | `zenith datasets list`              | `datasets:read`                                  | Implemented; operates within the authorized dataset.                                  |
| `getDataset`                        | `zenith datasets get`               | `datasets:read`                                  | Implemented; operates within the authorized dataset.                                  |
| `listDatasetFiles`                  | `zenith datasets files`             | `datasets:read`                                  | Implemented; operates within the authorized dataset.                                  |
| `readDatasetFile`                   | `zenith datasets read`              | `datasets:read`                                  | Implemented; operates within the authorized dataset.                                  |
| `writeDatasetFile`                  | `zenith datasets write`             | `datasets:write`                                 | Implemented; operates within the authorized dataset.                                  |
| `createDatasetDirectory`            | `zenith datasets mkdir`             | `datasets:write`                                 | Implemented; operates within the authorized dataset.                                  |
| `renameDatasetFile`                 | `zenith datasets rename`            | `datasets:write`                                 | Implemented; operates within the authorized dataset.                                  |
| `deleteDatasetFile`                 | `zenith datasets delete`            | `datasets:write`                                 | Implemented; operates within the authorized dataset.                                  |
| `createDevMachine`                  | `zenith instances create`           | `instances:create`                               | Implemented; Uses the published personal API permissions and exact resource identity. |
| `createTrainingJob`                 | `zenith jobs create`                | `jobs:create`                                    | Implemented; Uses the published personal API permissions and exact resource identity. |
| `listTrainingJobs`                  | `zenith jobs list`                  | `jobs:read`                                      | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getTrainingJob`                    | `zenith jobs get`                   | `jobs:read`                                      | Implemented; Uses the published personal API permissions and exact resource identity. |
| `cancelTrainingJob`                 | `zenith jobs cancel`                | `jobs:cancel` + `operations:read`                | 已实现；取消本人任务，保留历史、日志与存储。                                          |
| `cancelTrainingJobCreation`         | `zenith jobs cancel-creation`       | `jobs:cancel` + `operations:read`                | 已实现；对尚未返回任务 ID 的创建操作持久化取消意图。                                  |
| `previewOfferingAdmission`          | `zenith offerings admission`        | `catalog:read`                                   | 已实现；只读准入预检，不锁卡、不创建资源。                                            |
| `getTrainingJobLogs`                | `zenith jobs logs`                  | `jobs:read`                                      | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getTrainingMetrics`                | `zenith jobs metrics`               | `jobs:read`                                      | Implemented; Read bounded replica utilization samples.                                |
| `getTrainingMetricsById`            | `zenith jobs metrics-by-id`         | `jobs:read`                                      | Implemented; Read bounded utilization samples by Platform job ID.                     |
| `getTrainingJobReplicas`            | `zenith jobs replicas`              | `jobs:read`                                      | Implemented; Uses the published personal API permissions and exact resource identity. |
| `listMyObjectSources`               | `zenith storage sources`            | `storage:read`                                   | 已实现；可按项目筛选已授权来源。                                                      |
| `listMyObjects`                     | `zenith storage objects`            | `storage:read`                                   | 已实现；按来源列出一页相对对象，支持游标。                                            |
| `presignMyObjectUpload`             | `zenith storage upload-presign`     | `storage:write`                                  | 已实现；需 --yes，将上传 URL 写入新建私有文件，不传文件。                             |
| `presignMyObjectDownload`           | `zenith storage download-presign`   | `storage:read`                                   | Withdrawn in API 4.0.0; use scoped STS credentials for downloads.                     |
| `issueMyBucketSts`                  | `zenith storage sts`                | `storage:read` + `storage:write` + `storage:sts` | 已实现；所选桶或目录的读写授权，需 --yes；凭据写入新建 0600 文件，不输出明文。        |
| `getDevMachineById`                 | `zenith instances get-by-id`        | `instances:read`                                 | Implemented; Uses the published personal API permissions and exact resource identity. |
| `startDevMachineById`               | `zenith instances start-by-id`      | `instances:start`                                | Implemented; Uses the published personal API permissions and exact resource identity. |
| `stopDevMachineById`                | `zenith instances stop-by-id`       | `instances:stop`                                 | Implemented; Uses the published personal API permissions and exact resource identity. |
| `restartDevMachineById`             | `zenith instances restart-by-id`    | `instances:restart`                              | Implemented; Uses the published personal API permissions and exact resource identity. |
| `resizeDevMachineById`              | `zenith instances resize-by-id`     | `instances:resize`                               | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getMySshAccessById`                | `zenith ssh info-by-id`             | `ssh:read`                                       | Implemented; Uses the published personal API permissions and exact resource identity. |
| `requestMyPublicKeyInjectionById`   | `zenith ssh inject-by-id`           | `ssh:inject`                                     | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getMyPublicKeyInjectionStatusById` | `zenith ssh injection-status-by-id` | `ssh-keys:read`                                  | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getTrainingJobById`                | `zenith jobs get-by-id`             | `jobs:read`                                      | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getTrainingJobLogsById`            | `zenith jobs logs-by-id`            | `jobs:read`                                      | Implemented; Uses the published personal API permissions and exact resource identity. |
| `getTrainingJobReplicasById`        | `zenith jobs replicas-by-id`        | `jobs:read`                                      | Implemented; Uses the published personal API permissions and exact resource identity. |
| `cancelTrainingJobById`             | `zenith jobs cancel-by-id`          | `jobs:cancel`                                    | Implemented; Uses the published personal API permissions and exact resource identity. |

取消命令的最小范围为 `jobs:cancel` + `operations:read`；另授予 `jobs:read` 才能通过[个人 API](/reference/personal-api)查询任务实际状态。Use `jobs get` or `jobs get-by-id` to inspect the resulting task state. `--wait` 只等取消回执，不能证明训练已经停止。

### 单独的匿名文档发现

`capabilities` 始终需要有效凭据。这里的匿名文档发现指 OpenAPI 文档和站点维护状态，不计入上述 71 项：

```bash
zenith api schema --output json
zenith --site https://zenith.example.com/pt/api2 api schema --remote --output json
zenith api operations --output json
```

`api schema` 默认离线读取内置契约；`--remote` 从所选站点的 HTTPS origin 匿名读取 `/pt/api2/openapi.json`，不发送 Token，也不会替换内置契约。`api operations` 离线列出当前安装包的命令、scope 和实现状态。升级后以该清单及子命令帮助核对安装版本，并比较平台能力中的 `api_version` / `schema_sha256`，不要假定不同版本兼容。

## 存储与两种挂载边界

普通个人工作流可以查看已分配的逻辑挂载盘：

```bash
zenith storage list --output json
```

这只读取 `storage:read` 范围下的分配结果，返回逻辑磁盘 ID、容器路径和授权来源。它不会证明某台机器已经挂载，也不会泄露物理存储根或猜测资源区。

当前两种改变挂载的场景均通过控制台会话操作：本人可调整同资源区的项目及公共存储，个人盘和自定义路径由平台管理员操作，可从开发机列表的“调整存储挂载”进入（见[开发机管理](/compute/instances)）：

- **重启后挂载**会在存储变更后重启开发机；
- **停机配置**只调整已停止开发机的挂载，提交后保持停机。

个人 Token（包括平台管理员创建的 Token）不能调用这两类管理接口；CLI 不提供手工挂载、原始存储单元、任意路径或 provider 文件系统 ID 的绕过命令。资源区1–4 个人存储和项目存储的专属空间、硬配额和正式挂载契约仍在等待云端确认，不能从分配列表推断个人/项目隔离已就绪；自动个人存储仍按限制阻止挂载，不能回退挂载整个底层存储根。后续进展跟踪 [#31](https://github.com/bjzgcai/Zenith/issues/31)。

## SSH 工作流

私钥始终在本地生成和保存，只上传公钥。先选择尚未使用的密钥文件名，按提示设置口令，保留已有密钥：

```bash
ssh-keygen -t ed25519 -f "$HOME/.ssh/zenith_work"
zenith ssh keys import --public-key-file "$HOME/.ssh/zenith_work.pub" \
  --name work-laptop --output json
zenith ssh inject "$VENDOR" "$PROVIDER_ID" --yes --wait --timeout-ms 90000 --output json
zenith ssh injection-status "$VENDOR" "$PROVIDER_ID" --wait --timeout-ms 90000 --output json
zenith ssh info "$VENDOR" "$PROVIDER_ID" --output json
zenith ssh connect "$VENDOR" "$PROVIDER_ID" \
  --identity-file "$HOME/.ssh/zenith_work"
```

`ssh connect` 和 `worker login` 需要公网 SSH 端点或外部可达的中继；只有内网地址时会在启动 OpenSSH 前提示缺少外部连接入口。临时火山 worker 使用从 CPU 到 GPU 的专用 VPC 路径。

项目成员可见的机器不等于有权登录。`ssh inject` 使用独立状态 URL；超时或中断后先查询 `ssh injection-status`，不要盲目再次提交。`ssh connect` 保留 OpenSSH known-hosts 校验，只使用结构化端点字段，不执行厂商返回的命令或备注。接受新主机前应通过独立可信渠道核对目标与跳板指纹，主机密钥变化会被拒绝。脚本请使用 `ssh info --output json` 并将连接信息作为私密数据；交互式连接需要终端和本地 OpenSSH，不能与 JSON 或 `--no-input` 共用。

删除平台公钥登记、`auth logout` 或撤销 API Token 都不会移除机器已安装的公钥，也不会结束已有 SSH 会话。需要回收登录权限时须另行清理机器授权公钥。

## 回执恢复

网络超时、响应丢失或 `UNKNOWN` 时，保留同一个 intent 和原始幂等键：

```bash
zenith operations recover --intent start-dev-session --wait --output json
zenith operations get "$OPERATION_ID" --output json
zenith operations wait "$OPERATION_ID" --timeout-ms 120000 --output json
```

重复原开发机命令、原参数和原 intent 可恢复原操作并继续观察效果；`operations recover` 只恢复回执，不核实机器状态。记录绑定平台 origin 和实际账号，同一账号更换 Token 后仍可恢复；切换账号或平台不能读取其他上下文的记录。

不能换一个新 intent 重复提交。`UNKNOWN` 只表示结果待核实；即使后来找不到回执，也不能据此认定原操作未执行。超时和 Ctrl-C 只结束本地等待，不会取消远端操作。等待通常每 5 秒检查一次，并遵循服务端 `Retry-After`。

确认操作已处于 `SUCCEEDED` 或 `FAILED` 且无需恢复后，才可以 `operations forget --intent NAME` 清理本地记录。清理不会删除远端资源，但再次使用同名 intent 会生成新键，可能再次执行。取消任务同样需要新的专用 intent，并且只允许取消本人任务。

## Current scope

All 71 authenticated operations in API 4.12.0 have CLI commands. Original instance, SSH and job
commands use vendor/provider coordinates; their `*-by-id` variants use exact Platform ledger IDs.
Creation, dataset files, storage preferences, bucket mounts and training diagnostics are supported.
The operation inventory is verified against executable tests for every command.

Arbitrary host files and migrations, administration, account token management,
browser terminals, raw vendor APIs and console-only mount changes remain outside the personal API.
Do not construct private routes to bypass these boundaries.

完整命令表、权限范围、退出码和契约细节见[个人 API 与 AI 接入](/reference/personal-api)；安装、归档内容、回滚和 Skills 主机路径见仓库的 [CLI 安装说明](https://github.com/bjzgcai/Zenith/blob/main/cli/INSTALL.md) 和 [Skills 安装说明](https://github.com/bjzgcai/Zenith/blob/main/skills/INSTALL.md)。

## 查看我的项目并申请存储凭据

```sh
zenith projects list --output json
zenith projects get "$PROJECT_ID" --output json
zenith storage sources --project-id "$PROJECT_ID" --output json
zenith storage objects --source-id "$SOURCE_ID" --prefix checkpoints --output json
zenith storage sts --source-id "$SOURCE_ID" --duration-seconds 900 --credentials-file ./sts.json --yes --output json
```

使用项目返回的稳定 ID，及该项目来源返回的 `id`；不要用名称或物理桶名替代。
Token 需 `projects:read` 读取我的项目，`storage sts` 签发临时凭据还需三项存储范围和所选桶或目录的读写授权。对象 SDK 的 key 必须包含返回的 `path_prefix`，不能越过该目录。

With the matching machine-credential Platform and CLI update, enrolled CPU and GPU machines can issue storage credentials using their short-lived Zenith token. Machine proofs authenticate only token exchange; reads, creation, training and storage use the exchanged token. A failed exchange stops the request. Current operator role, storage scopes and the selected source's read/write grant remain required. The CLI and its local token agent refresh early enough to cover the requested cloud session; the session plus its clock allowance must fit within the machine token's one-hour lifetime. The default STS duration is 900 seconds. Cloud credentials already issued remain valid until expiry even after machine authorization is revoked.

凭据仅写入新建 0600 文件，不进入终端输出。不要将文件内容粘贴到 AI 对话。
默认有效期 900 秒，最长 43200 秒，Token 需额外预留 60 秒有效期；撤销 Token 不会
立即撤销已签发云凭据。签发不会自动重试。

API 4.5.0 增加天翼 ZOS 临时凭据接入，需管理员完成对应账号、角色和地域的实际权限验证后启用；未启用时返回 503，请勿自动重试或改用长期密钥。使用返回的真实 endpoint 和 region，旧桶保留原地域，新存储优先华北 2。项目桶登记不代表已挂载到开发机。

## Create and inspect workloads

Creation uses a UTF-8 JSON object from a regular file (at most 1 MiB). Use the exact request schema from `api schema`; every current field is supported, including resource zones, storage modes, initial mount aliases, ports, startup commands, training replicas and descriptions. Unknown fields or invalid values fail before dispatch. Specifications can contain private workload data; keep them local.

```sh
zenith instances create "$OFFERING_ID" --file machine.json --yes --intent create-machine-01 --wait --output json
zenith jobs create "$OFFERING_ID" --file job.json --yes --intent create-job-01 --wait --output json
zenith jobs list --project-id "$PROJECT_ID" --page 1 --page-size 50 --output json
zenith jobs get-by-id "$PLATFORM_JOB_ID" --output json
zenith jobs logs-by-id "$PLATFORM_JOB_ID" --log-num 100 --output json
zenith jobs replicas-by-id "$PLATFORM_JOB_ID" --page 1 --page-size 50 --output json
zenith jobs metrics-by-id "$PLATFORM_JOB_ID" --minutes 60 --output json
```

A minimal machine specification is `{"name":"research"}`; a minimal job specification is `{"name":"training","entrypoint":"python train.py"}`. Platform selects permitted defaults and still enforces current admission and funding. Creation requires `instances:create` or `jobs:create` plus `operations:read`. `--wait` waits for the operation receipt, not workload readiness or training completion. Retain the exact spec, offering ID and intent after timeout or interruption. Repeating them recovers the original operation; changing the spec with the same intent fails. The journal stores only a request hash and safe identities, never the specification or file content.

Job list, replicas, logs and metrics return bounded responses; use the explicit pagination, cursor, replica and time-window options in leaf help. Output preserves null diagnostics, truncation and pending indicators. Original job detail/diagnostic commands accept `VENDOR JOB_ID`; `*-by-id` accepts the Platform job ledger ID.

## Datasets and storage preferences

```sh
zenith datasets list --resource-zone 5 --page 1 --page-size 50 --output json
zenith datasets get "$DATASET_ID" --output json
zenith datasets files "$DATASET_ID" --output json
zenith datasets read "$DATASET_ID" --path README.txt --output json
zenith datasets write "$DATASET_ID" --path config.json --file config.json --yes --output json
zenith datasets mkdir "$DATASET_ID" --path results --yes --output json
zenith datasets rename "$DATASET_ID" results outputs --yes --output json
zenith datasets delete "$DATASET_ID" --path outputs --yes --output json
zenith storage bucket-mounts --output json
zenith instances mount-info-by-id "$PLATFORM_INSTANCE_ID" --output json
zenith projects storage-paths "$PROJECT_ID" --output json
zenith projects set-storage-path "$PROJECT_ID" --body-file preference.json --yes --output json
```

Dataset `files` and `read` now use the instance read-only mount route by default inside the Linux instance that mounts the dataset: CLI authorizes the dataset, verifies the selected instance's mount observation (`--instance`, machine enrollment, or `ZENITH_CPU_INSTANCE_ID`), and reads the verified local read-only mount (`--local` remains compatible optional syntax). A missing mount fails with `local_dataset_mount_unavailable` instead of falling back to the fixed file service or mutating mounts; attach the dataset with `--mount-disk` at creation or via the console. Writes read bounded local bytes and encode them as base64; mutation flags require `--yes` and no dataset mutation is retried or journaled. `--recursive` explicitly enables recursive deletion. Dataset scope and paths remain server-authorized, not arbitrary host filesystem access.

A preference file contains either `{"binding_id":"<binding-id>","mount_path":null}` to reset a legacy path or `{"binding_id":"<binding-id>","mount_aliases":[{"mount_path":"/research","directory":null}]}` for explicit aliases. It must match one complete schema form. Preferences affect future workload mounts; these commands do not remount a running machine. Existing manual mount administration remains outside the personal API.

## Placement selectors

`offerings images OFFERING_ID --resource-zone ZONE` restricts image discovery to one storage
zone. `offerings admission OFFERING_ID --workload instance --vendor VENDOR --storage-mode MODE`
forwards explicit placement constraints. Storage modes are `auto`, `personal`, `without_personal`
and `without_personal_project`. Admission is advisory and creates no reservation.

## Temporary GPU sessions and deletion

From a mounted directory on a running Volcengine zone 5 or Baidu zone 10 CPU machine:

```sh
zenith worker launch
zenith worker launch --type a100 --gpu 2
zenith worker launch --type pro6000 --gpu 1
```

Choose the model and GPU count from `zenith resources`. The CLI creates a GPU in the same
resource zone, mounts the shared working directory and starts a detached controller on the
launching CPU. That controller owns the main task terminal, GPU SSH and Platform heartbeats;
the foreground CLI only attaches to input/output. No manual tmux setup is required.

With CLI 0.2.9 and the coordinated API 4.15 Platform update, laptop sleep, laptop-to-CPU SSH
loss and closing or cancelling an attached foreground terminal only detach. Keep the launching
CPU online. Main-task completion, exit from the main shell and `worker kill` request immediate
deletion, preserving shared storage and deleting the system disk. All GPUs continuously below
5% compute utilization for two hours also trigger deletion, even during a running task or login.
Any card at or above 5% resets the interval. Missing, stale or incomplete samples are unknown.
CPU-only specs are excluded. Login and controller heartbeats never reset GPU idle time.
Card-hour charging continues while retained.

```sh
zenith worker launch --gpu 1 -- python train.py
# Ctrl-] detaches; later, on the same launching CPU/account/configuration:
zenith worker login "$INSTANCE_ID" --attach
# An independent shell or additional command:
zenith worker login "$INSTANCE_ID"
zenith --no-input worker login "$INSTANCE_ID" -- nvidia-smi
```

Default `worker login` remains an independent SSH session. Exiting it never deletes the worker.
`--attach` returns to the original task terminal: closing it or pressing Ctrl-] only detaches,
while typing exit in the main shell deliberately completes the main task. Neither login mode
replaces the controller or resets GPU idle time. Main-task completion and reclamation may delete
the GPU during another login. Preserving a main task across CPU reboot is outside this design;
reattachment cannot recreate a lost controller or main terminal. Controller loss alone does not
reclaim an activated worker; the Platform GPU idle rule still applies.

Worker creation and cleanup require `instances:read`, `instances:create`, `instances:delete`,
`operations:read`, `catalog:read`, `storage:read` and `ssh:read`. Project-backed launches also
require `projects:read`. Both providers generate a fresh temporary SSH key, so no account-key
registration or `ssh-keys:read` scope is required. Remove `--identity-file` from `worker launch`.
Baidu requires compatible CLI, Platform and Slave versions reporting
`temporary_worker_ssh_supported`; missing support stops before creation. Volcengine uses its
private VPC listener and Baidu retains its configured BLB endpoint. Host trust is bound to the
exact Platform instance ID, including when a BLB port is reused. The private key is retained in
the original client's private configuration store for reconnection, scoped to the site and account.
Use that same configuration directory for `worker login`; the client removes retained credentials
after confirming deletion. Neither `worker login` nor ordinary `ssh connect` cancels the worker's reclamation deadline.
Older personal tokens may need the deletion scope before a temporary GPU can be launched.

With the CLI 0.2.4 and coordinated Platform update, personal-token launches use their temporary
SSH key without waiting for optional managed GPU CLI enrollment. CPU machine credentials still
wait for the promised GPU identity. Readiness output names the waiting stage; a terminal
initialization failure ends the wait and proceeds to the normal receipt-bound cleanup.
The source CPU's VPC route and the Slave's bootstrap SSH route are separate: a working direct
worker connection does not establish that managed enrollment has completed.

With coordinated Platform and Slave support, private Volcengine GPU CLI initialization can use
an existing enrolled CPU owned by the same account in the same region. The CPU must be running,
exclusively owned and reachable through its public SSH listener. Platform selects this relay
automatically and verifies both SSH host keys. Without an eligible CPU, initialization waits;
increasing the CLI timeout does not create a relay. Public GPU initialization remains direct.

Setup and cleanup each default to ten minutes; `--timeout-ms` overrides each phase, not the
worker's connected lifetime. The Platform reconstructs the GPU idle interval from persisted
raw samples across restarts. It retains a separate two-hour creation fallback if no controller
ever connects. A new `worker launch` creates another machine; older workers do not gain this
policy retroactively.

The Platform advertises `worker_gpu_idle_seconds: 7200` and `worker_gpu_idle_threshold_pct: 5`;
new CLI launches require both. This policy uses per-card compute utilization, not VRAM or an average.
The owner-only worker-session API supports reading status and reporting connect, heartbeat,
disconnect, completion and explicit kill. Old connection notifications cannot affect a newer
session, and reconnection is rejected once deletion has started. Creation outcomes that remain
unknown must still be recovered with the original creation intent before choosing a cleanup target.

Direct `instances delete` and `instances delete-by-id` commands require `--yes --intent`.
With `--wait`, deletion is confirmed only by an explicit `DELETED` ledger tombstone. It can
be stale with an unchanged last live timestamp; a 404 response alone is not proof of deletion.
Reuse the original intent after interruption or uncertainty instead of submitting a new mutation.

## Reusable training configuration

Training (`job submit`, YAML and `jobs create`) and temporary GPU workers use a common mount default. With a source machine, Platform inherits its complete observed authorized mounts: personal/project/public storage, assigned disks, datasets and native buckets. Physical sources, bucket prefixes, destinations and read/write modes are retained. Available but unmounted storage is not added. Explicit disk and bucket selections are additive. Source selection uses `--from`, `ZENITH_CPU_INSTANCE_ID`, or enrollment; it never chooses an arbitrary running CPU.

Without a source, no storage is mounted automatically. Supply `--image URL` and use `--resource-zone ID` when placement is ambiguous. Commands run from the image directory; an optional `--workdir` names an absolute directory inside the remote image. Local files are never uploaded. CPU shared-directory workflows still verify the directory before running, and worker cleanup preserves mounted files. Volcengine workers still require access to their private SSH endpoint.

Preview exposes `mount_source` as the source Platform ID or `none`. Direct API clients omitting this new field retain existing defaults. Inheritance needs `instances:read` and `storage:read`; incomplete observations and revoked grants fail before creating compute. SDK credentials for a bucket alone are not a mount.

On the source development machine's mounted personal or project directory:

```sh
zenith job config --gpu 1 -- python train.py
zenith job submit --dry-run
zenith job submit
zenith job submit --config experiments/train.yaml --nodes 2 -- bash train.sh
```

With a CLI supporting this workflow format, `job config` generates `zenith_config.yaml` from
the verified storage, working directory and any explicitly selected image. With the coordinated
source-image Platform update, it also captures the observed source image automatically. It never submits a job or
overwrites an existing file. Choose another `.yaml` or `.yml` output with `--file PATH`.
Workflow files are YAML only; JSON workflows and the old default filename are not supported. The file contains
`schema_version: 1`, an argument-array `command`, GPU type/count or an exact `offering`, `nodes`,
`image`, optional `project`, `workdir`, `execution_class`, `envs`, `mount_disks` and `mount_buckets`.
For example, a minimal YAML workflow can contain:

```yaml
schema_version: 1
name: training
command: [python, train.py]
workdir: .
gpu: 1
nodes: 1
envs:
  SEED: '42'
image: registry.example.com/team/pytorch:2.7
```

Commands remain literal argument lists. Quote environment values that look like numbers or
booleans. Comments and multiline strings are supported, while duplicate keys, multiple
documents, custom tags and aliases are rejected.

Without a supplied command, fill the empty command list before submission. Shell variables
and credentials are not imported; environment values are edited explicitly.

`job submit` automatically reads only the current directory's default file, or an explicit
`--config FILE` / `-c FILE`. Command-line flags override corresponding saved settings, and
arguments after `--` replace the saved command. Relative work directories are anchored to the
config file, while explicit `--workdir` is anchored to the caller. Extra mount flags append to
saved mounts. The captured image stays fixed until edited; omit `image` to inherit the current
source image at submission. Normal source, resource-zone, project, image and mount checks apply.
Generation and workflow submission use the normal training planner's read permissions.

The former raw JSON format containing `offering_id` and `request` now uses the advanced
`job submit --request-file FILE` input. It preserves explicit request fields, applies the mount-source rule when storage controls are omitted, skips workflow auto-discovery and rejects workflow/shape/command overrides.
Old request files passed to `--config` fail locally with migration guidance. Low-level
`jobs create OFFERING_ID --file FILE` applies the same mount-source default. Explicit legacy storage switches and path overrides retain their API semantics.

## 排查训练与连接问题

先核对账号、项目和精确的任务或实例 ID。仅有名称时从列表确认目标；提交结果未知时，用原 intent 查询回执，避免重复提交。

- **没有日志或训练没有进展**：先用 `job status` 判断是否还在处理创建或排队，再查询副本、日志和同一时段的指标。确认日志对应的 `worker_id`；空日志或暂无指标不能证明任务卡死。
- **某个副本失败**：保留该副本的状态、结束时间、退出码和错误信息，再查看它结束前的日志。另一个副本的输出不能解释当前副本的失败原因。
- **有创建回执但 SSH 连不上**：查询精确实例的状态、`stale` 和 `last_seen_at`，再查 SSH 端点。回执成功不等于机器已就绪或网络可达。
- **GPU 上缺少工作目录**：查询该实例的挂载配置，并与原预览中的资源区和路径对照。`complete=false` 表示清单不完整；路径已配置后，仍需在机器内检查文件是否可读。

需要协助时，提供现象与影响、站点与项目、任务或实例 ID、查询时间和时区、最后观测、脱敏错误以及尚待核实的问题。响应没有返回观测时间时写“未返回”，不要用查询时间代替。凭据、私钥、签名 URL 和完整环境变量留在本地。

## STS session expiry

`zenith storage sts` requests one session for the specified duration. Use the provider's
returned expiry as the authorization deadline. Zenith does not inherit STS selections into
workloads, renew cloud sessions, or inject a Python supervisor. After expiry, request a new
session explicitly. Native storage mounts and Zenith login-token renewal remain independent.
The blank-machine installation request uses a separate Python 3 standard-library script.

## 实验产物与指标上报

在已激活的 Python 3.10+ 虚拟环境中运行 `zenith sdk install wandb`，安装当前站点提供并经签名校验的 Zenith SDK。已初始化的 CPU/GPU 开发机与支持实验上报的训练任务可在脚本中使用 `import wandb`，按实验 project 整理多个独立 run。

实验 project 与资源项目分别管理。查看共享结果不授予任务、文件或上报权限；开发机需保留当前有效的 `experiments:write` 权限。新建 run、参数和标量指标上报、曲线比较、产物引用以及断网补传的完整步骤见[实验产物（Beta）](/workloads/experiment-artifacts)。
