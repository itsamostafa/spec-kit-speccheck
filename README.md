# SpecCheck for Spec Kit

Which decisions still need a product owner, and which rules just need a test? SpecCheck reviews one feature specification before planning. It traces each finding to the source and returns questions and Given/When/Then scenarios in chat.

Development preview · 0.1.0 · independent community project. No catalog listing or published release yet. Separate from the [TensorPass web demo](https://itsamostafa.github.io/spec-check/). Uses your configured agent. No additional provider, hooks or server required. Your agent's data policies apply. Use fictional data for trials.

## Install locally

Clone this repository outside your target project. From an initialized Spec Kit project with CLI 1.5.1 and Copilot or Codex, run:

```sh
specify extension add --dev /absolute/path/to/-spec-kit-speccheck
specify extension list
```

Reload your agent. Replace the path below with a workspace-relative spec. If omitted, exactly one specs/*/spec.md must exist.

- Copilot: `/speckit-speccheck-review specs/001-payment/spec.md`
- Codex: `$speckit-speccheck-review specs/001-payment/spec.md`

## Try a payment retry

In a disposable project copy [the sample](examples/payment/spec.md) to specs/001-payment/spec.md. Run the review. Expect a question about retrying while pending, a test for the allowed retry after failure, and recognition that AC-1 covers confirmed payments. The review must not invent a pending-payment policy. Verify the output before acting on it.

See [release plan](PLAN.md) for verification status and remaining work.
