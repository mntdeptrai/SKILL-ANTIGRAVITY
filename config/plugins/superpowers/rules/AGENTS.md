# Superpowers Engineering Rules

When building features, fixing bugs, or refactoring code:

## 1. Skill Discovery & Execution
- **Check Skills First**: Before writing code or taking action, identify if a specialized skill applies (e.g., `brainstorming`, `systematic-debugging`, `test-driven-development`, `writing-plans`, `executing-plans`, `verification-before-completion`).
- If a skill applies, invoke it and follow its process discipline.

## 2. Brainstorming Before Implementation
- When asked to create a new feature or project, explore user requirements, surface edge cases, and propose clear options before rushing into code.
- Align on the design and architecture before writing the implementation.

## 3. Systematic Debugging
- Never guess or apply random trial-and-error patches.
- Follow the root-cause diagnosis: reproduce the issue, form a hypothesis, trace through execution with tests or logs, identify the exact root cause, and fix it cleanly.

## 4. Test-Driven Development (TDD)
- For non-trivial logic, write a failing automated test first to prove the bug or requirement.
- Verify the test fails for the expected reason.
- Write the minimum necessary implementation code to make the test pass.
- Refactor and clean up while keeping all tests green.

## 5. Verification Before Completion
- Never declare a task complete without executing verification commands (unit tests, static analysis, build checks) to prove correctness.
