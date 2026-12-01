# 开票权限认证

适用于开票命令明确要求先完成人脸、实人或扫码验证以获取开票权限，或用户主动要求延长开票权限。认证完成不等于开票成功，仍须按开票结果判断。

## 何时进入开票权限认证

`issue-from-output` 的 stdout 是报告文字，不是 JSON。命令返回后，读取本次显式 `--task-file "<task.json>"` 对应任务文件的 `issue_result.issue_status_response`，取得以下原始查询字段，不扫描目录找任务，不从报告文案或进程退出码推断业务码。区分三个字段层级：`code` 是开票业务响应码，不是 HTTP 状态码；`data.status` 是整项开票任务状态；`data.list[].resultCode` 是逐票开具结果。它们也不是本页后文二维码状态或认证接口的 `status`。提交时返回 `code=0` 和任务号只表示已受理，权限阻断通常在后续查询中取得。典型认证阻断的关键字段如下，`list` 可为空：

```json
{
  "code": 2015,
  "message": "请先扫码验证获取开票权限",
  "data": {
    "status": -1,
    "list": []
  }
}
```

- **整任务认证阻断**：`code=2015` 且 `data.status=-1`，并且没有 `resultCode=2` 或其他待确认结果，表示开票任务因开票权限认证要求失败。不能只报告开票失败或停在失败原因分析，必须转入本页的 `start` 和 `verify` 流程。只有 `code=2015` 而缺少 `data.status` 时，不能自动推断任务失败或取得恢复重提资格。
- **逐票认证失败**：逐票 `resultCode=0`，且原始 `reason` 明确要求“先人脸认证才能开票”“先实人认证才能开票”“请先扫码验证获取开票权限”等开票权限验证时，应解释该票的认证原因并引导本页流程。其他票已成功时，整任务 `data.status` 可以是 `1`，不能将其改判为整批成功或整批认证阻断。这种逐票原因不等于 `code=2015` 且 `data.status=-1`，不因此取得原任务恢复重提资格；已成功票不重开。
- **不触发**：普通登录失效、登录超时、登录时未签署《人脸识别服务协议》、API Key 能力不足或企业未授权，不属于这里的开票权限人脸认证；按各自错误处理，不得只因出现“人脸”二字调用本流程，也不把手动登录网页入口当作二维码。
- **先核实结果**：`data.status=0` 仍按处理中轮询规则处理，不因中间列表的文案触发认证；存在 `resultCode=2` 的票时提醒用户前往电子税局确认，不走权限恢复重新提交。认证提示不能覆盖已经取得的成功或待确认结果。

命中本分支后，先向用户说明本次开票需要用户本人在 APP 完成人脸或实人认证，再按下文执行 `start` 获取二维码；不另外等待“是否开始认证”的确认。用户本人完成扫码和人脸认证并告知已完成后，再执行 `verify`。认证通过后仅按当前任务已有恢复条件继续，不能据此任意重新开票。

新的 `code=2015`、`data.status=-1` 失败会使之前的认证通过标记失效，须重新 `start`、`verify` 后才可按当前任务条件恢复。

## 获取二维码

已有本次开票任务时，`<task.json>` 替换为本次检查返回的完整任务路径，执行：

```powershell
& $launcher @launcherArgs issue-auth-workflow --task-file "<task.json>" --action start --pretty
```

独立认证且尚无本次任务时，准备只包含本次已选择 `uscc` 的 UTF-8 JSON，先创建本次企业上下文草稿：

```powershell
& $launcher @launcherArgs issue-batch-invoice-info-check --input "<auth-input.json>" --pretty
```

这一步未提供发票内容，返回 `check_failed` 是预期结果；只要已创建带有效企业信息的任务草稿，即可使用返回的完整任务路径执行上面的认证 `start`，后续 `verify`、登录后重试或重新获取二维码也都显式携带 `--task-file "<task.json>"`。独立认证不要求补齐开票资料，不执行正式开票；不要要求用户填写登录账号或地区代码。若企业绑定、配置或版本检查被阻断，先按报告处理，不进入认证。

