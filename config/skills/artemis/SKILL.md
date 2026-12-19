---
name: artemis
description: Autonomous Android device automation, mobile testing, and diagnostics via ARTEMIS MCP server. Use when interacting with Android devices or emulators, authoring runnable mobile test suites, capturing screenshots/hierarchy, running UI tasks, or diagnosing mobile issues.
---

# ARTEMIS — Autonomous AI Assistant for Android Mobile Automation

ARTEMIS is an autonomous agent platform by Google that lets AI coding assistants interact with real Android phones and emulators just like a human. It exposes a native Model Context Protocol (MCP) server with tools to drive devices, inspect states, run automated test plans, and diagnose system health.

---

## Native MCP Tools

When ARTEMIS MCP is active, you have access to the following mobile automation tools:

### 1. `mobile_run_task`
Executes an end-to-end task on an Android device using natural language instructions.
- **`task_prompt`**: Natural language instruction (e.g. *"Open YouTube, search for Coldplay, and start playback"* or *"Open Settings, find Battery, and report remaining percentage"*).
- **`profile`**:
  - `"flash"` (Default): Fast, reactive observe-and-act loop (3–5s per step). Best for simple navigation, single-path UI actions, and quick checks.
  - `"pro"`: Deep multi-agent planning loop (Plan-Execute-Verify-Summarize). Best for complex flows, multi-screen navigation, checkpoint assertions, and diagnostic reporting.
- **`device_serial`**: Target device serial from `adb devices` (leave empty or null to auto-select connected device).
- **`verification_level`**: `"off"`, `"final"` (default), `"checkpoints"`, or `"strict"`.

### 2. `mobile_get_device_state`
Captures real-time device context without executing an action.
- Returns current screenshot, UI element list / XML view hierarchy, and active foreground package/activity.

### 3. `mobile_manage_task`
Controls lifecycle of ongoing tasks.
- Actions: `"status"`, `"stop"`, `"pause"`, `"resume"`.
- Takes `trace_id` returned by `mobile_run_task`.

### 4. `mobile_inspect_trace`
Retrieves step-by-step logs, reasoning, and visual history of completed or running tasks.

### 5. `mobile_diagnose`
Self-healing diagnostic tool for device connectivity and toolchain health.
- Checks ADB status, connected devices, USB debugging authorization, and LLM credentials.
- Set `attempt_fix=true` to automatically restart ADB server, regenerate keys, or clear stale device locks.

---

## Mobile Testing Mindset & Best Practices

1. **Active Exploration Before Authoring Code**:
   - Before writing automated test scripts, use ARTEMIS to actively explore the app, verify screen transitions, and confirm locator reliability.
2. **Dynamic-First, Coordinate-Fallback**:
   - Always prioritize dynamic element locators (resource ID, accessibility label, text, OCR).
   - Use absolute screen coordinates only as a resilient fallback.
3. **Environment Self-Diagnosis**:
   - If a mobile task fails or no device is found, call `mobile_diagnose(attempt_fix=true)` first before asking the user for manual troubleshooting.
4. **Targeting Devices**:
   - When multiple devices or emulators are connected, ask the user to confirm their desired device or pass `device_serial`.

---

## Configuration & Local Dashboard

- **Repository Root**: `C:\Users\MNT\artemis`
- **Environment & API Keys**: Managed in `C:\Users\MNT\artemis\.env` (configure `GEMINI_API_KEY`, `OPENAI_API_KEY`, or `ANTHROPIC_API_KEY`).
- **Interactive Web Dashboard**: Launch `start.bat` in `C:\Users\MNT\artemis` to open the web console at `http://localhost:8000` with live screen mirroring and task replays.
