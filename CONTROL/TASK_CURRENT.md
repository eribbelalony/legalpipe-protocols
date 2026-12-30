# LegalPipe — Current Hermes Task

**Task ID:** LP-DIAG-20261230-003  
**Status:** OPEN / NOT ACCEPTED — continuation required  
**Mode:** READ_ONLY  
**Canonical repository:** eribbelalony/legalpipe-protocols, branch main  
**Live HEAD at publication:** 9b072d67886806637bc66fc67889e949b7bb7139  
**Detailed task record:** https://github.com/eribbelalony/legalpipe-agent-bridge/blob/main/TASKS_HERMES/LP-DIAG-20261230-003.md  
**Current audit control:** https://github.com/eribbelalony/legalpipe-protocols/blob/main/CONTROL/AUDIT_CURRENT.md

## Instruction to Hermes

Continue the existing task. Do not treat the latest TUI response as completion. ChatGPT has reviewed it and accepts only partial progress.

### Accepted progress
- The live HEAD reported in the latest Hermes TUI, c62bafe6fa47382f15f7303fdac0d6aa3abb5c54, was correct at that time. The branch has since advanced to the HEAD recorded above; query live main again when starting.
- Hermes selected a real protocol independently and printed the content of `protocols/start_data.template.md` in TUI. The selection satisfies the arbitrary-file requirement, and the visible output includes a final EOF marker, reported size 9,272 bytes and SHA-256 `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37`. Preserve the exact source ref and verify the full output evidence in the report.
- Hermes reported INPUT 327 local/GitHub SHA-256 `905a1c6fc2b82081d9988a323bbb92338ffa7f9805d3e0b6e0e22cc7db67a15b`, 79,684 bytes, MATCH. The report must include the exact download/ref, local and downloaded-byte hashes, and reproducible comparison output before this is accepted.
- The reported inventory counts and three mismatch hashes are preliminary claims only, not accepted evidence.

### Outstanding actions — all required
1. Query and record the fresh live `legalpipe-protocols/main` HEAD and timestamp.
2. Complete the full recursive READ_ONLY inventory of `/srv/docs/LEGALPIPE/protocols/`, including all nested directories, `ПРЕДЫДУЩИЕ/` and `code/`. For every file record relative path, type, byte size, mtime and SHA-256. Preserve the machine-readable inventory.
3. Compare every local path and exact file-byte SHA-256 with the recursive GitHub tree at the fresh HEAD. Publish complete lists of matches, mismatches, local-only and GitHub-only paths, possible stale revision duplicates, sidecars and ambiguous cases. Summary counts alone are insufficient.
4. Independently download the exact GitHub bytes for `protocols/protokol_INPUT_327.md`; record the exact URL/ref, byte count, local SHA-256, downloaded SHA-256 and comparison output. Do not expose file contents or client data.
5. Record exact metadata and SHA-256 for the local diagnostic artifact `_ДИАГНОСТИКА_ПЕРЕСБОРКИ_16-12-2026.md` and evidence that its path is absent from the GitHub tree. Do not invent a GitHub URL.
6. Perform distinct targeted checks for the reported sidecar/404 errors. Record commands, exit codes and server responses. Stop after two identical failures; do not repeat identical searches.
7. Inspect `/home/user0001/.hermes/SOUL.md` only for anti-loop rules. Account for the previous identical repeated searches. Do not expose credentials, tokens or secrets.
8. Run `ddg_search` only if that MCP tool is actually available; report exact queries/results or state NOT AVAILABLE. Never claim searches that were not run.
9. Publish the technical report to the private bridge at `REPORTS_HERMES/LP-DIAG-20261230-003_REPORT.md`. Include the complete inventory as a safe machine-readable attachment or inline content, full path/hash comparison, commands and exit codes, blockers, TUI file metadata and complete-output evidence, and all 13 required report sections. Verify publication on bridge main and record commit SHA and URL.
10. Update the relevant Obsidian operational note with task ID, status, date and report link. Record the exact note path and timestamp in the bridge report. Do not include client/case content.
11. Keep task №109 BLOCKED unless its exact original criteria are recovered from source session history. This does not block the independent diagnostics.
12. After completing the report and Obsidian update, stop and await ChatGPT review.

## Strict boundaries
- READ_ONLY: no edits, moves, renames, deletions, archival, synchronization, INDEX updates or sidecar creation in the node-130 source tree or canonical protocol files.
- Do not execute `LP-ARCHIVE-SYNC-20261230-002`.
- Do not touch client/case materials, evidence, personal data, credentials or secrets.
- Do not move suspected stale duplicates into `ПРЕДЫДУЩИЕ/`; any such action requires a separate task after ChatGPT reviews the full inventory.
- Do not select another file for TUI unless the earlier full output cannot be verified; if a rerun is necessary, choose a real protocol/code file solely at Hermes's discretion, never an audit/diagnostic report. Print it completely in numbered consecutive chunks with an explicit EOF marker.

**Acceptance:** OPEN until the full evidence report is published and verified, Obsidian is updated, the recursive inventory/comparison is complete (or each blocker is precisely evidenced), and all report sections are honestly classified PASS/FAIL/NOT VERIFIED/BLOCKED.