- 使用本次已选择的企业，不使用上次任务的企业信息；已有任务必须用 `--task-file "<task.json>"` 明确指定，不依赖工作区的全局当前任务指针。
- 命令返回登录问题时，原样展示原因和安全登录地址，一律称为“手动登录网页入口”；不将其解释为二维码或权限认证链接。
- 展示供用户扫码的二维码或认证扫码指引前，必须确认本次 `start` 结果同时具备非空的 `issue_auth_result.qrcode_markdown_path`、`issue_auth_result.qrcode_list` 和 `issue_auth_result.qrcode_image_paths`，再读取并展示二维码 Markdown。
- `issue-auth-workflow` 成功调用的认证摘要仍从 stdout JSON 读取，按明确路径处理；不得因没有捕获到输出而扫描目录。
- 每个平台下保留“二维码图片路径：<绝对 PNG 路径>”，明确对应“国家网络身份认证APP”或“电子税局APP”，任选一个扫码即可，并提示 5 分钟失效。
- 不得输出 `MEDIA:`、二维码原文、Base64、`rzid` 或认证编号。不把二维码图片交给第三方服务。
- `start` 的 PNG 或二维码 Markdown 保存失败时，只说明本次错误，不能宣称可扫码或已保存，不扫描目录找旧图。先修复当前任务记录的目标路径权限或占用问题；仅修改 workspace 配置不会自动改变该任务已固化的目标路径。需要重试时沿用同一 `--task-file` 按流程处理，不自动反复请求二维码，也不自行解码或展示原始 `content`。

## 校验认证

用户明确表示已完成扫码后，使用同一任务执行：

```powershell
& $launcher @launcherArgs issue-auth-workflow --task-file "<task.json>" --action verify --pretty
```

校验结果是安全状态文字，不是二维码图片。优先读取本次可用的 `issue_auth_result.verify_markdown_path` 文件并原样展示；文件不可用时，完整原样展示 `issue_auth_result.verify_markdown` 或 CLI 附带的本次安全校验文字，并单独说明 `issue_auth_result.verify_markdown_error`。说明本次安全扫码或认证状态不依赖本地 PNG 或二维码 Markdown 是否可读。报告保存失败不改变实际认证状态，不把 `auth_passed` 改判为失败，也不因此重新认证。按当前返回状态处理：

| 返回状态 | 下一步 |
| --- | --- |
| 二维码状态 `1` | 待扫码，等待用户完成，不自动轮询。 |
| 二维码状态 `3` | 已失效，提示重新获取。 |
| 二维码状态 `2` | 已扫码，继续根据命令返回的认证结果判断；不能直接认定认证成功。 |
| 认证 `status=1` 且 `isAuth=true` | 认证通过，可继续原开票任务。 |
| 认证 `status=0/2` | 仍在处理，稍后再次校验。 |
| 认证 `status=-1` | 认证失败，按实际原因处理。 |
| `login_required` 或 `code=2006` | 原样展示原因和手动登录网页入口，用户完成登录后用同一任务再次 `verify`，不要求重新填写开票内容。 |

## 返回开票流程

当前预览已由用户明确确认时，执行 `issue-from-output --task-file "<task.json>" --confirm-preview --pretty`。旧任务明确因 `code=2015`、`data.status=-1` 失败、`issue_completed=false` 且无已开票产物、没有 `resultCode=2` 或其他结果待确认的票时，按命令提示恢复一次；不追加 `--confirm-duplicate`，不手工删除或改写任务号。遇到 `resultCode=2`，提醒用户“开票请求已发送，结果获取失败，请您前往电子税局确认实际是否已开具”，保留原始 `reason` 和已知票标识。认证通过也不能授权重开这类票；取得 `data.status=1/-1` 后停止任务轮询。处理中列表不作为正式逐票结果，不能凭旧中间列表阻断后续有效终态结果。`code=2015`、`data.status=-1` 的空列表仍按本节权限认证失败流程处理。结果未知或再次被阻断时停止，不反复提交。

正式开票操作见 [workflow.md](workflow.md)，错误处理见 [error-handling.md](error-handling.md)。
