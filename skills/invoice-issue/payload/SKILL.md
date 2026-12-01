---
name: "invoice-issue"
display_name: "柠檬云AI开票（每月免费1万张开票额度）"
display_name_en: "Lemon Cloud AI Invoicing (10,000 Free Invoices per Month)"
description: "全行业适用的AI开票员技能（每月免费享10000张开票额度），专为财务、会计、财税从业者打造的全场景发票开具与管理工具，覆盖文字/语音开发票、ERP订单批量开发票、非结构化资料开发票三大核心场景，提供开发票全流程标准化服务，一站式解决人工逐票核对效率低、重复报销管控难、开发票信息易出错等财税工作痛点。"
description_zh: "全行业适用的AI开票员技能（每月免费享10000张开票额度），专为财务、会计、财税从业者打造的全场景发票开具与管理工具，覆盖文字/语音开发票、ERP订单批量开发票、非结构化资料开发票三大核心场景，提供开发票全流程标准化服务，一站式解决人工逐票核对效率低、重复报销管控难、开发票信息易出错等财税工作痛点。"
description_en: "An AI invoicing assistant skill for all industries, with a free monthly allowance of 10,000 invoices. Designed for finance, accounting, and tax professionals, this comprehensive invoice issuance and management tool covers three core scenarios: issuing individual invoices via text or voice, batch invoicing from ERP orders, and invoicing from unstructured source materials. It provides standardized services throughout the invoicing process, offering a one-stop solution to finance and tax challenges such as inefficient manual invoice-by-invoice checks, difficulty controlling duplicate reimbursements, and error-prone invoice details."
version: "0.1.9"
---

# 发票开具

本 Skill 是发票开具的短执行入口。Agent 负责把用户输入整理成安全的开票任务，走本地 CLI 预检、草稿检查、预览、明确确认、正式提交、权限认证和结果查询链路；详细字段、命令、风险和错误规则按下方参考路由读取。

## PowerShell UTF-8 初始化（Windows 强制）

在 Windows 上，只要使用 PowerShell 调用本 Skill 的本地可执行文件，必须在同一个 PowerShell 进程中、首次调用可执行文件之前执行：

```powershell
$Utf8NoBom = New-Object System.Text.UTF8Encoding($false)
[Console]::InputEncoding = $Utf8NoBom
[Console]::OutputEncoding = $Utf8NoBom
$OutputEncoding = $Utf8NoBom
```

- 若执行工具会为每条命令新建 PowerShell 进程，必须把上述初始化和本地可执行文件调用放进同一个脚本块；不得只在上一条已经结束的 PowerShell 命令中初始化。
- 该初始化只规范 PowerShell 与本地可执行文件之间的控制台、标准输入、标准输出和管道编码，不会改变 HTTP 请求编码，也不能替代文件编码控制。
- 创建传给本地可执行文件的 JSON 或文本文件时，必须写成 UTF-8 无 BOM；使用 `[IO.File]::WriteAllText($path, $content, $Utf8NoBom)`，不得依赖 `Set-Content`、`Out-File` 的默认编码。

## 安装、版本检测与自动更新

