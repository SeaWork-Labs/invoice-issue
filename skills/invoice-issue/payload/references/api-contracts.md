# 发票开具命令与返回结果

本文件说明开票命令的参数、前置条件、返回结果和后续操作。业务请求由已安装的 CLI 执行，Agent 不自行拼接 HTTP 请求。

## 运行时事实

- 能力码：`invoice_issue`。

- 开放平台门户及登录、注册入口见本 Skill 的 [README 使用前准备](../README.md)。
- 入口遵循同级 SKILL.md 的随包入口约定，使用本次 ready 返回的 nextInvocation。
- 后续 PowerShell 示例以 `& $launcher @launcherArgs` 表示完整调用前缀；仅追加业务参数。
- stdout 与 stderr 分开读取，不追加 `2>&1`；本地未就绪时先按入口结果处理，不进入业务。

## CLI 命令清单

| 命令 | 用途 | 正常入口 |
| --- | --- | --- |
| `task-preflight-check [--use-config-apikey]` | API Key、企业绑定、workspace 和配置预检；`invoice_issue` 不预检税局登录 | 每次业务执行前 |
| `workspace-config-writer` | 写入 API Key、workspace_dir 等配置 | 预检提示配置缺失或用户要求更新时 |
| `issue-batch-invoice-info-check --input <input.json> --pretty` | 创建新任务、检查 `invoices[]`、补全字段、生成预览 Markdown | 正常开票草稿入口 |
| `issue-search-enterprise --query "<名称或税号>"` | 企业购方候选参考查询 | 企业/单位购方缺少购方税号时必须先主动调用；不作为普通发票草稿阻断条件 |
| `query-enterprise-profile-by-uscc` | 独立查询企业画像、经营范围 | 独立画像/风险分析场景；不是开票检查、预览或提交依赖 |
| `issue-from-output --task-file "<task.json>" --confirm-preview --pretty` | 将用户对当前预览的明确确认写入任务状态并正式提交 | 已完整展示当前预览且用户明确回复“确认开票”后 |
| `issue-auth-workflow --task-file "<task.json>" --action start --pretty` | 生成开票权限认证本地二维码 PNG | 权限认证分支 |
| `issue-auth-workflow --task-file "<task.json>" --action verify --pretty` | 校验扫码和认证状态 | 用户完成扫码后 |


## 预检与 workspace 配置

预检命令：

```powershell
& $launcher @launcherArgs task-preflight-check
```

指定企业名称或税号：

```powershell
& $launcher @launcherArgs task-preflight-check --enterprise-name "企业名称或税号"
```

用户确认沿用本地已配置 API Key 后：

```powershell
& $launcher @launcherArgs task-preflight-check --use-config-apikey
```

指定销售方并确认沿用本地已配置 API Key 后：

```powershell
& $launcher @launcherArgs task-preflight-check --enterprise-name "企业名称或税号" --use-config-apikey
```

配置写入：

```powershell
& $launcher @launcherArgs workspace-config-writer --workspace-dir "D:\your-workspace"
& $launcher @launcherArgs workspace-config-writer --apikey "<API Key>"
```

- 配置文件为 `.invoice-config/workspace-config.json`，首次读取可自动创建。
- Agent 需要更新配置时必须使用 `workspace-config-writer`。
- 开票预检帮助选择本次已绑定企业；预检通过不代表税局已登录。每个新任务仍须显式提供本次销售方 `uscc`。
- 开票纳税人身份只取任务 `enterprise_context.nsrzg`：`0` 为一般纳税人，`1` 为小规模纳税人；不得使用上次企业的信息或独立画像查询结果代替。
- 默认执行 `task-preflight-check` 时，如果本地已存在 API Key，会返回 `apikey_confirmation_required` 要求先确认；用户确认沿用后才追加 `--use-config-apikey` 重新预检，用户选择更换时先用 `workspace-config-writer --apikey "<新 API Key>"` 写入。
- 新任务未指定销售方且当前 API Key 绑定多个企业时，预检会返回 `enterprise_binding_selection_required`；Agent 必须展示候选并等待用户选择，不得使用本地配置中的上次 `uscc` 直接继续。
- “无权调用该能力”表示当前 API Key 未绑定本 skill 能力或企业，不是税局登录失败。
- `40001 请求校验失败` 不能直接等同为 API Key 未绑定；应先检查 CLI、配置、销售方企业、workspace 和 `invoices[]` 结构。

