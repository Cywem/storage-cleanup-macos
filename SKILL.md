---
name: storage-cleanup-macos
description: Use when the user wants a complete macOS storage audit or safe storage cleanup on their Mac, especially for low disk space, large folders/files, caches, browser data, developer artifacts, old downloads, duplicate files, large apps, or "clean up my storage" requests. Audit first, show exact paths and estimated reclaim, never delete personal files, projects, source repos, databases, or system folders without explicit confirmation.
---

# macOS Storage Cleanup

## When to use
- User asks to clean up Mac storage, free disk space, or audit what is using space.
- User wants a conservative cleanup focused on caches, temp files, browser data, developer artifacts, stale app data, old downloads, or duplicate files.
- User wants "show me before deleting" behavior.

## Safety rules
- Never delete anything on the first pass. Audit first.
- Never delete personal documents, photos, videos, source code, git repos, databases, projects, or system folders unless the user explicitly approves that exact target.
- Treat browser profiles, app support data, local models, VM bundles, `node_modules`, and editor workspace state as review items unless the user explicitly approves them.
- For every deletion batch, show exact paths and reclaimed-space estimates first.
- After deletion, recalculate free space and report before vs after.

## Audit workflow
1. Check current free space with `df -h /`.
2. Measure top user-space folders with `du`, prioritizing:
   - `~/Library/Application Support`
   - `~/Library/Caches`
   - `~/Library/Containers`
   - `~/Downloads`
   - `~/Desktop`
   - `~/.codex`
   - `~/.npm`
   - `~/.cache`
   - `~/.pnpm-store`
   - `~/.nvm`
   - VS Code, Cursor, Chrome, Arc, Edge, Safari, Discord, OperaGX, Docker, Xcode, CoreSimulator
3. Find large files:
   - default thresholds: files `>1GB`, directories `>5GB`
   - for deeper audit: files `>500MB` and old/stale files `6+ months`
4. Review applications:
   - size
   - last used if available via `mdls`
   - update/install proxy via `stat`
5. Check duplicate files conservatively:
   - prioritize Downloads/Desktop/Documents
   - group by size first, then hash
   - only propose removing exact duplicates
6. Review developer resources:
   - `node_modules`
   - `.next`, `dist`, `build`
   - `.venv`
   - npm cache
   - pnpm store
   - nvm versions
   - Docker images/volumes if Docker is available
   - Xcode caches and simulators
7. Review browser/app caches separately from full profiles.

## Preferred commands
- Use `du -sh`, `du -xhd 1`, `find`, `stat`, `mdls`, `df -h`, `tmutil listlocalsnapshots /`, `docker system df`.
- Prefer narrow targeted scans over whole-disk recursive scans when speed matters.
- Use Python only when it materially improves grouping or duplicate detection.

## How to categorize findings

### Safe to Delete
- Rebuildable caches
- Temporary files
- Logs
- Browser cache/model folders
- Xcode documentation cache
- Old Live Share temp workspace state
- Exact duplicate files when one kept copy is named clearly

### Probably Safe
- Old Codex sessions/logs
- `.next` build folders
- Old `.venv` in archived projects
- Old stale VS Code `workspaceStorage` entries whose target no longer exists

### Review Manually
- `node_modules`
- Browser profiles
- App support folders with mixed user data
- Local models like GPT4All
- Claude VM bundles
- Large downloads, media, archives, installers
- Apps that appear unused

### Do Not Delete
- User documents and photos
- Active projects and repos
- Databases
- macOS system folders
- Any target the user has not approved when approval is required

## Deletion workflow
1. Present findings in descending size order.
2. Group into:
   - Safe to Delete
   - Probably Safe
   - Review Manually
   - Do Not Delete
3. Ask for confirmation before deleting anything.
4. Delete only the exact approved paths.
5. If a folder contains both cache and real user data, delete only the approved subfolders.
6. If macOS blocks a protected cache path with `Operation not permitted`, leave it alone and report it.
7. After deletion:
   - rerun `df -h /`
   - remeasure affected directories
   - report total recovered space

## Output format
- Include:
  - current free space
  - top largest directories
  - top largest files
  - large apps with usage signal
  - stale large files
  - duplicate file groups
  - developer resources
  - browser/app cache findings
  - estimated recoverable space
- Keep exact paths visible for any proposed deletion.
- If the user approves a subset, restate only that subset before deleting.

## Good defaults
- Conservative by default.
- Prefer reclaiming cache/build/log/runtime artifacts before touching apps or project dependencies.
- If the user asks for a "deep cleanup", still keep approval gating for anything beyond obvious caches and temp data.
