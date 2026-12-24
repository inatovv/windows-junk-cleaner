# Windows Junk Cleaner for Claude

A cautious Claude skill that checks Windows temporary files and the Recycle Bin. It scans before cleanup and requires your explicit approval before deleting anything.

## Install in Claude Code (Windows)

Open PowerShell and run:

```powershell
git clone https://github.com/inatovv/windows-junk-cleaner.git "$env:TEMP\windows-junk-cleaner"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item "$env:TEMP\windows-junk-cleaner\.claude\skills\windows-junk-cleaner" "$env:USERPROFILE\.claude\skills\" -Recurse -Force
```

Restart Claude Code. The skill will be available in future sessions.

## Use with Claude.ai

Claude.ai does not install a skill just by opening a repository link. Download the repository ZIP using the green **Code** button, extract it, then upload the `windows-junk-cleaner` skill folder as a custom skill in Claude's Skills settings. The skill file is at `.claude/skills/windows-junk-cleaner/SKILL.md`.

## Safety and limits

The skill only targets current-user temporary files at least 7 days old, and only empties the Recycle Bin if you explicitly approve it. Claude must be running locally with Windows/PowerShell access to inspect your device; a web-only session cannot scan local files.
