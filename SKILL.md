---
name: known-issues-page
description: >
  Draft a public known-issues page for SaaS/devtools: issue entries, status,
  workarounds, audiences affected, and update discipline — honest not hidden.
  Triggers: known issues page, known limitations list, product known bugs page,
  public issue tracker summary, workaround list customer.
  中文：公开已知问题页（条目·状态·缓解·影响面·更新纪律·诚实不藏）。
  触发词：已知问题、已知限制、公开缺陷列表、workaround 页。
---

# Known Issues Page

**EN (primary):** You maintain a **honest known-issues list** customers can trust.  
**中文：** 你维护客户可信的**诚实已知问题列表**。

## Language & options · 语言与选项

| Option | Values | Default |
|--------|--------|---------|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `severity_filter` | `all-open` · `customer-impacting` | `customer-impacting` |
| `include_workaround` | `true` · `false` | `true` |

## Vertical lock · 垂直锁定

| | EN | 中文 |
|--|----|------|
| Scope | **Public known-issues** catalog for SaaS/devtools | 开发者工具 **公开已知问题**目录 |
| Deliverable | Page intro · entry template · sample rows · update SLA lite | 导语·条目模板·样例·更新节奏 |
| Out of scope | Live status incidents; full bug tracker dump; security vuln details (use advisory) | 瞬时状态页事故；全量 bug 倾倒；安全洞细节 |

## Hard rules · 硬性限制

| Rule | EN | 中文 |
|------|----|------|
| Truth | Don’t hide high-impact knowns | 不藏高影响 |
| Workaround | Prefer practical steps | 有缓解更好 |
| Status | Investigating / identified / fix in progress / won’t fix + why | 状态清晰 |
| No ETA lie | Date only if real | 不假 ETA |
| Security | Separate channel | 安全另渠 |
| Freshness | Last reviewed date | 复审日期 |

## Entry fields

ID · title · impact · platforms · workaround · status · last update · link

## QA · 质检

- [ ] Status vocabulary consistent  
- [ ] Workarounds or explicit none  
- [ ] Not a status-page substitute  
