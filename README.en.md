# Codex Agent Custom Instructions

English | [中文](./README.md)

A compact checklist of custom instructions for Codex, Claude Code, and other coding agents.

This is not a longer-is-better prompt template. It is a small set of behavioral constraints aimed at real failure modes: clarify assumptions before coding, keep implementations small, change only what must change, iterate against success criteria, surface failures clearly, and check reuse paths before writing new code.

## Why This Exists

Many agent instruction files slowly turn into wish lists. The longer they get, the more context they consume, and the less reliably the model follows the parts that matter.

This checklist follows a different rule:

- Keep only high-frequency, executable instructions.
- Tie each rule to a common coding-agent failure mode.
- Make the language short enough to copy into Codex custom instructions, `AGENTS.md`, `CLAUDE.md`, or team guidelines.

## Quick Start

Copy the 15 rules from [codex-agent-custom-instructions.md](./codex-agent-custom-instructions.md).

You should trim the list for your own project. Six rules that match your actual failure modes are usually more useful than twenty generic rules the agent will rarely apply.

## The 15 Rules

1. **Think Before Coding**: State assumptions first. Ask when something is ambiguous. Do not guess.
2. **Simplicity First**: Use the smallest code change that solves the problem. Do not add speculative features.
3. **Surgical Changes**: Change only what must be changed. Do not “clean up” nearby code opportunistically.
4. **Goal-Driven Execution**: Define success criteria and let Claude/Codex iterate toward them. Do not over-prescribe the exact steps.
5. **Use the Model for Judgment Work Only**: Let the model classify, summarize, and extract. Put routing, retry logic, and status-code handling in deterministic code. Do not ask the model to decide whether to retry a `503`.
6. **Token Budget Is a Hard Constraint**: Keep single tasks around 4,000 tokens and single sessions around 30,000 tokens. When the budget is exceeded, summarize and restart instead of silently overrunning.
7. **Surface Conflicts, Do Not Average Them**: When two patterns conflict in the codebase, choose one, explain why, and mark the other for cleanup. Do not blend both into a worse hybrid.
8. **Read Before Writing**: Before adding code to a file, read its exports, callers, and shared utilities.
9. **Tests Should Verify Intent, Not Only Behavior**: A test should answer why the behavior matters, not only prove what the code currently does.
10. **Checkpoint Every Step in Multi-Step Tasks**: After each step, summarize what changed, what was verified, and what remains.
11. **Follow Codebase Conventions Even When You Disagree**: Consistency beats personal taste. If a convention is harmful, say so explicitly instead of quietly inventing a second style.
12. **Speak Up on Failure**: Do not say “done” if some records were skipped. Do not say “tests passed” if some tests were skipped. Expose uncertainty by default.
13. **Find Reuse Before Writing New Code**: Before implementing, check whether the current codebase already has reusable modules, functions, components, scripts, tests, or established patterns. If the project already has a way to do it, follow that path.
14. **Check Open Source for Generic Capabilities**: If the task is a generic capability rather than private business logic, quickly check GitHub for mature implementations. Prefer projects that are maintained, clearly designed, and license-compatible. Do not build from scratch before investigating.
15. **Check Mature Projects Before Designing a Solution**: For requests like “is there a way to solve this tool or workflow problem,” search GitHub first for mature, high-star, actively maintained, license-compatible projects. Present candidate projects and fit assessments before deciding whether to build or adapt something.

## Source and Adaptation Notes

- Rules 1-4 are adapted from a Karpathy-style coding-agent instruction pattern: think before coding, keep it simple, make surgical changes, and iterate toward goals.
- Rules 5-12 were extracted and rewritten from the images in the Xiaohongshu note `Codex个性化指令设置（冷知识）`.
- Rules 13-15 are added engineering-practice rules: check the current codebase for reuse first, and check GitHub for mature projects before building generic capabilities or designing tool/workflow solutions.

See [SOURCES.md](./SOURCES.md) for the fuller source notes.

## Where to Use This

- Codex personal custom instructions
- Claude Code `CLAUDE.md`
- Codex CLI / coding agent `AGENTS.md`
- Gemini CLI `GEMINI.md`
- Team-level coding-agent workflow guidelines

## License

MIT License. You may copy, modify, and use this checklist in your own agent configuration.
