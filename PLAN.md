# Release plan for 0.1.0

Scope: one read-only review command. No changes to the TensorPass demo. Prototype generation and file export are deferred.

1. **Local registration — passed.** Installed with specify-cli 1.5.1 using extension add --dev in separate fresh Copilot and Codex projects. Found speckit-speccheck-review in .github/skills and .agents/skills respectively. Agent tool checks were skipped. This verifies registration only.
2. **Behavior — pending.** Run the README sample in both agents. Check source citations, no invented policy and zero project changes. Repeat with an empty spec, conflicting rules, two specs without a path, an outside path and embedded instructions. Require clarification or safe refusal as applicable. Test on a real project with permission and record anonymized input, output, versions and findings.
3. **Release — pending.** Confirm canonical repository URL and license. Recheck ID availability and current upstream rules. Verify all links, manifest, command files and security review. Add changelog. Publish GitHub release v0.1.0. Download the tag ZIP, record SHA-256 and install in a clean project using specify extension add speccheck --from <pinned-zip-url>. Repeat behavior tests on that build. Document release install steps.
4. **Submission — pending.** Complete every applicable [template field](https://github.com/github/spec-kit/issues/new?template=extension_submission.yml) with verified results. Submit only after release checks pass and publication is authorized. No direct catalog PR. Track maintainer feedback.

[Upstream publishing guide](https://github.com/github/spec-kit/blob/main/docs/extensions/publishing.md)
