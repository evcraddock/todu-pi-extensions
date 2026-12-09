# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.10.0] - 2026-12-09

### Added

- Support for updating task due dates. (#146)
- Structured results from note, integration, and approval tools. (#144)

### Fixed

- `/tasks` prefers the active session folder when choosing a default project and preserves saved filters. (#147)
- Task reads now show scheduled dates. (#145)
- Concurrent updates to the same task are serialized. (#143)
- Successful changes are no longer reported as failures when follow-up reads fail. (#141)

## [0.9.1] - 2026-10-22

### Fixed

- Allow task_update to remove scheduled dates using null or an empty string; omission preserves the existing schedule. (#140)

## [0.9.0] - 2026-10-21

Adds scheduled dates to task creation and updates.

### Added

- Support scheduledDate in task_create, task_update, and /task-new. (#139)

### Fixed

- Remove immediate registry verification that could fail successful releases. (#137)

### Changed

- Remove mandatory human merge approval from contributor instructions. (#138)

## [0.8.1] - 2026-10-21

Prevents stale refreshes from restoring completed tasks in the current-task widget and footer.

### Fixed

- Ignore superseded refresh responses after newer refreshes or task-selection changes. (#136)

### Changed

- Simplify contribution workflow guidelines. (#136)

## [0.8.0] - 2026-10-10

Adds structured task reads for codemode while preserving readable output.

### Added

- Validated structured outputs for task_list and task_show. (#134)
- Shared structured-result contracts. (#132)
- Opt-in, isolated real-runtime codemode compatibility smoke. (#135)

### Changed

- Preserve due, scheduled, created, and updated task dates. (#133)

### Fixed

- Show outbound-assignee warnings even when a task has no comments. (#134)

## [0.7.0] - 2026-10-08

Updates the supported Pi runtime baseline.

### Changed

- Upgrade Pi libraries to stable 1.1.0. (#131)
- Require Node.js 22.19.0+ and Pi 1.1.0+ within the 1.x release line; drop older-runtime support. (#131)

## [0.6.0] - 2026-10-08

Gives task titles more screen space in `/tasks`.

### Changed

- Use the full terminal width for single-line task titles, with status, priority, and project on the second line. (#130)
- Preserve keyboard navigation, filtering, and scrolling. (#130)

## [0.5.1] - 2026-09-28

Fixes false assignee conflicts during task updates.

### Fixed

- Treat null assignee parameters and empty incremental lists as no-ops, preserving status-only updates, explicit clearing, and genuine conflict checks. (#129)

### Changed

- Clarified assignee parameter guidance. (#129)
- Switched npm releases to trusted publishing. (#128)

## [0.5.0] - 2026-09-28

This release makes Todu connectivity status available on demand, keeps Pi usable when the Todu daemon is unavailable, and updates the Pi runtime libraries.

### Added

- Added `/todu-status` to report Todu daemon availability and version, plus sync server configuration and connection state. (#127)

### Fixed

- Prevented Todu daemon connection attempts from blocking Pi startup when the daemon is unavailable. (#126)
- Preserved clear errors when daemon-dependent features are invoked without an available daemon. (#126)

### Changed

- Removed the persistent sync indicator from the Pi footer in favor of `/todu-status`. (#127)
- Updated `@earendil-works/pi-ai`, `pi-coding-agent`, and `pi-tui` to `0.87.1`. (#125)

## [0.4.3] - 2026-07-04

This release updates the extension’s npm dependencies so installed Pi packages receive the latest compatible Todu and Pi runtime versions.

### Changed

- Upgraded Todu, Pi, TypeScript, test, lint, formatting, and related direct npm dependencies to latest stable versions. (#124)
- Refreshed the lockfile and applied npm audit fixes. (#124)
- Updated compatibility code for newer `@todu/core` branded actor IDs, TypeScript 6, and TypeBox schema inference. (#124)

## [0.4.2] - 2026-06-05

This release fixes typed task pickup so direct `pick up task-<id>` prompts update the active task UI context the same way `/tasks` pickup does.

### Fixed

- Selected the referenced task as the current task when a user types `pick up task-<id>` or `pickup task-<id>`, while preserving the existing `/tasks` pickup behavior. (#123)

## [0.4.1] - 2026-05-07

This release fixes `/tasks` startup under the renamed Pi runtime package namespace.

### Fixed

- Updated Pi runtime imports and package metadata from `@mariozechner/*` to `@earendil-works/*` so `/tasks` uses the host Pi theme/runtime singleton. (#120)

### Changed

- Added a package smoke check and regression test to prevent old Pi runtime imports from returning. (#120)

## [0.4.0] - 2026-04-24

Improves task tool coverage with label support and aligns note lookup behavior with the upstream daemon `note.get` RPC.

### Added

- Added label support to `task_create` and `task_update` tools (#116)

### Fixed

- Updated note lookup behavior to use the daemon `note.get` RPC for `note_show`, including direct not-found handling (#118)

### Changed

- Added planning documentation for habit and recurring agent tools

## [0.3.0] - 2026-04-23

This release adds label support to the task mutation tools so agents can tag tasks during creation and update task labels without manual follow-up.

### Added

- Added label support to `task_create`, allowing labels to be set when creating a task. (#116)
- Added label update support to `task_update`, including additive label changes and label removal. (#116)

### Changed

- Updated the task tool surface and packaged tool metadata to document label arguments for task creation and updates. (#116)

## [0.2.0] - 2026-04-16

This release expands the multi-user actor rollout in `@todu/pi-extensions`. It adds actor-aware task and note handling, project authorization management, and new mapping, trust, and approval surfaces for integration-backed workflows.

### Added

- Added actor-aware task and note flows so task assignees and note authors can be represented by actor IDs with display-name hydration. (#112)
- Added actor management tools and project authorized-assignee management tools. (#113)
- Added integration mapping, trust-management, approval, and warning tools and UI surfaces. (#114)

### Fixed

- Preserved fallback assignee display names during actor hydration. (#112)
- Made actor display hydration best effort when actor listing is unavailable. (#112)
- Wired actor validation into project update tools so runtime project auth updates validate actor IDs consistently. (#113)

### Changed

- Task and note views now surface approval metadata and binding-scoped unmapped assignee warnings where available. (#114)
- Task assignment flows now enforce project authorization and archived-actor rules for new assignments while preserving stale historical assignments. (#113)

## [0.1.0] - 2026-04-14

Initial public release of `@todu/pi-extensions`, a Pi package that brings todu-backed task, project, habit, recurring task, and note workflows into Pi with native tools, commands, and TUI integrations.

### Added

- Native Pi package support for `@todu/pi-extensions`, including built `dist/` packaging, npm-ready metadata, release automation, and a repo-local Pi release skill (#110)
- Native task read and mutation tools for listing, showing, updating, moving, and deleting tasks (#71, #74, #77, #78, #87, #96, #98)
- Task browse, detail, creation, clearing, current-task context, saved filters, and quick-action command flows inside Pi (#71, #73, #80, #82)
- Native project tools and services, including project listing, lookup, CRUD operations, and repository integration helpers (#71, #73)
- Native habit tools and commands, including habit listing, detail, streak-aware check handling, and habit note support (#74, #80, #89, #90, #94)
- Native recurring task tools and shared scheduling support (#73)
- Native note tools, including note listing and full note detail lookup (#88, #104)
- Sync status UI and daemon-backed integration foundations, including persistent daemon connection management and client wrappers (#71, #73)

### Changed

- Updated Pi dependencies to the latest stable versions (#99)
- Improved `/tasks` with default project/status/priority filtering and richer date and timezone-aware list filters (#82, #92, #96, #98)
- Refined install and development documentation for the packaged workflow (#110)

### Fixed

- Removed truncation from `note_list` results so note content is returned in full (#105)
- Removed item caps from list tool formatters for more complete result sets (#103)
- Tolerated missing streak data in habit check responses (#94)
- Made project repo-context resolution injectable and improved project-name lookup during task creation (#82)
- Fixed several task-flow UI edge cases around task creation, detail actions, sync status, and error handling (#71, #73, #80)