安装、更新、重装或修复本 Skill 前，必须先完整阅读远程[安装与更新说明](https://download.ningmengyun.com/Skills/invoice-issue/invoice-issue-install.md)，以远程文档的最新步骤和目标版本为准，再按本地入口本次返回的结果执行。随包同名文档仅作辅助参考，不能代替远程最新版；远程文档不可读时说明具体原因，不据本地副本认定最新版本或宣称更新完成。

本 Skill 保留自动版本检测与强制更新。版本不符合当前发布要求，或版本检测最终失败时，必须阻断受控远程业务；本地入口返回 `ready` 不能代替业务版本检测。

若命令返回“当前 skill 版本过低，无法执行”、`skill_version_outdated` 或明确的版本不一致结果，Agent 必须立即完整阅读远程 `https://download.ningmengyun.com/Skills/invoice-issue/invoice-issue-install.md` 的最新安装文档（命令提供 `install_doc_url` 时读取该地址），再按最新指引和入口本次返回的结果完成更新与重装，无需等待用户再次确认。用户说“更新并重装skill”时，也立即按同一流程执行。该规则优先于普通错误重试、降级或继续执行规则。

用户仅要求更新时，先按远程安装说明比较当前安装版本与目标版本。版本一致、安装状态已确认无混版或损坏，且没有未解决的版本检查阻断时，告知已是最新版本，不下载、不清空，也不执行 `check --reinstall`。无法确认版本或安装状态时先核实，不能直接认定已是最新。实际版本更新按远程指引完整清理后重建。

用户明确要求完整重装（包括同版本重装）时，先按远程安装说明确认目标版本，再调用当前平台入口的 `check --reinstall`；即使版本相同也按本次返回的完整重装计划执行。完成重装后移除该参数，使用普通 `check` 复查就绪。普通检查与权限修复不带 `--reinstall`，不得把该参数传给 `run`。

实际执行版本更新或明确完整重装前，先保护必要的用户配置与任务状态，再清空本 Skill 范围内的全部旧安装内容并完整重装，禁止覆盖合并。更新后复查并按安装说明完整原样输出 `README.md`；继续业务前核实原任务状态，不自动重放已提交或结果不明的操作。

## 本地入口与执行约定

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

确认当前 OS/CPU 对应的本地入口已就绪后，运行同级目录中的对应入口：

| 平台 | 本地入口 |
| --- | --- |
| Windows x64 | `launchers/windows-amd64/skill-launcher.exe` |
| Linux x64 | `launchers/linux-amd64/skill-launcher` |
| Linux ARM64 | `launchers/linux-arm64/skill-launcher` |
| macOS x64 | `launchers/darwin-amd64/skill-launcher` |
| macOS ARM64 | `launchers/darwin-arm64/skill-launcher` |

Windows 示例：

```powershell
& ".\launchers\windows-amd64\skill-launcher.exe" check
```

按程序返回结果处理，完成后复查。仅在本次返回 `ready` 后使用 `nextInvocation` 继续；不得略过阻断结果。`nextInvocation` 是完整参数数组，第一个元素是调用入口，其余元素是调用参数，已包含业务参数边界。将本次结果记为 `$check` 时，PowerShell 按以下方式保存调用前缀：

```powershell
$invocation = @($check.nextInvocation)
$launcher = $invocation[0]
$launcherArgs = @($invocation | Select-Object -Skip 1)
```

后续示例的 `& $launcher @launcherArgs` 和 `{EXECUTABLE}` 都表示上述程序返回的完整调用前缀，只在其后追加本次业务参数；其它平台按参数数组的相同顺序执行，不拼接 shell 字符串。不得根据历史输出猜测调用位置，不混合不同次返回的参数。

入口与业务命令的 stdout、stderr 必须分开处理，不追加 `2>&1`。业务尚未就绪时按程序返回结果继续，不把入口检查结果当作业务成功，也不自动重放已提交或结果不明的操作。

普通只读 `check` 使用随包版本，不单独要求预先获取线上版本；这不代替安装、更新、重装或修复前读取远程安装文档。本地操作可在本地检查通过后执行；受控远程业务仍由原有版本检测决定是否放行。安装处理的步骤和目标版本以远程安装文档为准。

首次加载本 Skill 时，必须先阅读同级 `README.md`，并立即将 `README.md` 全文完整原样输出给用户；不得修改、概括、精简、重排、删减或只说明其中要求。未满足 README 的前置要求时，先说明再进入业务。

## 触发与任务判定

触发：发票开具、开票、数电票开具、蓝字发票开具、单张开票、批量开票、开票权限认证、开票权限延长、开票结果查询。

先判定是新任务还是继续任务：

- 新任务：用户重新提供或修改购方、销方、票种、商品、金额、税率、备注、文件内容等任一开票要素。新任务必须重新整理 input JSON，重新执行 `issue-batch-invoice-info-check`，重新生成预览。
- 继续任务：用户明确承接刚才同一任务，例如 `确认开票`、继续刚才那张、查看刚才开票结果、我已完成扫码。只在这种情况下复用当前任务状态。
- 无法确定时按新任务处理，不得复用历史预览、历史 task JSON 或历史正式 payload。

## 快速开始（Agent Quickstart）

`issue-from-output` 的 stdout 是报告文字，不是 JSON。命令返回后，读取本次显式 `--task-file "<task.json>"` 对应任务文件的 `issue_result`；原始查询字段位于 `issue_result.issue_status_response`，报告路径、正文和保存错误也从该文件读取，不扫描目录找任务。`issue-auth-workflow` 成功调用的认证摘要仍从 stdout JSON 读取。

1. README 门禁：首次使用发布包，或用户询问如何使用、如何配置时，必须读取 `./README.md`，并保留其中面向用户的准备说明。
2. 确认入口就绪：执行本地入口，按本次返回结果处理并复查；仅在 ready 后使用本次 nextInvocation，不用业务命令代替入口检查。
3. 确认本地配置：工作区只保存 API Key 和 workspace，不保存“当前企业”、`uscc` 或 `companyInfo`。不得要求用户公开任何密钥；应通过 `workspace-config-writer` 或文档中的安全配置路径引导本地写入。
4. 业务执行前先预检：执行 `task-preflight-check`；若用户已提供销售方企业名称或税号，可追加 `--enterprise-name`。开票预检帮助选择本次已绑定企业，预检通过不代表税局已登录。若返回 `apikey_confirmation_required`，先询问用户沿用当前已配置 API Key 还是更换新 API Key；用户确认沿用后，重新执行预检并追加 `--use-config-apikey`。若缺少 `workspace_dir`，除非用户要求其他可写目录，否则使用默认 `workspace` 目录。
5. 写入每张发票前，AI/Agent 必须先判断购方是自然人还是企业/单位，并把结果写入 `invoices[].purchaserInfo.isNaturePerson`。
6. 若购方被判断为企业/单位/个体工商户/其他组织，且用户未提供购方统一社会信用代码或纳税人识别号，必须先主动执行 `issue-search-enterprise --query "<购方名称>"` 作为税号参考查询；不得跳过该命令直接生成预览。该命令使用本地配置中的 API Key；缺少配置时先通过 `workspace-config-writer` 配置。查询到 1 个候选时可写回购方名称和税号；查询到多个候选时必须先展示候选让用户选择，也要明确用户可回复“不选择/继续”来生成不带购方税号的普通发票草稿；查询无结果、普通失败或超时时，说明未自动补齐税号并继续普通发票草稿。若入口或业务命令返回阻断结果，必须按其结果处理，不得按普通查询失败继续。
7. 构造标准原始输入：根对象必须显式包含本次销售方 `uscc` 和顶层 `invoices[]`；即使只开 1 张发票，也必须是 `invoices[]` 中的 1 个元素。创建 input JSON 前必须逐张确认 `invoiceType`，只允许普通发票或增值税专用发票及文档声明的别名，Agent 不得根据纳税人身份自行推断票种。单次最多 200 张，且正式开票请求体不超过 5242880 字节。超过任一上限时按原顺序拆成多次提交，不要把超限输入交给检查命令。拆批时为本次全部发票建立本地台账，记录原始序号、所属批次、购方名称、价税合计和本地流水号；每批结果返回后回写成功、失败、结果不明或未返回，并保留失败原因和成功票的数电票号码。不要自动重开。用户以后明确要求重开时，只取出失败和未返回的票重新检查、预览并等待确认；成功票和结果不明的票不放入重开请求。
8. 执行 `issue-batch-invoice-info-check --input <input.json> --pretty` 创建当前任务。读取本次命令返回的检查结果、完整任务路径和预览，不使用旧任务结果代替。后续命令中的 `<task.json>` 必须替换为本次返回的完整任务路径，提交、续查和认证均显式传入 `--task-file "<task.json>"`；不依赖工作区的全局当前任务指针。
9. 若检查结果返回阻断缺失字段，必须带上发票序号一次性询问；若返回企业购方候选，企业搜索仅作参考，用户可选择其中一个写回，也可不选并继续普通发票草稿/预览，不能默认取第一条。
10. 校验通过后，读取可用的预览 Markdown 文件并原样渲染；文件不可用时，完整原样展示本次 `check_result.invoice_preview_markdown`，并单独说明 `check_result.invoice_preview_markdown_error`。HTML 票样生成失败（`invoice_preview_generated=false`）时说明 `check_result.invoice_preview_error`，不展示失效票样链接；HTML 失败不阻断文本预览及后续流程，完整文本预览展示后仍须等待用户明确确认。只有 HTML 和本次完整文本预览均不可用时才停止提交，不能手工拼预览。所有网页链接和本地链接都必须按正文中的原始裸文本逐行展示，不得包装成“点击查看”“打开发票”“下载 PDF”等短文本链接。执行检查后不得以“正在构造 JSON”“现在执行检查”或类似进度描述结束本轮；若 `validation_passed=true` 且已生成完整文本预览，本轮只有在完整展示预览并提示用户回复 `确认开票` 后才能结束；模糊回复不能作为正式确认。
11. 只有在已完整展示当前预览后，收到用户明确 `确认开票` 时，才执行 `issue-from-output --task-file "<task.json>" --confirm-preview --pretty`。`--confirm-preview` 表示 Agent 已取得用户对当前预览的明确确认；生成预览的同一轮、尚未展示完整预览或用户仅模糊同意时禁止携带该参数。命令提示重复开票或登录问题时，按实际原因停止并处理，不能把阻断当作提交成功。命令错误中的安全登录地址必须按原始裸文本完整展示，并一律称为“手动登录网页入口”，只提示用户打开网页并按页面指引完成登录；用户确认登录完成后复用同一任务重试。不得把手动登录网页入口解释成二维码、扫码链接或权限认证入口。若错误属于登录状态查询失败、快速登录请求失败、`status_assessment=unknown`、`region_switch_rate_limited` 或未分类异常，仍须先原样说明实际原因，不得判断登录失效、不得自行拼接安全登录地址、不得自动重试；链接存在只表示提供人工入口。不得手工修改任务状态中的 `invoice_preview_confirmed`，也不得自行构造或提交正式开票 payload。
12. 本次开票查询业务响应同时满足 `code=2015`、`data.status=-1`，且没有 `resultCode=2` 或其他待确认结果（典型 `message` 为“请先扫码验证获取开票权限”，`list` 可为空）时，必须进入本步，不能只报告开票失败或停在失败原因分析。逐票 `resultCode=0` 且原始 `reason` 明确要求开票权限人脸、实人或扫码验证时也应解释并引导认证，但不因此取得原任务恢复重提资格，整任务 `data.status=1` 时仍可能有此类失败票。先按 [认证触发判断](references/invoice-issue-auth-extend.md#何时进入开票权限认证) 区分字段层级、排除普通登录问题与结果待确认；`data.status=0` 不触发认证，`resultCode=2` 优先提醒用户前往电子税局确认。先向用户说明需要由本人在 APP 完成认证，随后执行 `issue-auth-workflow --task-file "<task.json>" --action start --pretty`。命令返回登录问题时，原样展示实际原因和手动登录网页入口。`start` 的 PNG 或二维码 Markdown 保存失败时，说明本次目标路径的权限或占用错误，不能宣称可扫码或已保存，不自动反复请求二维码；按错误处理修复当前任务固化的目标位置，不能仅修改 workspace 配置就认为该路径已改变。成功时直接解析 stdout JSON；展示供用户扫码的二维码或认证扫码指引前，必须确认本次 `start` 结果同时具备非空的 `issue_auth_result.qrcode_markdown_path`、`issue_auth_result.qrcode_list` 和 `issue_auth_result.qrcode_image_paths`，再读取二维码 Markdown。Markdown 必须在每个平台名称下使用“二维码图片路径：<绝对 PNG 路径>”明确告知用户这是对应二维码的本地文件路径；禁止输出 `MEDIA:`、`data:image/png;base64,...`、任何二维码 Base64、二维码原文、`content`、`rzid` 或内部认证编号，也禁止在目录中自行搜索认证文件。Markdown 必须标明“国家网络身份认证APP”“电子税局APP”和 5 分钟失效提示；明确告知用户任选一个二维码扫码即可，不得要求两个都扫。等待用户说明已完成后，再执行 `issue-auth-workflow --task-file "<task.json>" --action verify --pretty`。`verify` 优先读取本次可用的 `issue_auth_result.verify_markdown_path` 文件；文件不可用时，完整原样展示 `issue_auth_result.verify_markdown` 或 CLI 附带的本次安全校验文字，并说明 `issue_auth_result.verify_markdown_error`。说明本次安全扫码或认证状态不依赖本地 PNG 或二维码 Markdown 是否可读。报告保存失败不改变实际认证状态，也不因此重新认证。扫码成功后若认证状态接口返回 `code=2006`，必须保留扫码成功状态，并把命令返回的安全登录地址称为“手动登录网页入口”；用户重新登录后复用同一任务再次校验。只有认证通过后才返回开票流程。
13. 当前远端任务已明确以 `code=2015`、`data.status=-1` 失败，且本地记录 `issue_completed=false`、不存在已开票产物、没有 `resultCode=2` 或其他结果待确认的票、当前任务权限认证已经通过时，再次执行 `issue-from-output --task-file "<task.json>" --confirm-preview --pretty`。按命令提示恢复一次；结果未知或仍被阻断时停止，不使用 `--confirm-duplicate`，不得手工删除或改写任务号。
14. 正式提交后读取 CLI 管理的任务状态和状态轮询结果；命中第 12 步的 `code=2015` 且 `data.status=-1` 组合时转入认证分支，逐票认证失败原因也按专章解释和引导，不能只分析失败原因后结束。存在 `resultCode=2` 时优先按结果待确认处理，不因认证提示重新提交。`data.status=0` 时只说明查询进度，处理中列表不作为正式逐票结果，不生成最终开票报告。尚未取得任务终态时使用同一任务续查。取得 `data.status=1/-1` 后停止任务轮询，原样渲染已生成的结果 Markdown。结果文件不可用时，展示 `issue_result.issue_result_markdown` 或命令中的完整结果，并单独说明 `issue_result.issue_result_markdown_error`。金额或税额未返回时如实标明“未返回”。终态没有逐票明细时，说明“开票任务已结束，但结果明细获取失败”，保留原 taskId，不推断票的状态或数量。`code=2015`、`data.status=-1` 的权限失败仍按上一步处理。逐票 `resultCode=0` 是明确开具失败；遇到 `resultCode=2`，提醒用户“开票请求已发送，结果获取失败，请您前往电子税局确认实际是否已开具”，保留本地流水号 `fplsh` 等已知票标识及原始 `reason`。二者都可能有 `result=false`，不能混为失败或同样引导重开。分别统计成功、失败和待确认，读取对应 `reason` 后另附分析；同一状态下的相同原因可分组并保留数量和票标识。字段区别和后续动作见 [逐票开具状态](references/workflow.md#逐票开具状态)，结果解释按 [终态结果交付与失败原因分析](references/workflow.md#终态结果交付与失败原因分析) 执行。按真实状态报告，不得编造结果或重开待确认票。

## 链接展示硬规则

预检、预览、认证、开票结果、下载地址、本地文件路径等用户可见内容中，只要出现 HTTP/HTTPS 链接或本地路径，Agent 必须按原文裸文本展示：

```text
预览发票票样链接：

C:/Users/<用户名>/.qclaw/invoice-workspace/invoice-issue/<纳税人识别号>_<任务时间>/发票预览/<预览文件>.html
```

- 不得把链接改写为 `[点击查看发票票样](...)`、`[打开文件](...)`、`[发票PDF下载链接](...)` 或任何 Markdown 包装链接。
- 不得把链接改写为 HTML `<a href="...">...</a>`。
- 不得只展示“点击查看”“点击下载”“打开发票”等短文本。
- 不得重新编码、脱敏、截断、换参、改参数名、改 query 顺序或对 OSS 签名链接做任何二次处理。
- 如果需要补充说明，说明文字必须放在链接前后，链接本身仍单独一行裸文本展示。

## 标准 invoices[] 输入

正常执行写入的是原始检查入参，不是正式开票 payload：

```json
{
  "uscc": "销售方税号",
  "invoices": [
    {
      "invoiceType": "普通发票",
      "purchaserInfo": {
        "name": "购买方名称"
      },
      "details": [
        {
          "projectName": "商品或服务名称",
          "taxInclusiveAmount": 100
        }
      ]
    }
  ]
}
```

输入规则：

- 根节点必须是带 `invoices[]` 的对象，不得使用顶层数组。
- 顶层 `uscc` 代表本次销售方税号，必须由本次用户明确提供或选择；即使 API Key 只绑定一家企业也不能省略。不得直接复用上次企业。
- 纳税人身份只取任务 `enterprise_context.nsrzg`：`0` 为一般纳税人，`1` 为小规模纳税人。`nsrzg` 缺失或非法时，可接受合法人工 `taxpayerType` 作为人工确认，否则提示 `taxpayer_identity_missing`；不得用独立画像查询或上次企业信息代替。
- 每张发票都必须显式提供 `invoiceType`。缺失或非法时脚本仍创建 `check_failed` 任务并准确列出发票序号，但不生成可提交预览；小规模纳税人也不得默认补普通发票。
- 销方地址、电话、开户银行和银行账号均为可选字段：用户提供时传入，未提供时省略。销方名称以用户输入优先；未提供时只使用任务快照中的 `enterpriseName`。
- 每张发票使用 `invoices[].purchaserInfo` 和 `invoices[].details[]`。
- 每张发票的购方类型由 AI/Agent 先判断：自然人写入 `purchaserInfo.isNaturePerson: true`，企业/单位写入 `purchaserInfo.isNaturePerson: false` 或保留企业购方字段。
- 企业/单位购方缺少 `purchaserInfo.uscc` 时，必须先用 `issue-search-enterprise --query "<购方名称>"` 主动查询候选；不能因为普通发票允许无税号草稿，就省略查询步骤。
- 除非用户明确说不含税，金额和单价默认按含税口径处理。
- 用户提供任一种单价但未提供数量时，系统默认 `quantity=1` 并在正式请求中传1；用户提供数量但没有任何单价时必须停止并要求补一种单价或删除数量，不得从总额反推单价。
- 含税金额很小导致按税率计算或四舍五入后的税额为 0 时，税额 0 是合法计算结果；仍允许生成草稿和预览，不得仅因税额为 0 阻断校验。
- 不得把 `params.info[]`、顶层 `info[]`、`invoice_payload_json.info[]`、`invoiceDetail.data[]`、`goods[]`、`items[]` 或自造别名作为检查入参。
- 来自文件、PDF、Word、Excel、图片或压缩包的输入，必须先提取成明确的开票字段，再写入 `invoices[]`；识别不稳、票据边界不清或核心字段冲突时，必须先确认再继续。

## 安全规则

- 预览确认是硬门禁：先执行检查并完整渲染预览，再等待用户明确 `确认开票`，之后才允许执行 `issue-from-output --task-file "<task.json>" --confirm-preview --pretty`。`--confirm-preview` 只能映射用户对当前已展示预览的明确确认，不得由 Agent 预先或自行断言。
- 防重复开票是 5 分钟窗口内的硬门禁：重复按规范化后的发票内容是否相同判断。同内容任务在 5 分钟内无论处理中、已提交、状态未知或已完成，都阻断新的正式提交；超过 5 分钟后不再因历史同内容任务阻断。
- 预检、预览、认证或结果命令生成的 Markdown 必须原样渲染。不得摘要、改写、脱敏、重排，也不得用文件路径替代正文；其中任何 HTTP/HTTPS 链接和本地路径都必须裸文本展示，不得包装成 Markdown/HTML 可点击短文本。
- 原样展示结果后可以另附基于逐票 `reason` 的解释和归类。通用异常文案仅供参考，具体业务规则优先；不得用通用 `message` 取代已有逐票失败原因。
- 正常用户输出中不得暴露内部 task JSON 路径、正式 payload JSON、token、cookie、签名、API Key、税局密码、短信验证码、二维码截图或人脸认证材料。
- 输出包含 `无权调用该能力` 时，必须停止业务流程。该问题按 API Key、能力权限或企业绑定配置处理，不得解释为税局登录失败。
- 正式开票必须使用已检查、已展示预览且取得用户确认的 `issue-from-output`，不自行构造 HTTP 开票请求。
- 检查输入字段见 `./references/issue.md`，先按字段映射准备 `invoices[]`。
- 不得绕过预检、`issue-batch-invoice-info-check`、预览、明确确认、权限认证、防重复检查或结果轮询。
- `issue-from-output`、认证和状态续查只能使用任务中的 `enterprise_context`；命令提示旧任务缺少企业信息时按提示重新检查，不手工修改任务数据；已有提交结果不明时先核实状态。

## 参考路由

- 正常流程、新任务/继续任务、检查-预览-确认-提交、认证分支、续查和防重复处理：`./references/workflow.md`。
- 自然语言或文件输入到 `invoices[]` 的映射、购方规则、金额/税率/折扣/煤炭规则，以及 UTF-8 JSON 输入说明：`./references/field-mapping.md`。
- `validation_errors` 出现 `LINE_AMOUNT_*`、`LINE_UNIT_PRICE_*`、`LINE_*TOTAL_MISMATCH` 或 `LINE_PRICE_QUANTITY_PAIR_MISMATCH` 时的金额补算矩阵、成对规则、校验公式和调整方法：`./references/amount-calculation.md`。
- CLI 命令、预检/本地配置、输入输出、`issue-batch-invoice-info-check`、`issue-from-output`、`issue-auth-workflow`、任务状态和结果续查：`./references/api-contracts.md`。
- 误开票防控、重复开票阻断、敏感输出边界、API Key 边界、认证边界和人工停止条件：`./references/risk-boundaries.md`。
- 预检失败、API 异常、缺失字段、购方候选选择、认证失败、部分/未知开票状态和最终兜底处理：`./references/error-handling.md`。

按需读取补充说明：预检见 `./references/common-preflight-initialization-check.md`；通用错误提示见 `./references/common-handle-response-exception.md`；批量输入和预览见 `./references/batch-invoice-info-check.md`；权限认证见 `./references/invoice-issue-auth-extend.md`；输入字段表见 `./references/issue.md`；操作示例见 `./references/invoice-issue.md`。
