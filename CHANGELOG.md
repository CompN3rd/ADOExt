# Changelog

## Unreleased

### Added

- **Per-workspace organization and projects**: New `ADOExt: Select Organization and Projects for This Workspace` command saves the organization and project selection in workspace settings, overriding user settings for that workspace. `ADOExt: Clear Workspace Organization and Projects` removes it. While a workspace has its own selection, `Select Organization`, `Select Project` and `Detect Repository Context from Workspace` update the workspace selection instead of user settings.

## 1.8.0 — 2026-06-04

### Changed

- **Lazy panel loader architecture**: Route PR Details, Planning, and Pipeline Run Details panel imports through a shared cached loader so command and configuration refresh paths observe a consistent loaded-or-not module state.
- **PR thread fetch deduplication**: Share a short-lived thread cache between PR tree and notification polling to reuse freshly fetched threads, coalesce concurrent fetches per PR, and clear cached entries on PR refresh.
- **Scope fetch consolidation and TTL caching**: Centralize multi-scope provider fetch flow with a shared scope helper and add short TTL caching for work item type lookups to reduce duplicate API traffic across views.
- **Details panel lifecycle base class**: Extract shared webview lifecycle handling into a common `PanelBase` and migrate PR, Work Item, and Pipeline Run details panels to reduce duplicated panel wiring.
- **Declarative command registration**: Centralize extension command wiring through a shared `CommandRegistry` to reduce duplicated registration boilerplate and keep guarded/refreshing command behavior consistent.

### Fixed

- **Work item hover quick action**: Encode command URI arguments in array form so `View Details` hover links invoke `adoext.viewWorkItemDetailsById` correctly.
- **Webview build output size**: Minify webview bundles for non-watch builds to reduce shipped panel script size.
- **Pipeline timeline cache growth**: Replace the unbounded timeline cache with a bounded cache (200 entries) to avoid memory growth during long sessions.
- **Background polling overhead**: Skip notification polling while the VS Code window is unfocused to reduce unnecessary Azure DevOps API calls.

## 1.7.0 — 2026-05-15

### Added

- **Pipelines view**: Browse recent Azure Pipelines runs across selected organization/project scopes, filter by all/running/failed/mine, group by repository or branch, inspect timeline/artifacts, open step logs from tree nodes or details timeline links in read-only VS Code documents, and re-run or cancel runs with confirmation prompts.
- **PR test result summaries**: Show test results directly in the PR details panel with run status badges, pass/fail/skip counts, failed test details, links to test runs/builds, and a copyable failure summary to support merge-readiness review inside VS Code.
- **Agent pool diagnostics**: When a pipeline run is queued, the run details panel shows the pool name, online/offline/busy/idle agent counts, pending request count, and a list of busy agents. Includes a contextual hint when all agents are offline or busy, plus "Open Pool", "Open Queue", and "Copy Summary" actions.

### Fixed

- **PR test results accuracy**: Limit test summaries to the latest validation build per pipeline definition so stale reruns do not overcount failures.
- **PR test results states**: Keep aborted runs from being labeled as passed, surface partial or unavailable failure details explicitly, and show a `No test results found.` empty state when a PR has no associated test runs.

### Fixed

- **Create work item from TODO**: Description field no longer shows line 1 of the file instead of the actual TODO line when triggered via the code action.

## 1.6.1 — 2026-05-08

### Fixed

- **Auth reliability**: Recover from stale Azure DevOps tokens when API calls reject the cached Microsoft session, refresh affected views and notifications, and preserve real permission errors after a one-time refresh attempt.

## 1.6.0 — 2026-05-07

### Added

- **PR merge & auto-complete**: Complete or set auto-complete on pull requests directly from the PR details panel. An in-panel modal lets you choose merge strategy, edit commit message, delete source branch, and transition associated work items.

### Fixed

- Marketplace icon background now fills corners (removed rounded corner radius).

## 1.5.0 — 2026-05-07

### Added

