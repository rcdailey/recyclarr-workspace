# Recyclarr Workspace

Multi-repository workspace for Recyclarr and its supporting resources.

## Repository Boundaries

- Use local file and Git tools to inspect these clones. MUST NOT substitute GitHub or web research
  for local repository exploration.
- Before inspecting a repository other than `wiki/`, run `git branch --show-current` in it. If the
  task names or implies another branch, stop and notify the user.
- Before a task first reads or edits `wiki/`, choose its branch with `wiki/AGENTS.md` branch rules.
  When `git status --short` shows no changes, check that branch out if needed and run
  `git pull --rebase` without asking. CI force-rebases `next` onto `master`, so local and remote
  routinely diverge; the rebase reconciles them. Stop and report only uncommitted changes the
  current task did not make, or a rebase conflict.
- Follow each repository's own `AGENTS.md` for work in that repository.
- Treat `guides/` as a read-only upstream reference, except to sync it: before a task first
  delegates to `trash-guides`, run `git pull --ff-only` in `guides/` without asking when it is on
  `master` and `git status --short` is empty. When the sync is skipped or fails, continue and tell
  the user the lookup used an unsynced clone.
- Each `recyclarr.*/` worktree has branch-local instructions. MUST NOT reconcile its `AGENTS.md`
  with another worktree's copy.
- Repositories owned by the `recyclarr` organization or the `rcdailey` user, except forks, take no
  pull requests from the user. Small changes commit directly to the default branch in the main
  checkout; larger changes use a worktree branch merged with `wt merge`. Pull requests come only from
  outside contributors and Renovate, so design CI and review steps to run on pushes to the default
  branch, not only on pull requests. Forks follow the upstream pull request process.

## Repository Map

- `recyclarr/` and `recyclarr.*/`: .NET application (main checkout and feature worktrees)
- `wiki/`: Docusaurus documentation site
- `config-templates/`: runtime YAML configuration templates
- `guides/`: upstream TRaSH Guides resources
- `homebrew/`: macOS distribution tap
- `dev-configs/`: private development configuration

When adding or removing a component, update its clone and `<component>.*/` worktree rules in both
root ignore files, plus both `files.exclude` brace lists in `.vscode/settings.json`. `.gitignore`
keeps Git from committing clones as embedded repositories; matching `!` rules in `.ignore`
re-include them for OpenCode file search and path completion; `files.exclude` hides them under
VS Code's root folder, which would otherwise duplicate the workspace folders.

## Public Documentation

- For every Recyclarr task, decide whether `wiki/` must change (user-visible behavior, config, CLI,
  environment, defaults, upgrade steps). Include needed changes in the plan or the work, and
  delegate wiki edits to the `wiki` agent.
- When work changes the wiki, the `acceptance` task's Context names the wiki path and branch. Send
  wiki findings back to the `wiki` session that made the change.

## Private Documentation

Maintainer-only Recyclarr knowledge (user feedback, release procedures, notes that must stay out of
public repositories) lives in Outline. Load the `private-docs` skill before saving or recalling it;
search it when user feedback or maintainer history could inform the task.

## Local Runtime Configuration

When running Recyclarr locally, resolve `RECYCLARR_CONFIG_DIR` by running
`mise set RECYCLARR_CONFIG_DIR` from that Recyclarr worktree. MUST NOT guess the path or store
development configuration inside the worktree. Maintainer-only mise values live in the workspace
root `mise.local.toml`, which every worktree inherits.
