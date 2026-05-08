# 7 cặp khái niệm dễ nhầm — Cheat Sheet

Print/share sau buổi 1.

| Cặp | Khác nhau ở đâu | Quick decision |
|---|---|---|
| **CLAUDE.md vs Rules** | CLAUDE.md = memory chung repo · Rules = guideline chi tiết theo domain | Universal → CLAUDE.md · Domain → Rules |
| **Skill vs Command** | Skill auto-activate · Command bạn gõ `/` | User trigger explicit → Command · AI tự pick → Skill |
| **Skill vs MCP** | Skill = markdown+script local · MCP = server riêng (HTTP/stdio) | Local capability → Skill · External service → MCP |
| **Subagent vs Skill** | Subagent = role có context riêng · Skill = capability + how-to | Cần context isolation → Subagent · Capability tái dùng → Skill |
| **Hook vs Subagent** | Hook = harness chạy shell tại event · Subagent = Claude với prompt khác | Force behavior → Hook · Specialized role → Subagent |
| **Plugin vs Marketplace** | Plugin = bundle 1 unit · Marketplace = repo chứa nhiều plugin | Đóng gói 1 product → Plugin · Phân phối nhiều product → Marketplace |
| **Rules vs Hook** | Rules = AI đọc và tự tuân · Hook = harness force | Trust AI nhớ → Rules · Cần đảm bảo 100% → Hook |

## Decision trees nhanh

### "Có gõ `/` hay không?"
- Có → **Command**
- Không (AI tự bắt cue) → **Skill**

### "Cần đảm bảo 100% hay tin AI?"
- 100% (security, secret blocking) → **Hook**
- Tin AI tự tuân → **Rules**

### "Service ngoài hay nội bộ?"
- Ngoài (Notion, GitHub, browser) → **MCP**
- Nội bộ (knowledge, workflow) → **Skill**

### "Context isolation cần không?"
- Có (research nặng, parallel) → **Subagent**
- Không (1 capability nhỏ) → **Skill**
