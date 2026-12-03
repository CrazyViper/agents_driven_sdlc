# agents_driven_sdlc

A bundle of skills for the full software development lifecycle (SDLC): from refining an idea through creating interactive prototypes and designing the architecture to writing code, adding test coverage, and reviewing the complete set of changes.

Each cycle focuses on a single product change, documented in a CR (change request) package.

Communication and generated documents follow the language specified by the user's request and project rules.

## Quick Start

You need Node.js 22 or later with npm, Git, and a configured local Codex with subagent support. The installer uses Node.js and works from PowerShell on Windows or a terminal on macOS and Linux. Check that the models in the [orchestrator settings](skills/orchestrator/SKILL.md#prepare-the-work) are available.

Recommended for UI work: `visualize` by OpenAI for inline previews, and [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) for current web guidance. These optional skills are not installed by this bundle; without them, the designer uses a local interactive preview and current official platform documentation.

### 1. Install the Skill Bundle

Run:

```text
npx github:CrazyViper/agents_driven_sdlc
```

This downloads the current default branch and copies nine skills to `~/.agents/skills/agents_driven_sdlc/` (`%USERPROFILE%\.agents\skills\agents_driven_sdlc\` on Windows), including the version, license, and attribution notices. The installer prints the installed version and skill count. You do not need to clone the repository yourself or keep its downloaded copy.

Run the same command to update or reinstall the bundle. Files inside the bundle directory are replaced; other user skills are preserved. To pin a version, append `#<tag-or-commit>` to the GitHub source. Installation through npx is supported starting with `v1.0.1`.

### 2. Open Your Project and Start the Orchestrator

Open your project in Codex and enter this in a new chat:

```text
$orchestrator add the ability to mark an entry as a favorite
```

Replace the example with your task. If the skill is not detected, check that `~/.agents/skills/agents_driven_sdlc/orchestrator/SKILL.md` exists and restart Codex.

### 3. Answer Questions, Approve the Prototype, Then the Architecture and Plan, and Accept the Completed Work

The orchestrator studies the project and clarifies open questions. On the short route it prepares a compact change request (CR) and its summary, then goes to step 3. The full route starts at step 1.

1. First, it prepares a prototype and shows it to you for approval. This stage is skipped for tasks without interface changes.
2. After any required prototype approval, it prepares the detailed design and implementation plan.
3. On either route, it shows you the package and its summary, identifies the version, and waits for your explicit approval to implement that version.
4. After the final internal review, it shows the result, the full release notes, and a link to the CR summary, then asks you to accept the result and notes together.

The prototype and plan can be revised based on your feedback as many times as needed. The orchestrator moves to the next stage once you are satisfied with the result and approve it.

## Skills

| Skill | Output |
| --- | --- |
| [orchestrator](skills/orchestrator/SKILL.md) | Role coordination, package approval, and plan execution. |
| [ux-designer](skills/ux-designer/SKILL.md) | A verified interactive prototype and user decisions. |
| [define-product-change](skills/define-product-change/SKILL.md) | The CR goal and scope, domain model, and chosen approach. |
| [develop-user-scenarios](skills/develop-user-scenarios/SKILL.md) | Scenarios and verifiable functional and non-functional requirements. |
| [design-project-architecture](skills/design-project-architecture/SKILL.md) | Architecture, contracts, and a map of specific files. |
| [design-test-scenarios](skills/design-test-scenarios/SKILL.md) | Coverage, test scenarios, and data and environment conditions. |
| [plan-change-implementation](skills/plan-change-implementation/SKILL.md) | A plan of stages that can be verified in sequence. |
| [review-solution](skills/review-solution/SKILL.md) | A verdict on a specific version of the complete package. |
| [mediate-solution](skills/mediate-solution/SKILL.md) | Verified grounds for a disagreement and a log of its resolution. |

The rules for [diagrams](skills/orchestrator/references/diagrams.md), [execution](skills/orchestrator/references/execution.md), and [mediation](skills/mediate-solution/references/discussion.md) are in their respective references.

Subagent types, models, and reasoning effort levels are listed under "Default launch settings" in the [orchestrator skill](skills/orchestrator/SKILL.md#prepare-the-work). To customize the bundle, edit the source files in a local checkout and run `node scripts/install.cjs` from its root. A later installation from GitHub replaces those local customizations.

Use the [decision tree](skills/orchestrator/references/decision-tree.md) when working through alternatives, the [concept guidance](skills/define-product-change/references/concepts.md) when clarifying terms, and the [decision record guidance](skills/design-project-architecture/references/decision-records.md) for architectural decisions that are hard to reverse. Apply these instructions as needed for the task.

## Use Cases

These products are developed using the skills in this repository.

- [Video Transcription](https://videotranscription.tech/): a Chrome extension that transcribes audio from the current tab with timestamps and exports transcripts as Markdown or plain text.
- [TranscribePad](https://transcribepad.tech/): a macOS app that records microphone and system audio, transcribes meetings locally, and combines transcripts with notes and AI summaries.
- **Shared backend**: a common server for both products with monitoring dashboards configured. It was also developed using this skill bundle.

## Versioning and Change History

- The shared bundle version is stored in [VERSION](VERSION).
- Changes are documented in [CHANGELOG.md](CHANGELOG.md).
- SemVer and release rules are in [RELEASE.md](RELEASE.md).

## License

The bundle is distributed under the [MIT License](LICENSE). Adapted materials and attribution notices are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
