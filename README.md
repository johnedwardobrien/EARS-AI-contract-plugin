# EARS AI Governance Contracts

**Governance for the logic inside large Cursor plugins.** Pronounced E-A-R-S (Easy Approach to Requirements Syntax). "EARS Contract" for short.

A Cursor plugin that governs another Cursor plugin. It distills every logic-bearing markdown file (skills, rules, references, agents, commands) into one contract of chained EARS statements, then checks each later change against that contract.

## What it does

In a large plugin, the prose markdown is the logic, but usually nothing governs it. Any edit can quietly contradict a rule in another file. An EARS Contract adds that missing layer:

- **Establishes the contract.** Converts your prose into [EARS statements](https://alistairmavin.com/ears/) in one master document that covers every file and discernible function.
- **Reviews every change.** Checks each new edit and plan against the contract before it is made.
- **Escalates conflicts to you.** Contradictions and gaps are raised as questions. You make the ruling, not the agent.
- **Keeps a record.** Logs resolved contradictions and clarifications, and tracks open questions.
- **Stays in sync.** Updates the contract along with your approved changes.

The effect is similar to Test-Driven Development (TDD): large changes are checked against an explicit statement of intended behavior.

## How to use

Run the `/ears-init` skill in your plugin's repo. Governance is opt-in: nothing is enforced until you initialize. After that, the contract is consulted automatically on every new change and plan.

### Govern only some folders

Pass `--target=` to limit the scope:

```
/ears-init --target=skills/foo --target=rules
/ears-init --target=skills/foo,rules
```

- The targeted folders are saved as `scope` in `spec/sources.json`, and later checks and compiles stay within them.
- If any target is not a valid folder, init stops and shows the invalid values, the closest matching folders, and the usage line.
- Running `/ears-init` again skips files that are already initialized. It only checks that the contract covers them and adds any missing statements.

## Governance lifecycle

1. **Install.** Nothing happens yet. The rules do nothing until `spec/EARS.md` exists.
2. **Initialize.** Run `/ears-init`, or ask the agent to "initialize EARS". It scans the markdown, asks you about every contradiction or ambiguity it finds, and produces a Plan with the markdown cleanups and the spec build. You can run it again later with other targets.
3. **Ratify.** Execute the Plan. This runs `ears-compile`, which writes the contract to `spec/` at the plugin root.
4. **Enforce.** From then on, `rules/ears-guard.mdc` runs `ears-check` before every edit or plan. Contradictions are put to you as questions, and every plan begins with "EARS Findings and Proposed Spec Updates" (`ears-update-plan`).

## The governance record

| File | Governance role |
| --- | --- |
| `spec/EARS.md` | **The contract.** EARS statements ordered by section, then file, then function |
| `spec/decisions.md` | **The rulings.** Log of resolved contradictions and clarifications |
| `spec/open-questions.md` | **The docket.** Unresolved items |
| `spec/glossary.md` | **The definitions.** Canonical subjects and terms |
| `spec/sources.json` | **The inventory.** Governed sources with hashes, used to detect drift |

For the formats, see `references/ears-syntax.md` and `references/spec-format.md`. This repo's own `spec/` is a worked example.

## Why governance?

As a Cursor plugin grows, it gets harder to trust that its prose stays logically consistent. Without a contract, maintainers have to read through changes and Plans and intuit where an edit might cause side effects elsewhere.

An EARS Contract gives them a persistent source of truth that is easy for both people and LLMs to read and reference, and much cheaper to maintain than re-auditing the full prose. Maintainers can keep working as they did before, with an added guardrail.

It also helps a plugin survive changes in ownership. New maintainers can see exactly where their approach clashes with earlier decisions, and adapt accordingly.

EARS itself comes from the work of [Alistair Mavin and the team at Rolls-Royce](https://alistairmavin.com/ears/). This project applies that lightweight requirements syntax to the logic in plugin markdown.

For the full reasoning, read my [blog post](https://www.johnobrien.dev/posts/ears-easy-approach-to-requirements-syntax-master-ledgers-for-syndicating-logical-coherence-in-markdown-plugins). The same strategy could be adapted for other platforms, such as Codex.

## Status and cost

This is a **proof of concept**. Try it on a test branch first and review the contract it produces.

The first initialization and cleanup can be the most expensive part, depending on your model and plugin size. For example, initializing an entire 120k-word Cursor plugin found 99 issues, including 15 "major" logical contradictions. Once I had answered the questions, remediating them all cost a little over $100 using Opus 5.5 medium (circa December 2026). To start smaller, use `--target=` on a single folder.

After that, targeted changes ideally shouldn't add much to your regular development costs.

**No lock-in.** The contract is a governance layer, not a runtime dependency. Your plugin should never depend on it, and you can remove it at any time.

## Contributing

Please submit any issues. Feel free to fork.