## 企业购方搜索契约

```powershell
& $launcher @launcherArgs issue-search-enterprise --query "<购买方名称或统一社会信用代码>"
```

该命令使用本地配置中的 API Key。缺少配置时先通过 `workspace-config-writer` 写入，不把凭据拼进 URL 或正常输出。

- 企业/单位购方缺少税号时，必须先执行搜索；自然人购方不搜索。
- 只有一个候选时可采用并在预览中展示；多个候选必须展示并等待用户选择，不默认取第一个。
- 用户可不选择候选并继续普通发票草稿。无结果、普通失败或超时也不阻止普通发票草稿；专票缺少购方税号时仍须补齐。
- 出现版本过低提示时，先按安装说明更新，不按普通搜索失败继续。

## issue-batch-invoice-info-check 契约

输入必须是 [field-mapping.md](field-mapping.md) 定义的原始 `invoices[]` JSON 文件。

```powershell
& $launcher @launcherArgs issue-batch-invoice-info-check --input <input.json> --pretty
```

执行后使用本次命令返回的任务和 `check_result`。命令会检查输入、补充可确定的字段并生成预览；不能把检查通过当作正式开票成功。销方地址、电话和银行信息可选；企业购方缺少税号时仍须先主动搜索。

关键 `check_result` 字段：

- `validation_passed`
- `missing_fields_by_module`
- `validation_errors`（保持字符串数组；金额错误使用稳定错误码，并直接包含发票/明细序号、输入来源、公式、期望值、实际值、差额、`0.01` 容差和调整建议）
- `purchaser_autofill.needs_user_selection`（表示存在多个购方候选可供选择；普通发票可不选并继续草稿）
- `purchaser_autofill.candidates`
- `invoice_preview_generated`、`invoice_preview_path`
- `invoice_preview_markdown_generated`
- `invoice_preview_markdown_path`
- `invoice_preview_markdown`、`invoice_preview_markdown_error`
- `invoice_preview_error`

`invoice_preview_markdown_path` 为空且 `validation_passed=false` 是预期结果；应先处理缺失或错误并重跑检查。

`invoice_preview_generated` 仅表示 HTML 票样文件实际生成成功；该值为 false 时说明 `check_result.invoice_preview_error`，不展示失效票样链接。HTML 失败不阻断文本预览及后续流程。`invoice_preview_markdown_generated` 表示正文已在内存生成，文件保存成功以非空路径和文件可读为准。Markdown 文件不可用时，完整原样展示本次 `check_result.invoice_preview_markdown`，并单独说明 `check_result.invoice_preview_markdown_error`。完整文本预览展示后仍须等待用户明确确认（回复“确认开票”）。只有 HTML 和本次完整文本预览均不可用时才停止提交，不能手工拼预览。不能把 Markdown 保存失败当作已经展示预览或取得确认。

金额错误码包括 `LINE_AMOUNT_TAX_RELATION_MISMATCH`、`LINE_UNIT_PRICE_TAX_RELATION_MISMATCH`、`LINE_TAX_INCLUSIVE_TOTAL_MISMATCH`、`LINE_TAX_EXCLUSIVE_TOTAL_MISMATCH`、`LINE_AMOUNT_BASIS_MISSING`、`LINE_PRICE_QUANTITY_PAIR_MISMATCH`。Agent 必须按 [amount-calculation.md](amount-calculation.md) 处理，不得自行覆盖冲突值。

金额、单价的含税与不含税含义见 [field-mapping.md](field-mapping.md)。单价最多十三位小数；有单价无数量时安全补 `quantity=1`，有数量无单价时返回 `check_failed`，必须补单价或删除数量后重新检查。

