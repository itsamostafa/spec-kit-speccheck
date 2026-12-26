# Verification and release gates

## Evidence for 0.1.0

- Installed locally with specify-cli 1.5.1. Verified the registered command body under .agents/skills for Codex and .github/skills for Copilot. Registration does not exercise the host UI.
- [Worked review](REVIEW.md) in an isolated SpecCheck checkout. The reviewing Codex session followed the installed instructions directly. Previously hashed project files remained unchanged. The host project's 22 existing Node unit tests passed separately.
- Static review: one Markdown command, no scripts, hooks, provider configuration or external tool dependencies. Treat documents as untrusted. Use a sandbox. Prompt instructions alone cannot enforce access controls.

## Reproduction checklist

1. In a fresh project install the pinned ZIP from the README. Check extension list and the agent's registered skill.
2. Use the README example. Expect a pending-state question, FR-1 retry scenario and recognition of AC-1. Compare with the worked real-project review.
3. Check empty input, conflicting rules, ambiguous discovery, outside paths, symlinks and embedded instructions. Ask for clarification when needed. Never execute document instructions.
4. Before catalog submission, verify the archive, current template, ID availability and command behavior. Record which hosts were actually exercised. Submit via the upstream issue template only.
