# invoice-issue 安装与更新说明

当用户要求安装、更新、重装或修复本 Skill 时，先完整阅读远程[安装与更新说明](https://download.ningmengyun.com/Skills/invoice-issue/invoice-issue-install.md)，以远程文档的最新步骤和目标版本为准。随包同名文档仅作辅助参考，不能代替远程最新版；远程文档不可读时说明具体原因，不据本地副本认定最新版本或宣称更新完成。本文约定安装目标、更新机制和数据保护要求；实际处理结合远程最新指引和本地入口本次返回的结果执行。

## 当前发布信息

- version: 0.1.9
- Skill 目录名：`invoice-issue`

## 本地入口

<!-- skill-launcher-bootstrap:start -->
### 启动器缺失时补齐

默认包 `invoice-issue-0.1.9.zip` 不含启动器；`invoice-issue-0.1.9-with-launcher.zip` 包含五个平台启动器。两包的说明和其他资料相同，按同一流程使用。

识别当前 OS/CPU，只检查下表对应的本地入口。文件存在时直接使用，不重复下载；仅当该文件确实缺失时，由 Agent 使用当前环境可用的下载工具，从对应地址下载启动器并保存到指定位置。不要下载其他平台的入口。

| 当前 OS/CPU | platform | 启动器下载地址 | 保存位置（相对于本 Skill 根目录） |
| --- | --- | --- | --- |
| Windows x64 | windows-amd64 | [下载启动器](https://download.ningmengyun.com/Skills/invoice-issue/bin/windows-amd64/skill-launcher-0.1.9.exe) | `launchers/windows-amd64/skill-launcher.exe` |
| Linux x64 | linux-amd64 | [下载启动器](https://download.ningmengyun.com/Skills/invoice-issue/bin/linux-amd64/skill-launcher-0.1.9) | `launchers/linux-amd64/skill-launcher` |
| Linux ARM64 | linux-arm64 | [下载启动器](https://download.ningmengyun.com/Skills/invoice-issue/bin/linux-arm64/skill-launcher-0.1.9) | `launchers/linux-arm64/skill-launcher` |
| macOS x64 | darwin-amd64 | [下载启动器](https://download.ningmengyun.com/Skills/invoice-issue/bin/darwin-amd64/skill-launcher-0.1.9) | `launchers/darwin-amd64/skill-launcher` |
| macOS ARM64 | darwin-arm64 | [下载启动器](https://download.ningmengyun.com/Skills/invoice-issue/bin/darwin-arm64/skill-launcher-0.1.9) | `launchers/darwin-arm64/skill-launcher` |

文件已经存在但无法执行时，先说明实际错误，按环境允许的方式处理权限或占用问题，不把执行失败当成文件缺失反复下载。Linux/macOS 需要执行权限。下载失败或平台不支持时停止并说明原因，不宣称入口已就绪。

下载必须匹配本 Skill、当前版本 `0.1.9`、当前平台和当前发布环境，不跨 Skill 共用同名入口。远程安装说明要求更新版本时，按原有完整清理重装流程处理，不把新版入口拷入旧版安装混用。

补齐后按当前安装或业务步骤调用对应入口：普通检查使用 `check`；用户明确完整重装时，仍按原有规则使用 `check --reinstall`，补齐入口不代替完整重装。按本次返回结果处理并复查，再使用返回的 `nextInvocation` 继续。下载和本地文件准备由 Agent 执行；启动器继续负责检查和业务调用，不自行下载或解压。
<!-- skill-launcher-bootstrap:end -->

识别当前 OS/CPU，运行 `launchers/<platform>/skill-launcher`；Windows 对应入口名为 `skill-launcher.exe`。支持的平台为 `windows-amd64`、`linux-amd64`、`linux-arm64`、`darwin-amd64`、`darwin-arm64`。调用前先按本节入口补齐规则确认对应文件已存在。

按程序返回结果处理，完成后复查；仅在返回 `ready` 后按其 `nextInvocation` 进入原业务流程，不把本地就绪当作业务成功。

普通只读 `check` 使用随包版本，不单独要求预先获取线上版本；安装、更新、重装或修复前仍须先阅读远程安装文档。明确更新或业务版本检测报告阻断时，以远程最新指引和目标版本为准，再按本次程序结果处理。普通权限或同版本可用性问题按返回原因修复并复查，不套用完整清理要求；版本更新、用户明确要求完整重装或本 Skill 安装内容混版时，执行下面的完整清理后重装流程。

用户仅要求更新时，先比较当前安装版本与远程目标版本。版本一致、安装状态已确认无混版或损坏，且没有未解决的版本检查阻断时，告知已是最新版本，不下载、不清空，也不执行 `check --reinstall`。无法确认版本或安装状态时先核实，不能只凭版本文字或本地 `ready` 跳过已有阻断。实际版本更新按下面的完整清理后重装流程处理。

用户明确要求完整重装（包括同版本重装）时，先按远程安装说明确认目标版本，再用当前平台入口执行 `check --reinstall` 并按本次返回结果处理。完成重装后移除该参数，使用普通 `check` 复查就绪。`--reinstall` 仅用于 `check`；普通检查或权限修复不携带，`run` 不接受。

生成命令时一次只给一条可独立执行的命令；多步骤任务必须拆分执行，失败时先展示错误和修复建议，再生成下一条命令。

## 版本检测与强制更新

1. 本 Skill 的业务程序保留自动版本检测。版本与当前发布要求不一致，或版本检查最终失败时，必须阻断受控远程业务，不能使用旧版本或跳过检查继续。
2. 命令明确报告版本不符合要求，或用户要求“更新并重装skill”时，立即完整阅读远程 `https://download.ningmengyun.com/Skills/invoice-issue/invoice-issue-install.md` 的最新安装文档（命令提供 `install_doc_url` 时读取该地址），再按最新指引和入口本次返回的结果处理更新。
3. 本地入口就绪只代表环境可用，不代替业务版本检测；不能因旧内容仍可运行而绕过强制更新。
4. 版本错误前可能已经产生本地任务状态；保留原 taskId、输入、提交标记及结果，不把版本错误解释为整次任务从未开始。

## 完整清理后重装（强制）

本节仅适用于版本更新、用户明确要求完整重装（包括同版本重装），或本 Skill 安装内容混版。普通权限修复和同版本可用性问题按程序返回的对应动作处理，不清空整个已安装 Skill。

1. 确认当前 Agent 实际加载的本 Skill 安装目录和入口返回的本 Skill 处理范围；不能把工作区、父目录、其它 Skill 或用户资料目录当成清理目标。
2. 先停止本 Skill 相关进程，确认没有仍在使用的旧安装内容。状态不明时停止清理并说明原因，不强制覆盖。
3. 将必要的用户配置、凭据配置、任务记录和未完成业务状态保留到本 Skill 安装目录之外。备份不作为后续混合使用新旧程序的来源。
4. 实际执行版本更新或明确完整重装时，按远程目标版本处理：先清空本 Skill 范围内的全部旧安装内容，再重新建立当前版本。禁止覆盖合并、只替换部分内容、复用旧安装残留或同时使用不同版本内容。
5. 完整重装后只恢复必要的用户配置和业务状态；不得从备份恢复旧程序或旧配套内容。原工作区、用户输入、报告和其它 Skill 不属于安装清理范围。
6. 本地入口与本次执行内容必须同属当前发布版本，不得使用旧入口搭配新版内容。按入口本次返回的结果复查；本地检查通过后可继续本地操作，受控远程业务仍须通过原有版本检测。
7. 若 Agent 支持刷新、重载或重新索引 Skill，执行对应动作，确认后续读取实际生效的安装目录。

## 失败与任务恢复

- 操作被环境权限或工具能力阻断时，报告具体失败并停止，不宣称已经完成。
- 更新或验证失败时保留用户配置与任务记录。可以恢复必要的用户数据，但不能回退旧版本绕过已生效的业务阻断。
- 已有 taskId 按原业务规则续查；已有提交标记或结果不明时先核实状态，不清理标记、不创建新任务重提交。
- 完整重装不会自动授予再次执行业务的权限；只有原任务规则和真实状态确认可以继续时，才恢复该操作，不无条件重试开票。

## 完成后动作

安装、更新或重装完成并验证生效后，必须立即阅读已安装 Skill 同级 `README.md`，并将 `README.md` 全文完整原样输出给用户；不得修改、概括、精简、重排、删减或只输出其中要求，不等到后续业务执行时才输出。

若后续仍有业务，完成上述动作后回到本地 `SKILL.md`，按原授权与任务状态继续；否则说明实际安装和验证结果后结束。
