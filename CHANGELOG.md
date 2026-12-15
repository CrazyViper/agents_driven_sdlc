# Changelog

All skills are released as one bundle. Its version is stored in [VERSION](VERSION), and the release process is described in [RELEASE.md](RELEASE.md).

## [Unreleased]

## [1.1.7] - 2026-12-15

- The orchestrator and all 10 subagent roles now default to `gpt-6.3-astra` with `max` reasoning effort.

## [1.1.6] - 2026-12-06

- The orchestrator, architect, solution reviewer, code reviewer, and mediator now default to `gpt-6.2-sol`. All 11 roles use Sol with `max` reasoning effort by default.

## [1.1.5] - 2026-12-03

- On the short route, the orchestrator shows the compact CR and its summary and waits for explicit approval to implement that version. A task request alone no longer counts as approval.

## [1.1.4] - 2026-11-26

- Changed the default reasoning effort from `ultra` to `max` for all 11 roles in the orchestrator's launch settings.

## [1.1.3] - 2026-11-21

- The orchestrator now lists model defaults for each of the 11 roles. The main orchestrator, architect, solution reviewer, code reviewer, and mediator use `gpt-6.2-astra`. The UX designer, product manager, requirements analyst, test scenario designer, implementation planner, and implementer use `gpt-6.2-sol`. All roles use `ultra` reasoning effort by default.

## [1.1.2] - 2026-11-05

- Small local changes use a compact CR and separate summary in one package folder, reusing accepted design and UI materials. A single small stage needs one final code review.
- Requirements and verification follow agreed obligations and the actual effects of changed code. Additional UI observations do not become acceptance blockers, and unchanged external actions can be checked at their call boundary.
- Fixes retain the existing acceptance criteria and applicable test results. Documentation changes, new reviewers, and stage transitions alone do not require repeating product tests.
- Scenario analysis covers new paths to existing goals and standalone descriptions of current behavior. Short summaries require prototype images and diagrams only when needed for agreed verification.

## [1.1.1] - 2026-11-05

- The orchestrator and UX designer no longer require reading mistake records before starting work.

## [1.1.0] - 2026-11-05

- CR summaries now keep release notes between Goal and Outcome, and the orchestrator presents the verified notes with the completed result for one final user acceptance.

## [1.0.5] - 2026-11-03

- UX prototypes now use standalone clickable HTML mockups, with the current interface as a visual reference for refinements.

## [1.0.4] - 2026-11-01

- UX refinements now start from an exact copy of the interface as implemented at design time, preserving existing component styles and functionality outside the requested changes.

## [1.0.3] - 2026-10-29

- CR summaries now include the main test scenarios planned for implementation as the sixth section, before the document package. Each scenario is a single plain-language sentence stating what the test will check.

## [1.0.2] - 2026-10-29

- CR summaries now explicitly highlight new dependencies between internal components and on external libraries, frameworks, or services in the Changes and Stages sections, naming the dependent component, its dependency, and the purpose.

## [1.0.1] - 2026-10-28

- Added installation with `npx github:CrazyViper/agents_driven_sdlc`. The installer now uses Node.js on Windows, macOS, and Linux; Node.js 22+ replaces the Bash requirement. The destination, installed files, and replacement behavior are unchanged.
- Replaced `scripts/install.sh` with `scripts/install.cjs`. Existing copied installations can be updated with npx or `node scripts/install.cjs` from a local checkout.
- Removed automatic migration from old symlink installations. The installer no longer removes links outside the bundle; conflicting skill paths must be moved manually before installation.

## [1.0.0] - 2026-10-28

The first stable release. Compatibility follows the rules in [RELEASE.md](RELEASE.md#compatibility).

- Added the MIT License for the bundle and preserved Matt Pocock's notices for instructions adapted from `mattpocock/skills`.
- Added a quick start covering cloning and installation, starting a task through the orchestrator, approving the plan, and receiving the implementation result.
- Installation from a working copy or release now copies the entire bundle to `~/.agents/skills/agents_driven_sdlc/`, including the version, license, and attribution notices. Reinstallation replaces this folder in full; source changes take effect only after reinstallation.
- Moved shared storage rules into a separate reference: current materials for each CR are stored in a folder named with its identifier and short title. Temporary reports and diagnostics are stored outside the project tree and are not included in Git or permanent documents.
- The CR summary links only to the main current documents. Run results are shared temporarily with participants and removed after dependent reviews; documents retain brief verification summaries.
- Translated all tracked documentation, skill instructions, references, metadata, and installer messages into English. Communication and generated documents follow the language specified by the user's request and project rules.
- Made `visualize` and `modern-web-guidance` recommended UX dependencies, with local interactive previews and official documentation as alternatives. Missing helper skills do not block the workflow; prototype checks and explicit user approval remain required.
- Set all default subagent launches, including mediation, to `gpt-6.1-sol` with `xhigh` reasoning effort.
- Pinned the quick start to release `v1.0.0`.

### Migrating to Copied Installation

Run the new `scripts/install.sh`. It removes old symlinks at the root of the user's skills directory if they point to this clone or another clone of `CrazyViper/agents_driven_sdlc`. If an ordinary file, directory, or unverified symlink conflicts with installation, the installer stops before replacing the bundle; move the conflicting path manually.

The installer preserves other user skills. Files inside `agents_driven_sdlc/` are replaced in full, so make changes in the source repository. Release `v0.1.0` contains the previous symlink installer; running it again does not roll back the new installation.

## [0.1.0] - 2026-10-27

The first versioned bundle based on the existing skills.

### Included

- Nine skills covering UX prototyping, product definition, scenarios, architecture, verification, planning, review, mediation, and implementation orchestration.
- Shared guidance on the decision tree, concepts, architectural decisions, diagrams, and the CR summary.
- An installer for user-level symlinks that protects ordinary files and directories from being overwritten.

### Added

- A shared SemVer version for the bundle and release rules.
- Instructions for installing, updating, and rolling back to a specific tag through a separate worktree.

### Migration

Skill contents and names are preserved. To migrate from an installation based on a working copy, follow the [instructions for installing a specific version](https://github.com/CrazyViper/agents_driven_sdlc/blob/v0.1.0/README.md#%D0%BA%D0%BE%D0%BD%D0%BA%D1%80%D0%B5%D1%82%D0%BD%D0%B0%D1%8F-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F) once the `v0.1.0` tag is available.