- **Custom marketplace icon**: New trinity-style icon combining Azure DevOps, Git, and MCP logos on a three-way gradient background.
- **Updated Azure DevOps logo**: Replaced the old cube/boards glyph with the official infinity-loop mark in both the marketplace icon and the sidebar/tree-view icon.
- **Hide completed work items**: New setting `adoext.workItemHideStates` (defaults to `["Done"]`) and toggle command `adoext.toggleHideDoneWorkItems` to show/hide work items by state.
- **Work item type icons**: Fetch type-specific icons from Azure DevOps metadata (including custom process icons) with scoped cache and bundled SVG fallback. Applies consistently across Work Items, Backlog, Sprint, and Board views. Controlled by `adoext.useRemoteWorkItemIcons`.
- **Bot PR thread differentiation**: Visually distinguish bot/service comments in the PR tree and details views with a "Tool" label and `hubot` icon.
- **Resolved-thread toggle**: New command `adoext.toggleResolvedPullRequestThreads` and setting `adoext.showResolvedPullRequestThreads` to show/hide resolved PR comment threads.
- **Hide system PR threads**: New setting `adoext.hideSystemPullRequestThreads` (default `true`) to auto-hide system-generated threads (policy status updates, ref updates, vote notifications) that Azure DevOps also hides in its web UI.
- **Assignee-scoped planning filter**: New setting `adoext.planningAssignedFilter` (`all` or `mine`) to filter Backlog, Sprint, and Board views by assigned user.

### Fixed

- Work item state hiding (`adoext.workItemHideStates`) now applies to Backlog, Sprint, and Board views in addition to the Work Items tree.

## 1.4.3 — 2025-05-07

### Fixed

- Fix "not a registered configuration" error when writing `pullRequestSortOrder`, `workItemFilterRegex`, `workItemSortOrder`, `backlogFilterRegex`, `backlogSortOrder`, and `pullRequestFilterRegex` to User Settings.
- Fix UI flickering caused by `onDidChangeSessions` re-entrancy loop (token refresh triggering recursive session-change events).
- Fix output panel dropdown closing prematurely due to rapid cascading tree-view refreshes; configuration change handler is now debounced (300 ms).

## 1.4.2

- **Host bundling**: Bundled the extension host entrypoint into a single runtime artifact with esbuild while preserving VS Code API externals.
- **Lean runtime package**: Switched VSIX packaging to ship bundled outputs only, removing `node_modules` from the published extension package.
- **Package size reduction**: Reduced the packaged extension footprint significantly by keeping only required runtime assets.

## 1.4.1

- **Packaging optimization**: Reduced VSIX size and file count by tightening `.vscodeignore` rules to exclude source/tooling files and dev-only dependency content from the published extension package.
- **Marketplace follow-up**: Published as a patch release because Marketplace package versions are immutable and cannot be overwritten in place.

## 1.4.0

- **Modernized webviews**: Rebuilt the PR details, work item details, backlog, board, sprint, and build summary panels on bundled Lit components. The extension host now focuses on loading Azure DevOps data and handling commands, while the webviews own rendering, responsive layout, and local interaction state.
- **Shared webview foundation**: Added reusable webview document/CSP helpers, typed view models, typed message contracts, and a browser-side rich text renderer. This reduces large inline HTML templates in the extension host and makes future panel work easier to evolve consistently.

## 1.3.1

- **Auth reliability**: The extension now automatically picks up token refreshes and session changes without requiring a window reload. The MCP server is also re-provisioned with a fresh token when the Microsoft authentication session changes.

## 1.3.0

- **Performance fix**: Limited pull request list to 100 items per scope to prevent UI freezing with large PR backlogs.
- **Pull request filtering**: Added regex-based filtering for PRs; run `ADOExt: Filter Pull Requests` to filter by PR ID or title.
- **Pull request sorting**: Added sort options for PRs: sort by Title (A-Z) or Date (Newest first) via `ADOExt: Sort Pull Requests` command.
- **Backlog/Sprint filtering & sorting**: Added filter (regex) and sort (Name/Date) controls to the Backlog and Sprint planning views in the webview panel.
- All filter and sort preferences persist in VS Code settings across sessions.

## 1.2.0

- Added regex-based filtering for work items: run `ADOExt: Filter Work Items` to filter by work item ID or title.
- Added sorting options for work items: sort by Name (A-Z) or Date (Newest first) via `ADOExt: Sort Work Items` command.
- Filter and sort preferences persist in VS Code settings across sessions.

## 1.1.1

- Fixed image loading in work item descriptions by widening CSP to allow Azure DevOps image sources and rewriting relative image paths to fully qualified URLs.

## 1.1.0

- Fixed pull request branch checkout in multi-repository workspaces by matching the PR against Azure DevOps remotes instead of guessing from folder names.
- Fixed checked-out pull request comment threads so they attach to the correct workspace repository and show inline in the affected files.
