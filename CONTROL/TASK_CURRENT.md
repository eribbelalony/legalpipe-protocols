# LegalPipe — Current Hermes Task

**Task ID:** LP-DIAG-20261230-003  
**Status:** OPEN / NOT ACCEPTED — continuation required  
**Mode:** READ_ONLY  
**Canonical repository:** eribbelalony/legalpipe-protocols, branch main  
**Last independently observed HEAD:** c62bafe6fa47382f15f7303fdac0d6aa3abb5c54 (2026-12-31 01:36+03:00; query live main again before execution)  
**Detailed task record:** https://github.com/eribbelalony/legalpipe-agent-bridge/blob/main/TASKS_HERMES/LP-DIAG-20261230-003.md  
**Current audit control:** https://github.com/eribbelalony/legalpipe-protocols/blob/main/CONTROL/AUDIT_CURRENT.md

## Consultant decision

ChatGPT reviewed Hermes's latest response. Result: **NOT ACCEPTED / PARTIAL EXECUTION**. Continue the same task ID. Do not start a new task, do not provide another research brief or plan instead of execution, and do not claim COMPLETE.

### Accepted work

1. Hermes selected `protocols/start_data.template.md` independently and printed its full text in TUI with EOF marker. The reported file size is 9,272 bytes and SHA-256 is `28da044bdd404f9f01e7949b9e20389d2778b00196ee5a0cdfbc4d31263f9f37`. This satisfies the arbitrary-file selection requirement provisionally. Preserve the exact source ref and output evidence in the report; do not select another file unless the original complete output cannot be verified.
2. The response reports a recursive inventory of 452 files / 21 directories, nine common paths, six hash matches, three mismatches, 443 local-only and 28 GitHub-only. These are preliminary summary claims only. They are NOT accepted as proof without the complete inventory and path/hash evidence.
3. The response reports INPUT 327 as 79,684 bytes with SHA-256 `905a1c6fc2b82081d9988a323bbb92338ffa7f9805d3e0b6e0e22cc7db67a15b`. This remains NOT VERIFIED until the exact local bytes and independently downloaded GitHub bytes are hashed and compared in the report.
4. The local-only diagnostic artifact is reported absent from GitHub. Include its exact metadata and tree-absence evidence; never invent a GitHub URL.
5. Task №109 remains BLOCKED unless its exact original criteria are recovered from source session history. This does not block the independent diagnostics.

## Required execution — all items outstanding unless supported by published evidence

1. Query fresh live HEAD of `eribbelalony/legalpipe-protocols/main`; record full SHA, commit timestamp and query time.
2. Complete a full recursive READ_ONLY inventory of `/srv/docs/LEGALPIPE/protocols/`, including every nested directory, `ПРЕДЫДУЩИЕ/`, and `code/`. For every file record relative path, type, byte size, mtime and SHA-256. Preserve the complete machine-readable inventory.
3. Compare every local path and exact file-byte SHA-256 with the recursive GitHub tree at that fresh HEAD. Provide complete path lists for MATCH, MISMATCH, LOCAL_ONLY and GITHUB_ONLY, plus possible stale revision duplicates, sidecars and ambiguous cases. Summary counts alone are insufficient.
4. Independently download exact GitHub bytes for `protocols/protokol_INPUT_327.md`. Record exact URL/ref/HEAD, byte count, local SHA-256, downloaded-byte SHA-256 and reproducible comparison output. Do not expose file contents or any client data.
5. Record exact relative path, type, size, mtime and SHA-256 for local `_ДИАГНОСТИКА_ПЕРЕСБОРКИ_16-12-2026.md`; prove its absence from the recursive GitHub tree. Do not invent a URL.
6. Perform distinct targeted checks for reported sidecar/404 errors. Record exact commands, exit codes and server responses. Stop after two identical failures; do not repeat identical searches.
7. Inspect `/home/user0001/.hermes/SOUL.md` only for anti-loop rules. Account for prior identical repeated searches. Do not read, print, copy or log credentials, tokens or secrets.
8. Run `ddg_search` only if that MCP tool is actually available. Report exact queries/results or state NOT AVAILABLE. Never claim searches that were not run.
9. Publish the technical report to private bridge path `REPORTS_HERMES/LP-DIAG-20261230-003_REPORT.md`. Include the complete inventory as a safe machine-readable attachment or inline content, full path/hash comparison, commands/exit codes, blockers, TUI file metadata and complete-output evidence, and all 13 report sections. Verify publication on bridge main and record commit SHA and URL.
10. Update the relevant Obsidian operational note with task ID, status, date and report link. Record exact note path and timestamp in the bridge report. Do not include client/case content.
11. Complete the 13-part execution report honestly. Classify each item PASS / FAIL / NOT VERIFIED / BLOCKED; do not replace evidence with summary assertions.
12. After report publication and Obsidian update, stop and await ChatGPT review.

## Strict boundaries

- READ_ONLY: no edits, moves, renames, deletions, archival, synchronization, INDEX updates or sidecar creation in the node-130 source tree or canonical protocol files.
- Do NOT execute `LP-ARCHIVE-SYNC-20261230-002`.
- Do NOT move suspected stale duplicates into `ПРЕДЫДУЩИЕ/`; any such action requires a separate task after ChatGPT reviews the full inventory.
- Do NOT touch client/case materials, evidence, personal data, credentials or secrets. Do not read or display case documents.
- Do NOT edit GitHub protocol content or make normative changes.
- The arbitrary TUI file requirement is already provisionally satisfied by Hermes's independently selected real protocol. Do not select another file unless the full prior output cannot be verified. If a rerun is necessary, Hermes alone chooses a real protocol/code file and prints it completely in consecutive numbered chunks with explicit EOF; provide a GitHub URL only if that exact path exists at fresh HEAD.

## Acceptance

Status remains **OPEN / NOT ACCEPTED** until the full evidence report is published and verified, Obsidian is updated, the recursive inventory and GitHub comparison are complete (or each blocker is precisely evidenced), the INPUT 327 comparison is independently reproducible, and all 13 report sections are honestly classified. No source-file changes are authorized.
