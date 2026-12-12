---
title: "Craft Anything 调查收尾：core_unknown_edit 的正确参数"
author: lionking
date: 2026-12-12
tags: [craft-anything, mcp, tool-usage, troubleshooting]
session: { platform: claude-code, sessionId: c867fc41-829d-4042-8076-24f3fec01600 }
---

## Context
在 Craft Anything 项目中做调查收尾，用 `core_unknown_edit` 关闭未决问题（unknown）时报
`invalid params at "/evidence_ids": unknown field 'evidence_ids'`，按旧习惯原样重试仍失败，浪费一轮调用。

## Solution
MCP 工具参数报错时，错误信息里的 `expected one of ...` 已直接列出合法字段名，照提示修正一次即可，不要原样重试：

- `core_unknown_edit` 的证据字段是 `evidence_for`（正向证据）与 `evidence_against`，**没有** `evidence_ids`；
- `based_on_revision` 必须填 `core_investigation_show` 返回的 revision，传错会报 stale_revision；
- 关闭后用 `core_unknown_verify` 确认 `problems` 为空、`valid` 为 true；
- 推荐收尾顺序：`core_unknown_edit`(resolved) → `core_unknown_verify` → `build_checklist` 全部 completed → `core_handoff_write`。

## Lessons
- MCP 工具参数报错自带期望字段清单，照提示修正参数，不要原样重试
- `core_unknown_edit` 用 `evidence_for`；revision 以 `core_investigation_show` 为准
- 关闭 unknown 后一定 `core_unknown_verify` 一次，再写 handoff
