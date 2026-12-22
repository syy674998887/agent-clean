---
name: agent-clean
description: Audit local installs of Claude Code, Claude Desktop, Cowork, OpenAI Codex, Google Antigravity (agy), Grok Build, Grok Bot and OpenCode. Find obsolete installers, runtimes, IDE extensions, plugins, caches, stale project paths, trust grants and broken integrations.
---

# Agent Clean

Start read-only. Apply the [shared checks](#shared-audit) to the requested clients and use only their sections below. Change only the items the user asks you to clean or repair.

- **Scope.** Include client files, related IDE extensions, client copies an IDE such as Xcode downloads itself, and identifiable remnants of past installs. Also look for them, item by item, in the Trash and in package manager download caches. For a single target, follow only its writers, consumers and recovery copies.
- **Optional scope.** Check browser and WebView caches that installed apps still use (clients included), separate management tools and their database backups only if requested individually or as part of a deeper audit. Otherwise give only the size of the clients' own caches, as unchecked. Cache folders no installed version uses are in scope.
- **Sessions.** Skip transcripts, session trees, message indexes and per-session outputs. For a specific dependency, check only relevant metadata on the owning client and host. Follow the [session handoff](#session-handoff) for session requests and residue.

[Claude](#claude) · [OpenAI Codex](#openai-codex) · [Google Antigravity](#google-antigravity) · [Grok](#grok) · [OpenCode](#opencode)

## Shared audit

### Find the writer

Identify the target user, profiles, running processes and services. Resolve launchers, data roots and settings for each relevant CLI, IDE, desktop app and service. Account for environment overrides. Reuse this inventory and inspect other locations only when linked to a client.

On Windows, resolve the target user's folders even under another account. Check relevant package registrations, app data, runtime selections, protocols, browser hosts and service executables.

Start with metadata. Compare large files or inspect additional stores only when the result could change a decision. Never run a discovered hook, updater or command to test a path.

Read SQLite with normal locking in read-only mode, including committed WAL changes. If opening a database would create sidecar files, use an existing consistent snapshot or limit the check to file metadata.

### Installs, plugins and storage

- **Versions.** Match executables and downloads to the product, channel, version and launcher. If the version is missing or identifies a shared runtime, check the package manifest or embedded product metadata.
- **Updates.** Compare the installed version and update result with the selected release, pending manifest and rollback history. Keep active versions and files needed for pending installs, differential updates or recovery. Age, version or identical contents alone cannot prove a copy is redundant.
- **IDE extensions.** Include hidden staging directories for agent extensions. Check registrations across profiles and launch paths. Verify an incomplete install by checking for a truncated binary or comparing files with the matching package. Offer cleanup only after installation stops and no registration or reference remains.
- **Plugins.** Match identity, marketplace, profile, enabled settings and install records. Compare process paths and start times with use markers and job restart options. Keep editable sources, plugin data and versions needed by live or blocked jobs. Offer two leftovers: plugin caches the installed version no longer uses, even with one file per conversation, and the registration and downloaded copy of a marketplace from which no client has a plugin installed or enabled. Do not offer marketplaces a client registers itself. Flag unresolved catalog checks.
- **Caches and logs.** Check the writer, locks and regeneration source. Separate rotated logs, crash files and abandoned writes from active transfers, backups, mirrors and migrations. Skip OS temp files and folder metadata. Still check persistent settings pointing into temp directories.
- **Retention.** Check which files the installed client removes automatically and when. Let the client handle eligible files during the retention period. Expiry, an old access time or a name missing from the program does not by itself prove a file is unused, because systems may not update access times and names can be assembled at run time. Look for a second sign, such as a release note, a replacement file or published source.
- **User data.** Keep credentials, instructions and skills the user wrote, input history, user downloads, project files, shell snapshots, shared attachments, user outputs and remote data outside routine cleanup. Check suspected caches for user files.

### Project paths and settings

1. Locate the source, scope and exact field, including paths used as keys. Check trust grants, project and repository mappings, saved workspaces, extra directories, hooks, MCP commands, arguments and working directories.
2. Resolve paths as the host does, including relative bases, variables, URI encoding, case, separators, drives and links. Distinguish missing paths from inaccessible, offline or remote targets. Check repository identity and worktrees before inferring a move.
3. Report conflicting permissions or integrations across aliases. Never merge keys or transfer trust. Explain how recreating a missing directory could restore access. Preserve unrelated history, counters and permissions. Avoid project-wide purges.
4. Distinguish live settings from historical mentions and recovery copies. Verify obsolete fields against the installed schema, help or migration guidance across effective user, project, managed and plugin settings.

### Report and act on selections

**Report.** In the user's language, group findings by client and host, then sort them into the groups below. Identify each option by exact path, version or key. Explain the evidence, proposed action and impact.

- **Keep.** A rule in this file protects the item, something installed or running uses it, it is a recovery copy (including the previous version kept beside the current one), the record of an install still in use names it, or an installed client will remove it by age, by count or at its next run. Give the date or trigger. For items over 1 GB, say what they are for and how the client itself can remove them.
- **Cleanup options.** Every reason to keep the item was checked and none applies. Mark space that the next update takes back as temporary. Combine options under 1 MB that only delete files into one entry per host, across clients. Give each path, or a name pattern and file count, with its reason.
- **Unverified.** Name the missing check.

List session handoffs and unchecked areas separately. Redact secrets, account IDs and conversation content.

Separate file size from estimated savings. Resolve aliases and junctions. Count data once by filesystem identity (volume and file ID on Windows), only if all hard links are selected. Removing a junction frees no target data. Mark uncertain savings unknown.

**Act.** Prefer a supported client operation that matches the selection exactly. Before each write, recheck identity, ownership, contents, dependencies, active use, locks and recovery needs. Skip changed or uncertain targets.

- **Mirrored settings.** If no precise operation exists, remove only confirmed stale local references offline. Identify the authoritative source and recovery copies. Verify that all relevant writers have stopped. Match host, account, scope and key in each copy independently. Never sync copies, fill gaps, rewrite historical backups or bypass a refusal.
- **Direct edits.** Preview the smallest change. Keep a private copy of affected values until verified. Preserve permissions, unrelated bytes and other records. Replace files atomically and update rows in a transaction only if originals still match. On failure, stop related writes and undo only changes still matching what you wrote.

**Verify.** Reopen affected stores read-only. Check parsing, exact changes and remaining references. Retest repaired integrations through a fresh read-only connection where possible. Report results, skips and partial failures. For mirrors, report disk state until the next restart, then recheck. Trace returning values before retrying.

### Session handoff

Exclude session data from cleanup options and savings. Give the client, host, minimum locator and reason. Follow local rules and the designated session manager. Keep normal deletion separate from maintenance of session residue. Honor disabled or refused operations.

Without a manager, only an explicit session request permits a supported client operation matching the exact selection, including related sessions. Otherwise report only. Never delete transcripts directly, edit private session stores or infer abandonment from a missing path.

## Claude

- Resolve `CLAUDE_CONFIG_DIR` per host. Compare `projects` and `githubRepoPaths` in the user config (default `~/.claude.json`). Project records can mix trust, MCP choices and history.
- Check `.mcp.json`, project settings, `permissions.additionalDirectories`, `statusLine.command` and hooks. Trace external MCP files, plugin servers and cloud connectors to their source.
- Compare `installed_plugins.json` and `known_marketplaces.json` with install paths, `.in_use` and `.orphaned_at`. For possible job dependencies, check `cwd` and `respawnFlags` in relevant `jobs/*/state.json` files.
- Separate standalone version locks, desktop-hosted Code, IDE installs and Cowork runtimes. Protect VM images, writable disks, shared memory, edit history and statistics. Use `cliSessionId` only to resolve a specific Desktop dependency.

[Configuration scopes](https://code.claude.com/docs/en/settings) · [Application storage](https://code.claude.com/docs/en/claude-directory)

## OpenAI Codex

- Resolve Codex home, SQLite location and profiles. Compare `current`, `releases`, update markers and `selection-history` separately for CLI and app-server. Check Desktop runtime selection and bundled or remote plugin marketplaces.
- Check `config.toml` trust entries, MCP `command`, `args` and `cwd`, path lists and notifications. Match hook approvals to the source, event, matcher, handler and accepted hash, including selector indices.
- Compare Desktop `local-projects` and `rootPaths`, `electron-saved-workspace-roots`, `active-workspace-roots` and `sidebar-collapsed-groups` across SQLite, JSON and recovery copies. Resolve server `projects` and `project_roots` via the host's legacy ID mapping.
- Only remove a selected local project entry if all its roots are selected and stale, the other fields only identify the project and it maps to no live project. Preserve order and ID mappings. Clear an active selection only on request and when an empty value is valid. Never pick a replacement.
- Leave per-thread project assignments, permissions, writable roots, workspace hints and output pointers to the session manager. Protect sync cursors and shared history.

[Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference) · [Hook sources and trust](https://learn.chatgpt.com/docs/hooks)

## Google Antigravity

Check `agy` and Desktop updates and rollback copies separately. Trace shared skills, plugins and MCP declarations to their consumers. Decode `projectResources.resources[].gitFolder.folderUri`. For a missing path in `cache/last_conversations.json`, check only the referenced conversation on its host. Leave the mapping and `brain/` artifacts to session review.

[Customization discovery](https://antigravity.google/docs/customization-discovery/)

## Grok

- **Build.** Check `grok` launchers, selected and downloaded binaries, config roots, sandbox profiles and the paths in `trusted_folders.toml`. Trace shared skills, plugins and MCP settings to their source. Protect session worktrees and rewind data.
- **Grok Bot.** Separate app caches and attachment staging from user downloads and results. Verify transfer and recovery status. Exclude cloud computer storage.

[Build settings](https://docs.x.ai/build/settings) · [Skills and plugins](https://docs.x.ai/build/features/skills-plugins-marketplaces) · [Grok Bot files and results](https://docs.x.ai/grok-bot/files-and-results)

## OpenCode

- Distinguish standalone CLI, bundled runtime, extracted server and update staging. Compare `opencode-cli.version` with the binary Desktop launches. Where available, `opencode debug paths` describes the calling CLI. Resolve the actual service's host, environment, channel and `OPENCODE_DB` separately.
- Resolve plugin and MCP settings in that service's user, project and managed configuration. Check saved workspaces against the same service. For missing checkouts, verify registered worktrees and relevant session references, including archives.
- Protect Git objects used for undo, shared blobs and unsent drafts. A missing checkout or failed lookup cannot establish that a snapshot or `drafts.sqlite` entry is unused.

[Services and paths](https://opencode.ai/docs/cli/) · [Configuration sources](https://opencode.ai/docs/config/) · [Provider storage](https://opencode.ai/docs/cli/providers/) · [Snapshot storage](https://opencode.ai/docs/snapshots/)
