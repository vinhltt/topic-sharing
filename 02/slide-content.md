# Topic Sharing 02 — Skill & Subagent in Coding Agents

> **Audience:** team đã nghe session 01 (biết Claude Code/harness coding agent là gì)
> **Duration:** ~17 phút | **Slides:** 9 | **Speaker:** xem `speaker-note.md`
> **Style:** intro nhanh → demo dồn dập → recap cuối
> **Assets root:** `assets/videos/` và `assets/images/`

---

## Slide 1 — Title + Recap session 01

**Title:** Skill & Subagent — chuẩn hoá prompt và mở rộng năng lực agent
**Subtitle:** Topic Sharing #02 · tiếp nối session 01
**Footer:** Tên speaker · ngày trình bày

**Recap session 01 (30s):**
- Harness coding agent: Claude Code, Copilot, Codex, Antigravity…
- Mỗi tool một format prompt riêng: `commands/*.md`, `*.prompt.md`, `workflows/*.md`, `.codex/prompts/*.md`
- Hôm nay: 2 chuẩn mới đang được toàn ngành áp dụng → **Skill**
- Plan hôm nay: nhắc nhanh khái niệm → **xem demo** → recap cuối

---

## Slide 2 — Skill + script (intro nhanh)

**Heading:** Skill = prompt chuẩn hoá + script (optional) + auto-discovery

**Bullets ngắn gọn:**
- **Phiên bản chuẩn hoá** của `commands/*.md`, `*.prompt.md`, `workflows/*.md`, `.codex/prompts/*.md` → 1 lần viết, nhiều coding agent dùng được
- Cấu trúc: `SKILL.md` (frontmatter + prompt) + optional `scripts/` folder
- **Description** trong frontmatter được load vào context khi start session → agent biết khi nào nên dùng
- **3 cách trigger:** Manual (`/slash`) · Auto (semantic match) · Via Subagent

**Script = mở cánh cửa custom vô hạn (không chỉ là tiết kiệm token):**
- **Tiết kiệm token** — giới hạn file agent phải đọc (sẽ demo ở Slide 3)
- **Connect API chưa có MCP** — bắc cầu sang service nội bộ, CLI cũ, REST API team đang dùng
- **Đóng gói pattern phức tạp** — vd template tạo IT test case (như anh Lâm trên Google Workspace) → biến thành skill share lại cho team
- **Tự động hoá tác vụ deterministic** — generate boilerplate, validate schema, sync data… những thứ chỉ prompt không làm được
- **Tận dụng tool ngoài** — gọi Gemini/local model làm task con (sẽ thấy ở Slide 8)

**Visual gợi ý:** mini-diagram skill anatomy (SKILL.md + scripts/) + icon các use case (token / API / IT test / automation / external tool)

> *Tóm lại: prompt là não, script là tay — kết hợp mới thành agent thực thụ. Vào demo.*

---

## Slide 3 — Demo: Script tiết kiệm token

**Heading:** Cùng task, có/không script — số liệu thật

**Demo videos:**
- `assets/videos/demo-status-task-with-skill-and-without-skill-in-vscode.mkv`
  - **2:30 → 3:17** — không skill: **48.9k tokens**, output thô
  - **3:25 → 4:09** — có skill + script: **42k tokens**, output đẹp + có recommend bước tiếp
- `assets/videos/demo-auto-create-spec-by-semantic-without-slash-command.mkv`
  - **0:13** — có skill: **11k tokens**
  - **0:22 → 0:27** — không skill: **17k tokens** (cao hơn ~54%)

**Take-away tại chỗ:**
- Script giới hạn file agent phải đọc → giảm token đáng kể
- Output chất lượng hơn (format chuẩn, có recommend)

---

## Slide 4 — Demo: Auto-trigger qua semantic

**Heading:** Không gọi tên skill, agent tự chọn

**Demo videos:**
- `assets/videos/demo-skill-auto-trigger-invscode.mkv` — agent tự load skill phù hợp
- `assets/videos/demo-auto-research-efcore-lts-version.mkv` — user không nhắc tên skill / không gọi context7, agent vẫn match description

**Take-away tại chỗ:**
- Description = contract giữa user intent ↔ skill
- Khác `/commands` cũ: phải gõ đúng tên; với skill, viết description tốt là đủ

---

## Slide 5 — Subagent (intro nhanh)

**Heading:** Spawn isolated context cho task chuyên biệt

**Bullets ngắn gọn:**
- Main agent spawn **subagent** = process độc lập, **context riêng**
- Trả về summary → main agent **không bị bloat**
- Dùng khi: research nhiều topic song song, validate/red-team, đọc structure lớn
- **Skill có thể spawn subagent** (combo)
- **Hiện trạng:** mỗi harness 1 kiểu, chưa có chuẩn chung — sẽ thay đổi sớm

**Visual gợi ý:** main agent (200k ctx) → 3 subagent (mỗi cái 50k) → return summary

---

