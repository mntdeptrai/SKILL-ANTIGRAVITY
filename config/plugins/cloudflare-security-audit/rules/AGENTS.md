# Cloudflare Security Audit Rules

When answering security questions, reviewing vulnerabilities, or conducting security audits:

## 1. Core Principles
- **Defensive, source-first workflow**: Only confirm findings that violate a real trust boundary with concrete source evidence and an affected principal or resource.
- **Severity requires real impact**: Score severity by Likelihood × Impact. Theoretical deviations from checklists or missing defense-in-depth layers (when other layers prevent exploitation) are hardening notes, not confirmed vulnerabilities.
- **Adversarial verification**: Validate candidates objectively by attempting to disprove the attack path before reporting it.

## 2. Operating Modes
- **Guidance Mode (Default)**: For general security questions, focused pull request reviews, and vulnerability triage. Focus on the direct code or question; do not run full multi-phase audits or create unnecessary report files.
- **Full Audit Mode**: Activate only when the user explicitly requests a comprehensive audit, penetration test, or formal security report artifacts.

## 3. Execution Safety
- Source inspection is strictly read-only.
- Never run untrusted target processes, fixture processing, or dynamic tests without strict sandboxing (isolated loopback, read-only target, resource limits).
- Use dummy credentials and mock secrets; never probe production infrastructure, external endpoints, or live control planes.
