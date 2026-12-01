# 批量开票信息检查

使用 `issue-batch-invoice-info-check` 检查本次开票输入并生成预览。单张发票也使用同一命令。它不代表已经正式开票。

已提交或提交结果不确定的任务禁止通过检查命令覆盖，原任务号及防重记录必须保留。需要修改资料或合法重新开具时，使用新任务重新检查，再走已有防重复和预览确认规则。尚未提交的草稿可在原任务文件上重新检查。

检查成功后，后续 `<task.json>` 必须替换为本次返回的完整任务路径；提交、续查和认证显式携带 `--task-file "<task.json>"`，不依赖工作区的全局当前任务指针。

## 调用方式

```powershell
& $launcher @launcherArgs issue-batch-invoice-info-check --input <input.json> --pretty
```

Linux 和 macOS 使用当前平台对应的随包入口及本次返回的完整参数数组，追加相同业务参数。不要从源码另行运行，也不要合并 stdout 与 stderr。

## 输入准备

- 根对象必须含本次销售方 `uscc` 和 `invoices[]`；不得使用顶层数组或正式开票请求结构。
- 单次最多 200 张，正式开票请求体不超过 5242880 字节。写入输入前发现超限，或检查结果的 `validation_errors` 提示张数或体积超限时，按原顺序拆成多次提交。每一批单独检查、预览和确认。
- 拆批时保留整批本地台账和成功失败记录，供用户以后要求重开。不要在本轮自动重开失败票。`resultCode=2` 记为结果不明，不作为可重开记录；未出现在返回列表中的票记为未返回。
- 每张发票分别填写 `invoiceType`、`purchaserInfo`、`details[]`，票种必须先由用户明确；不按纳税人身份默认填普通发票。
- `fplsh` 是逐票请求标识；缺失时由检查程序自动生成，用户显式提供本次 `invoices[].fplsh` 时沿用。Agent 无需要求用户提供或自行编造，它不同于服务端任务号和税局发票号码。
- 本地检查按本批最终 payload 校验 `fplsh` 是否重复；重复时，`validation_errors` 指出重复值和对应票序，返回 `check_result.validation_passed=false`、`task_status=check_failed`，不生成可提交预览，也不能提交。保留用户显式提供的原值，说明冲突并让用户修正输入后重新检查、展示完整预览和取得明确确认；不得自动生成新值替换用户值。
- 自然人购方填写 `purchaserInfo.isNaturePerson=true`，不查询企业候选，普通发票不默认要求身份证号。
- 企业购方缺少税号时先执行 `issue-search-enterprise --query "<购方名称>"`。API Key 使用本地配置，缺少时通过 `workspace-config-writer` 配置。多个候选须展示并等待用户选择，不默认取首条；用户可不选并继续普通发票草稿，专票缺税号仍须补齐。
- 图片、PDF、Word、Excel 等材料先提取并核对字段；不能区分发票边界、金额或购方时先确认。
- 字段层级和可选字段见 [issue.md](issue.md)，自然语言转换见 [field-mapping.md](field-mapping.md)。用户未提供的字段保持缺失，不用零或示例值占位。
- 金额和单价默认按含税口径填写；有数量无单价时必须补一种单价或删除数量，不得从总额反推单价。
- 备注写入对应发票 `noteInfo.note`。折扣比例先确认语义再转换，煤炭类先明确品种代码和合法单位。
- 销方地址、电话、开户银行、银行账号可选，有值传、无值省略。可由检查命令补全的商品编码、税率、税额和合计，不在检查前逐项追问。

## 读取检查结果

| 字段 | 下一步 |
| --- | --- |
| `check_result.validation_passed=false` 或 `check_failed` | 按发票、明细序号一次性说明缺失或冲突，不展示可提交预览。 |
| `missing_fields_by_module` | 按所属模块向用户补问真正阻断的字段。 |
| `validation_errors` | 保留具体错误码和调整建议；金额问题参见 [amount-calculation.md](amount-calculation.md)。 |
| `purchaser_autofill.needs_user_selection`、`candidates` | 展示候选供用户选择；不因用户暂不选择而阻断普通发票草稿。 |
| `invoice_preview_generated`、`invoice_preview_error` | 前者仅表示 HTML 票样已生成；失败时说明实际错误，不展示失效票样链接。HTML 失败不阻断文本预览及后续流程。 |
| `invoice_preview_markdown_generated`、`invoice_preview_markdown_path` | 前者表示内存正文已生成；优先读取本次可用的预览文件，完整原样展示。 |
| `invoice_preview_markdown`、`invoice_preview_markdown_error` | Markdown 文件不可用时，完整原样展示本次 `check_result.invoice_preview_markdown`，单独说明 `check_result.invoice_preview_markdown_error`，不能声称文件已保存。 |

输入变化后重新执行检查。只有用户明确继续同一任务时才使用该任务，不能拿历史任务或旧预览代替本次结果。

## 预览确认

本轮必须完整展示预览正文、发票张数、所有明细和裸文本票样链接，再提示用户回复“确认开票”。不能只返回路径或以进度说明结束。

HTML 票样生成失败时说明 `check_result.invoice_preview_error`，票样链接如实标为暂无；完整文本预览展示后仍须等待用户明确确认。只有 HTML 和本次完整文本预览均不可用时才停止提交，不能手工拼预览。

收到明确确认后，按 [workflow.md](workflow.md) 执行 `issue-from-output --task-file "<task.json>" --confirm-preview --pretty`。模糊同意、沉默或尚未展示预览都不构成确认；不得手工修改任务状态表示已确认。