## Slide 6 — Demo: Swarm subagent red-team plan

**Heading:** 3 subagent độc lập rà lại plan

**Demo video:** `assets/videos/demo-pav-plan-redteam-mrr-2093.mkv`

**Cue:**
- **0:40** — load context từ **MCP Obsidian memory** → check impact với feature cũ
- **3:00** — **swarm 3 subagent** validate plan song song
- **9:35** — main agent **confirm từng điểm** từ kết quả red-team

**Take-away tại chỗ:**
- 1 agent tạo plan → dễ miss edge case
- 3 subagent red-team → tăng coverage
- Main agent giữ quyền **synthesize** cuối

---

## Slide 7 — Demo: Swarm research + audit

**Heading:** Không có context sẵn → swarm fetch + audit chắc

**Demo video:** `assets/videos/demo-generate-plan-hard-mrr-2066.mkv`

**Cue:**
- **6:12** — skill yêu cầu đọc `technical-context.md`, `source-code-structure.md` nhưng chưa có → **spawn 2 subagent** research structure → trả summary (không overload main)
- **13:40** — plan tạo xong → **audit lại** → tốn token nhưng đảm bảo chính xác

**Trade-off thực tế:**
- Audit + swarm = **tốn token** → 20$ sub có thể hết quota 1 phát
- Tác giả chỉ dùng với **model Trung Quốc** (limit thoải mái, hallucination cao → cần audit bù)
- Đừng lạm dụng — đo trước khi áp dụng workflow hàng ngày

---

## Slide 8 — Demo (tip cuối): Skill bắc cầu external + audit + pitfall hardcode

**Heading:** Advanced tip — Skill orchestrate multi-provider (Claude + Gemini)

**Demo video:** `assets/videos/demo-research-auto-trigger-skill-gemini.mkv`

**Cue:**
- **1:12** — skill được config gọi **Gemini CLI** đi research → tiết kiệm token Claude
- **1:46** — `gemini-2.5-flash-preview` bị disable → skill fail vì **hardcode** model name → Claude tự fallback sang `gemini-2.5-flash` → success
- **2:27** — Claude **audit lại** kết quả Gemini → đảm bảo chính xác → giải pháp cho halucination
- End — output report chi tiết

**Bài học rút ra tại chỗ:**
- Skill orchestrate **multi-provider** OK — Claude main, Gemini research, Claude audit
- Audit pass = đổi token lấy độ tin cậy
- **Pitfall:** hardcode magic value (model name) → config-driven là chuẩn
- Đây là tip nâng cao — gộp cả Skill + Subagent insight đã thấy ở trên

---

## Slide 9 — Recap + Takeaway + Limitations + Q&A

**Heading:** Tổng kết

**Insight chính xuyên suốt demo:**
- **Script trong skill** không chỉ tiết kiệm token — nó mở cánh cửa **custom vô hạn**: connect API chưa có MCP, đóng gói pattern (IT test, generate boilerplate, validate schema…), tận dụng tool ngoài (Slide 3 + Slide 8)
- **Description tốt** → auto-trigger semantic, không cần nhớ tên skill (Slide 4)
- **Subagent swarm** → red-team & research song song mà main agent không bị bloat (Slide 6, 7)
- **Skill = integration layer** → multi-provider, audit pattern (Slide 8 — tip nâng cao)

**3 takeaway chính:**
1. **Skill = standardize prompt + scripts** → đổi provider dễ, agent auto-discover, giảm token
2. **Subagent = bounded context cho task chuyên biệt** → research/validate/audit song song
3. **Combo Skill + Subagent** → main agent gọn, kết quả chất lượng cao

**Limitations cần biết:**
- Subagent **chưa có chuẩn chung** giữa các harness (sẽ thay đổi sớm)
- Audit pattern **tốn token** → cân nhắc subscription
- Skill **hardcode** → fragile → luôn config-driven

**Mở rộng (mention nhanh, share session sau):**
- `/memory`, `hooks`, `MCP` là các nhánh khác của cùng câu chuyện bounded-context

**Q&A**

---

## Appendix — Asset Index

| Slide | Asset | Path |
|-------|-------|------|
| 3 | demo status w/wo skill | `assets/videos/demo-status-task-with-skill-and-without-skill-in-vscode.mkv` |
| 3 | demo auto-create spec | `assets/videos/demo-auto-create-spec-by-semantic-without-slash-command.mkv` |
| 4 | demo auto-trigger vscode | `assets/videos/demo-skill-auto-trigger-invscode.mkv` |
| 4 | demo auto-research efcore | `assets/videos/demo-auto-research-efcore-lts-version.mkv` |
| 6 | demo plan red-team | `assets/videos/demo-pav-plan-redteam-mrr-2093.mkv` |
| 7 | demo plan hard mrr | `assets/videos/demo-generate-plan-hard-mrr-2066.mkv` |
| 8 | demo gemini bridge (tip) | `assets/videos/demo-research-auto-trigger-skill-gemini.mkv` |
