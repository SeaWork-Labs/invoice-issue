# 开票操作示例

本文件展示如何把用户请求整理为检查输入并交付结果。完整流程见 [workflow.md](workflow.md)，字段表见 [issue.md](issue.md)，自然语言映射见 [field-mapping.md](field-mapping.md)。

## 准备本次输入

先完成预检并确认本次销售方和每张发票的票种。图片、PDF、Word、Excel 等材料先提取成可核对的文字字段；识别不清或多张发票边界不明确时，先向用户确认。

以下仅展示结构，执行时必须替换为用户真实提供或明确选择的数据：

```json
{
  "uscc": "<本次销售方税号>",
  "invoices": [
    {
      "invoiceType": "普通发票",
      "purchaserInfo": { "name": "<购方名称>", "isNaturePerson": false },
      "details": [
        { "projectName": "<商品或服务名称>", "taxInclusiveAmount": 100 }
      ]
    }
  ]
}
```

- 即使只有一张发票，也使用 `invoices[]`。编号、换行或分号分隔的多组完整开票内容，应按实际张数分别写入。
- 企业购方缺少税号时先执行 `issue-search-enterprise --query "<购方名称>"`；多个候选等待用户选择，自然人购方不搜索。
- 用户未说明税口径时，金额使用 `taxInclusiveAmount`，单价使用 `taxInclusivePrice`。不自行猜税率、生成单价或用零填补缺失字段。
- 每张发票必须明确提供 `invoiceType`，缺少票种时先确认；增值税专用发票缺少购方税号时不能继续。
- 备注写入对应发票的 `noteInfo.note`。已识别的可选字段应按字段表填写；煤炭类先明确 `mtzlDm` 和合法单位。

## 检查与预览

Windows 使用 UTF-8 JSON 文件，并保留 stdout 与 stderr 分离：

```powershell
& $launcher @launcherArgs issue-batch-invoice-info-check --input <input.json> --pretty
```

只读取本次命令返回的任务和结果。`validation_passed=false` 时按 [error-handling.md](error-handling.md) 处理；HTML 票样生成失败（`invoice_preview_generated=false`）时说明 `check_result.invoice_preview_error`，不展示失效票样链接。HTML 失败不阻断文本预览及后续流程：读取可用的 `check_result.invoice_preview_markdown_path`；文件不可用时完整原样展示本次 `check_result.invoice_preview_markdown` 并说明 `check_result.invoice_preview_markdown_error`。完整文本预览展示后仍须等待用户明确确认。只有 HTML 和本次完整文本预览均不可用时才停止提交，不能手工拼预览。

不能以“已生成”“请看文件”代替正文；展示应包含本次发票张数、全部明细和预览票样链接。展示后提示用户回复“确认开票”，并等待明确确认。

## 提交与交付

下文 `<task.json>` 必须替换为本次检查返回的完整任务路径；提交、续查、登录后重试和认证均显式绑定这个路径，不依赖工作区的全局当前任务指针。

`issue-from-output` 的 stdout 是报告文字，不是 JSON。命令返回后，读取本次显式 `--task-file "<task.json>"` 对应任务文件的 `issue_result`；原始查询字段位于 `issue_result.issue_status_response`，报告路径、正文和保存错误也从该文件读取，不扫描目录找任务。

仅在用户确认当前已展示预览后执行：

```powershell
& $launcher @launcherArgs issue-from-output --task-file "<task.json>" --confirm-preview --pretty
```

- 尚未取得 `data.status=1/-1` 终态时保留同一任务并续查，`data.status=0` 的列表只说明查询进度，不生成最终开票报告。取得上述终态后停止任务轮询。终态空列表时，提示“开票任务已结束，但结果明细获取失败”，保留原 taskId。仅 `code=2015`、`data.status=-1` 的空列表按权限认证失败流程处理。遇到 `resultCode=2`，提醒用户“开票请求已发送，结果获取失败，请您前往电子税局确认实际是否已开具”，保留已知票标识和原始 `reason`。提交结果未知且没有可查询任务号时停止，先核实是否已开票。
- 命令返回手动登录网页入口时，原样展示实际原因和该地址；用户完成登录后复用同一任务处理。
- 开票查询业务响应同时满足 `code=2015`、`data.status=-1`，且没有 `resultCode=2` 或其他待确认结果 时，按 [认证触发判断](invoice-issue-auth-extend.md#何时进入开票权限认证) 转入本次任务的认证流程，不能只报告开票失败。逐票认证失败原因不等于允许恢复重提；不要把普通登录网页描述为二维码认证。`resultCode=2` 仍按结果待确认处理，不因此重新提交。
- 重复开票提示必须先说明风险；只有用户明确二次确认后才能使用 `--confirm-duplicate`，不能默认携带。
- 取得终态且已生成结果 Markdown 时，文件可用才读取 `issue_result.issue_result_markdown_path`。文件不可用时，完整展示 `issue_result.issue_result_markdown` 或命令已输出的结果，并单独说明 `issue_result.issue_result_markdown_error`。保留 PDF 原件及附件路径。报告保存失败不改变实际开票状态。未达到最终成功状态时，不得宣称已开票成功。