已有正式提交记录或提交结果不确定的任务禁止通过检查命令覆盖，保留原任务号及防重记录。需要修改资料或合法重新开具时，使用新任务重新检查，再按已有防重复和预览确认规则处理。尚未提交的草稿可复用原任务重新检查。新任务在检查或预览中断时可能留下未提交草稿，恢复后可重新检查，不能仅凭草稿存在就执行开票。

## issue-from-output 提交与续查

`<task.json>` 必须替换为本次检查返回的完整任务路径。正式提交、登录后重试、已有任务续查及权限恢复都显式携带这个 `--task-file`，不依赖工作区的全局当前任务指针。

本命令 stdout 是报告文字、文件路径或处理提示，不是 JSON。命令返回后，读取本次显式 `--task-file "<task.json>"` 对应任务文件：从 `issue_result.issue_status_response` 取得原始 `code`、`data.status` 和 `data.list[]`，从 `issue_result` 取得报告路径、正文和保存错误。不扫描目录找任务，也不从报告文案推断业务码。进程退出码为 0 只表示命令正常结束，不代表开票成功。

```powershell
& $launcher @launcherArgs issue-from-output --task-file "<task.json>" --confirm-preview --pretty
```

- `--confirm-preview` 表示用户已经明确确认当前完整展示的预览；生成预览的同一轮、未完整展示或模糊同意时禁止携带。不得手工编辑任务状态 JSON 代替确认。
- 使用当前检查通过的任务。用户修改开票内容后，先重新检查并展示新预览，再取得确认。
- 本次开票查询业务响应同时满足 `code=2015`、`data.status=-1`，且没有 `resultCode=2` 或其他待确认结果 时，按 [认证触发判断](invoice-issue-auth-extend.md#何时进入开票权限认证) 转入同任务的认证流程，不能只报告开票失败。逐票 `resultCode=0` 的 `reason` 明确要求开票权限人脸、实人或扫码验证时应解释并引导认证，但不因此取得原任务恢复重提资格，整任务 `data.status=1` 时仍可能有此类失败票。普通登录问题、人脸识别服务协议和 API Key 能力不足不按本分支处理；`data.status=0` 不触发认证，`resultCode=2` 仍须用户前往电子税局确认，不走权限恢复重新提交。
- 命令提示登录问题时，原样展示实际原因和返回的手动登录网页入口；用户处理后复用同一任务。未知状态、超时、地区限制或未分类错误不自动解释为登录失效，不自行拼接登录地址或自动重试。
- 命中 5 分钟窗口内同内容开票提示时停止提交；用户明确二次确认仍要重复开票后，才允许追加 `--confirm-duplicate`。
- 已有 `taskID` 且尚未取得任务终态时，使用同一任务再次运行本命令查询已有结果，不创建新任务。取得 `data.status=1/-1` 后停止任务轮询。返回仍在处理中时保留任务、说明状态；不能根据单票暂时的失败文案提前判断整个任务终态。
- 旧任务明确为 `code=2015`、`data.status=-1`，且 `issue_completed=false`、没有已开票产物、没有 `resultCode=2` 或其他结果待确认的票时，完成权限认证后可按命令提示复用原任务恢复一次；不追加 `--confirm-duplicate`，不手工清除任务号。
- 提交结果未知且没有可查询任务号时停止自动动作，先核实是否已开票。恢复失败或结果仍不确定时，不反复提交。
- 取得终态且已生成结果 Markdown 时，结果文件路径非空且文件存在才读取 `issue_result.issue_result_markdown_path`。文件不可用时，完整原样展示 `issue_result.issue_result_markdown` 或命令已输出的完整结果。`issue_result.issue_result_markdown_error` 记录报告保存失败原因，单独向用户说明。`issue_result_markdown_generated` 表示正文已生成，文件保存成功以非空路径和文件可读为准。报告保存失败不改变实际开票状态，也不构成重新开票依据。失败票读取本次结果响应 `data.list[].reason`，在原样结果之后另附原因分析；相同原因可归类并列明数量和票标识，具体见 [终态结果交付与失败原因分析](workflow.md#终态结果交付与失败原因分析)。只有最终成功才能报告开票完成，部分失败须说明实际影响。

## 结果状态

- `data.status=1` 表示任务整体成功，不表示每张票均已确认成功；仍须结合逐票 `resultCode` 交付。
- `data.status=-1` 表示任务终态失败，不等于接口异常，也不能把其中 `resultCode=2` 的票改判失败；应结合逐票状态及 `reason` 解释，不能被通用 `message` 替代。
- `data.list[].resultCode=0` 是明确开具失败，`1` 是已成功。遇到 `2` 时提醒用户“开票请求已发送，结果获取失败，请您前往电子税局确认实际是否已开具”，保留本地流水号 `fplsh` 等已知票标识和原始 `reason`。`0` 和 `2` 都可能有 `result=false`；不能按布尔值把待确认票算成失败，也不能与逐票 `code=2` 的重试标识混淆。具体动作见 [逐票开具状态](workflow.md#逐票开具状态)。
- 返回明细中的 `data.jshj` 是含税金额，`data.se` 是税额，`hjje` 和 `data.je` 是不含税金额。含税金额或税额缺失、空或无效时显示“未返回”，不得把不含税金额当作含税金额，不默认填零。明确返回的零值正常保留。批量任一成功票缺少某字段时，该字段的整体合计显示“未返回”，另一字段完整时仍可汇总。详情尚未同步不改变已经确认的开票成功状态。
- `issue_result.issue_status_result.completed=true` 表示已经取得 `data.status=1/-1` 终态。`issue_result.result_pending=true` 表示开具结果仍待确认，可能尚无逐票明细。`issue_result.pending_count` 只统计终态返回列表中的待确认票。结果未确认时，根 `task_status=issue_processing` 是本地兼容记录，已取得远端终态时仍停止任务轮询，不能根据本地标记认定税局仍在执行或再次提交。当前 Skill 未接入独立的开票记录核验接口，重复查询原任务不能保证刷新逐票结果。
- `data.status=0` 时只记录查询进度。处理中列表不作为正式逐票结果，不判断开票完成或部分成功，不生成最终开票报告。轮询耗尽仍未取得终态时，`issue_result.issue_status_result.completed=false`，`success`、`partial_success`、`issue_completed`、`issue_failed` 均为 false，`result_pending=true`，`successful_count`、`failed_count`、`pending_count` 均为 0，根 `task_status=issue_processing`。末次原始响应仅用于查询诊断。未取得终态或查询发生网络异常时，说明查询失败或结果未确认，保留原 taskId。
- 已取得的终态结果遇到后续空响应、非终态响应或查询异常时保留原状态和报告，仅记录本次查询错误。处理中旧列表不参与正式结果保护，后续有效终态结果可正常替换它。完整同票的明确结果可更新原终态结果。
- 终态空列表时，返回错误“开票任务已结束，但结果明细获取失败。请保留原任务号，并前往电子税局核实实际开票结果。”，保留原 taskId。此时 `issue_result.issue_status_result.completed=true`，`success`、`partial_success`、`issue_completed`、`issue_failed` 均为 false，`result_pending=true`，三个逐票数量均为 0，根 `task_status=issue_processing` 为本地兼容记录。保留来源错误 `message` 作为任务说明，不生成最终报告或下载，不说全部票失败，不伪造 `resultCode=2` 或数量。其中仅 `code=2015`、`data.status=-1` 的空列表按既有权限认证失败流程处理，保留 `issue_failed=true`、`result_pending=false`。
- 尚未取得 `data.status=1/-1` 终态时继续通过原任务查询。命令返回轮询达到上限时，说明本次尚未取得终态；等待后使用同一任务续查，不另发起开票。

## 权限认证状态

先执行 `issue-auth-workflow --task-file "<task.json>" --action start --pretty`，用户表示扫码完成后再执行 `issue-auth-workflow --task-file "<task.json>" --action verify --pretty`。两次均显式使用本次检查返回的完整任务路径；独立认证初始化规则见 [invoice-issue-auth-extend.md](invoice-issue-auth-extend.md)。

展示供用户扫码的二维码或认证扫码指引前，必须确认本次 `start` 结果同时具备非空的 `issue_auth_result.qrcode_markdown_path`、`issue_auth_result.qrcode_list` 和 `issue_auth_result.qrcode_image_paths`。`start` 的 stdout 只返回 Markdown 和 PNG 绝对路径等可展示结果，Agent 按明确路径读取，不扫描目录找文件。

二维码 Markdown 须按平台标明“二维码图片路径：<绝对 PNG 路径>”，保留“国家网络身份认证APP”“电子税局APP”、任选一个扫码和 5 分钟失效提示；不得输出 `MEDIA:`、二维码原文、Base64 或认证编号。

税局 `Ewm` 字符串在 `start` 响应中透传为 `content`，接口没有固定图片格式约定，不能仅凭字段名断言一定是 Base64 图片或直接解码展示。扫码状态和认证状态查询返回状态数据；`verify` 报告是由这些安全状态生成的文字，不是二维码图片，也不需要解码图片。

`start` 的 PNG 或二维码 Markdown 保存失败时，命令返回错误；说明本次目标路径的权限或占用问题，不能宣称可扫码或已保存，也不从目录寻找旧图。当前任务已记录的目标路径不会因仅修改 workspace 配置而自动改变；需要重试时先修复该目标位置，再沿用同一 `--task-file` 按流程处理，不自动反复请求二维码。

没有上述二维码文件而返回登录地址时，一律称为“手动登录网页入口”，不解释为扫码认证。`verify` 返回 `login_required` 或 `code=2006` 时，原样展示原因及登录地址，用户完成登录后复用同一任务再次校验。

`verify` 优先读取本次可用的 `issue_auth_result.verify_markdown_path` 文件并原样展示；文件不可用时，完整原样展示 `issue_auth_result.verify_markdown` 或 CLI 附带的本次安全校验文字，并单独说明 `issue_auth_result.verify_markdown_error`。说明本次安全扫码或认证状态不依赖本地 PNG 或二维码 Markdown 是否可读。报告保存失败不改变实际认证状态，不把 `auth_passed` 改判为失败，也不因此重新认证。只有认证已通过才返回开票流程。详见 [invoice-issue-auth-extend.md](invoice-issue-auth-extend.md)。

## stdout 与 stderr

- `issue-from-output` 的 stdout 是报告文字，不返回任务 JSON；按上文读取本次已知任务文件。`issue-auth-workflow` 成功调用的认证摘要仍从 stdout JSON 读取；stdout 成功不等于用户已经看见结果。
- 调用 CLI 时保持 stdout 与 stderr 分离；Windows PowerShell 命令不追加 `2>&1`，不得将业务 JSON、诊断信息和 PowerShell ErrorRecord 混合后再解析。
- 用户应看到的预检报告、预览、认证、开票结果均须原样输出。优先读取可用的 Markdown 文件；预览、认证校验和结果文件不可用时，按各自契约展示本次完整安全正文并说明保存错误。
- stderr 或命令输出出现接口异常、DNS、网络、权限、UTF-8 编码或 JSON 解析错误时，按 [error-handling.md](error-handling.md) 分类处理。通用异常提示仅供参考，不截断已有业务结果和逐票失败原因。
- 不向用户展示内部任务状态 JSON 路径、标准 payload 全量内容或调试字段，除非用户明确要求排查。

## 深层参考

- 购方搜索见上方“企业购方搜索契约”；独立企业画像查询见 [common-query-enterprise-profile-by-uscc.md](./common-query-enterprise-profile-by-uscc.md)。
- 批量检查输入与预览操作见 [batch-invoice-info-check.md](batch-invoice-info-check.md)。
- 开票权限延长运行手册见 [invoice-issue-auth-extend.md](invoice-issue-auth-extend.md)。
- 开票检查输入字段表见 [issue.md](issue.md)。
