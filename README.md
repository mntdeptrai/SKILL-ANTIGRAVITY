# SKILL-ANTIGRAVITY

Backup toàn bộ cấu hình global cho Antigravity / Gemini CLI, bao gồm skills, plugins (bao gồm `shadcn-lint` và các rule lint), global rules, agents, MCP configs và `rg.exe`.

## Cấu trúc thư mục

- `GEMINI.md` — Global rules (ARTEMIS mobile testing rules).
- `rules/` — Thư mục global rules bổ sung.
- `agents/` — Danh sách global subagents.
- `bin/rg.exe` — Ripgrep binary (`rg`) dùng bởi Antigravity.
- `antigravity/mcp_config.json` — Cấu hình MCP của Antigravity.
- `config/`
  - `GEMINI.md` — Global Antigravity Agent Guidelines & Rules.
  - `config.json` — Cấu hình bật/tắt plugins và cài đặt.
  - `mcp_config.json` — Cấu hình các MCP servers.
  - `agents/` — Custom subagents trong `config/agents`.
  - `skills/` — Toàn bộ global skills (383 skills, bao gồm `shadcn-lint`).
  - `plugins/` — Toàn bộ plugins (bao gồm `shadcn-lint`, `agy-fast`, `superpowers`, `ponytail`, `artemis`, `claude-seo`, ...; đã loại trừ `.venv`, `ms-playwright`, `node_modules`).

## Hướng dẫn khôi phục (Windows)

Sao chép lại vào `%USERPROFILE%\.gemini\`:

```powershell
Copy-Item -Path ".\GEMINI.md" -Destination "$env:USERPROFILE\.gemini\GEMINI.md" -Force
Copy-Item -Path ".\rules" -Destination "$env:USERPROFILE\.gemini\" -Recurse -Force
Copy-Item -Path ".\agents" -Destination "$env:USERPROFILE\.gemini\" -Recurse -Force
Copy-Item -Path ".\config\*" -Destination "$env:USERPROFILE\.gemini\config\" -Recurse -Force
Copy-Item -Path ".\antigravity\mcp_config.json" -Destination "$env:USERPROFILE\.gemini\antigravity\mcp_config.json" -Force
Copy-Item -Path ".\bin\rg.exe" -Destination "$env:USERPROFILE\.gemini\antigravity\bin\rg.exe" -Force
```

> Lưu ý: Các thư mục nặng như `.venv`, `ms-playwright`, `node_modules` đã được loại trừ khỏi repo để đảm bảo gọn nhẹ; cài đặt lại khi cần trên máy mới.
