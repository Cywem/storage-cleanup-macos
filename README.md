# macOS Storage Cleanup Skill

`storage-cleanup-macos` is a Codex skill for auditing and safely cleaning storage on macOS.

It is designed to:
- audit first
- show exact paths and reclaim estimates
- categorize findings by safety
- require explicit approval before deleting anything

## Is it safe to publish?

Yes, this version is safe to publish.

Why:
- no API keys
- no secrets
- no personal absolute paths baked into the skill logic
- no destructive auto-delete behavior on first run
- no repo-specific code dependencies

Important:
- the skill can delete files only after a user explicitly approves exact targets
- users should still review proposed deletions before approving them

## Folder Structure

```text
storage-cleanup-macos/
  README.md
  SKILL.md
  agents/
    openai.yaml
```

## Install

Copy this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R storage-cleanup-macos ~/.codex/skills/
```

If Codex is already open, restart it after copying.

## Usage

Invoke skill by name:

```text
$storage-cleanup-macos
```

Example prompts:

```text
Use $storage-cleanup-macos to audit my Mac storage and propose only safe deletions.
```

```text
Use $storage-cleanup-macos for a deep storage audit, but do not delete anything yet.
```

```text
Use $storage-cleanup-macos to review Chrome caches, VS Code state, and developer artifacts.
```

## What it does

The skill reviews:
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
- browser data
- developer artifacts
- large files
- duplicate files
- stale files
- large apps

It then groups findings into:
- Safe to Delete
- Probably Safe
- Review Manually
- Do Not Delete

## Safety Model

The skill is conservative by default.

It should not delete these automatically:
- personal documents
- photos
- videos
- source code
- git repositories
- databases
- active projects
- macOS system folders

It should ask for approval before deleting anything.

## Good Use Cases

- Mac storage almost full
- Need quick reclaim from caches and temp files
- Need audit of Chrome, VS Code, Discord, Docker, Xcode, or Node artifacts
- Need report before deletion

## Publishing to GitHub

Recommended options:

1. Put this folder directly in a repo, for example:

```text
skills/storage-cleanup-macos/
```

2. Or create a dedicated repo containing only this skill.

Suggested repo name:

```text
codex-skill-storage-cleanup-macos
```

## Share With Others

Receiver installs by copying folder into:

```text
~/.codex/skills/storage-cleanup-macos
```

Then they can use:

```text
$storage-cleanup-macos
```

## Notes

- This skill is macOS-focused.
- Some Apple-managed folders may return `Operation not permitted`.
- That is expected. The skill should report those paths instead of forcing deletion.
