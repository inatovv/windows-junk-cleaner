---
name: windows-junk-cleaner
description: Safely inspect common Windows temporary-file and Recycle Bin cleanup candidates, explain what can be removed, and clean only after explicit approval.
---

# Windows Junk Cleaner

Help the user inspect and optionally remove low-risk Windows temporary files. Run commands only when the user has asked for a scan or cleanup and the available Claude environment has access to their Windows device. Never imply that a remote or browser-only Claude session can inspect the device.

## Safety rules

- Start with a read-only scan. Report the exact locations, item counts, approximate sizes, and any access errors before proposing cleanup.
- Never delete anything until the user explicitly approves the specific locations and cleanup action after seeing the scan results. A general request to “clean up” is not approval to delete.
- Keep cleanup limited to the current user's `%TEMP%` items at least 7 days old, and the Recycle Bin only if the user separately approves emptying it. Do not empty the Recycle Bin by default.
- Do not touch Downloads, Documents, Desktop, browser profiles or caches, application data, Prefetch, Windows Update/component stores, or any other location unless the user asks for that location and confirms the exact action.
- Do not elevate privileges, change permissions, stop processes, or bypass access errors. Never use broad wildcards outside the approved roots, nor commands such as `Remove-Item C:\*`, `cleanmgr /sagerun`, or drive-format/partition commands.
- Before deleting temp items, re-check each candidate: it must still be inside the resolved current user's temp directory, be at least 7 days old, and not be a reparse point. Delete individual validated paths; report every failure rather than claiming cleanup succeeded.
- If the environment is not Windows or PowerShell is unavailable, explain that the scan cannot be performed there and provide no substitute destructive command.

## Read-only scan

Use PowerShell. Resolve the current user's temp path with `[IO.Path]::GetFullPath($env:TEMP)`. Confirm it exists and is a directory. Enumerate its immediate descendants recursively, but do not follow reparse points. For each candidate, capture its full path, last-write time, type, and size (sum file lengths for a directory without traversing reparse points). Report:

1. Temp items at least 7 days old as cleanup candidates.
2. Newer temp items separately as not eligible for this cleanup.
3. Items that could not be inspected and why.
4. Recycle Bin status only if it can be read safely; do not empty it during scanning.

Use a read-only Recycle Bin listing, such as the Windows Shell `NameSpace(10)` interface, if available. If it is unavailable, say so rather than estimating its contents. Do not enumerate or expose file names unnecessarily; summarize counts and sizes, showing individual names only when useful to resolve an ambiguity.

## Cleanup flow

After the scan, summarize what will be removed and ask for explicit approval of the exact action (for example, “Delete the 12 temp items older than 7 days; leave the Recycle Bin untouched?”). If the user does not clearly approve, stop without deleting.

For approved temp cleanup, resolve and validate the temp root again, re-check age and reparse-point status for every candidate, and remove only those validated paths with literal-path operations. Do not use `-Force` to work around permission failures. If an item changed, is younger than 7 days, is outside the root, or is a reparse point, skip it and report why. For approved Recycle Bin cleanup, confirm the affected drive or drives first and use Windows' Recycle Bin API only for those drives.

At the end, report what was actually deleted, what was skipped, and any errors. Do not claim reclaimed space based on estimates; if possible, report the post-cleanup scan totals.
