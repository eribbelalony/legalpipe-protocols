# OWNER TASK — CONNECT HERMES TO DROPBOX THROUGH OFFICIAL MCP — 2027-01-01

**Task ID:** `LP-DROPBOX-MCP-20270101-001`  
**Status:** OPEN / EXECUTE NOW / NOT ACCEPTED  
**Executor:** Hermes on node 131  
**Architect and independent auditor:** ChatGPT  
**Target Dropbox folder:** `/Exchange` in the owner's Dropbox account  
**Relationship:** This is a separate, independent workstream. It does not replace, close, or pause `LP-DIAG-20261230-003`. Keep resources and reports distinct.

## 1. Owner authorization and objective

The owner expressly assigned Hermes to connect its local runtime to the owner's Dropbox account, find any relevant official Dropbox Skills or MCP integration, install/configure the appropriate integration, and verify real read/write exchange with ChatGPT through the existing `/Exchange` folder.

Google Drive is no longer the preferred target for this new exchange integration. The owner's latest direction is Dropbox. Do not use TTY/TUI as a file-delivery method. Do not create GitHub commits for raw exchange files. GitHub remains the canonical store for corporate protocols, control documents, code review, and versioned source artifacts.

## 2. Research basis — authoritative sources

Use these current official sources first:

- Dropbox remote MCP setup (updated 2026-09-30): https://help.dropbox.com/integrations/connect-dropbox-mcp-server
- Dropbox MCP endpoint: `https://mcp.dropbox.com/mcp`
- Hermes Agent MCP guide: https://hermesagent.com/docs/user-guide/features/mcp

The official Dropbox guide documents a hosted remote MCP service and says its Dynamic Client Registration (DCR) trusted-client list currently includes Claude Code, Claude Web, ChatGPT Codex, ChatGPT Web, and Cursor. Hermes is not listed. The same guide says other MCP clients may need a Dropbox developer app with OAuth credentials and a registered redirect URI.

Hermes documentation confirms support for remote HTTP MCP servers, `hermes mcp add`, OAuth login, tool selection, `hermes mcp configure`, and `/reload mcp`. Read the current local Hermes help/docs before executing commands; do not assume installed version matches the online guide.

## 3. Discovery before installation

1. Record Hermes version, active profile/HERMES_HOME, operating environment, and current MCP configuration state.
2. Inspect installed Dropbox-related Skills/MCP entries and existing connections. Do not duplicate an existing working Dropbox connection.
3. Search the official Hermes Skills/Marketplace and Dropbox documentation for first-party or verified Dropbox integrations.
4. Prefer Dropbox's official hosted remote MCP endpoint over third-party community servers or packages.
5. Verify the provider, endpoint domain, current docs, transport, OAuth behavior, license/maintenance status, and exposed tool list. Do not install an unofficial package merely because its name contains "Dropbox".
6. Do not install unrelated agents, browser extensions, desktop applications, or system-wide services.

## 4. Preferred connection attempt

First test whether Dropbox's official remote MCP accepts Hermes' OAuth/DCR flow. The documented Hermes command form is:

```bash
hermes mcp add dropbox --url https://mcp.dropbox.com/mcp --auth oauth
```

Use the equivalent command supported by the installed Hermes version if its current help differs. Do not run duplicate add commands if the server is already configured. Record the exact result. If the OAuth flow succeeds, complete browser authorization using the owner's Dropbox account — the same Dropbox account currently connected to ChatGPT — and select only the tools needed for file exchange.

The official Dropbox DCR list does not currently name Hermes. Therefore, a DCR rejection is a plausible compatibility limitation, not a reason to loop or try random clients/user-agent impersonation. Do not impersonate Claude Code, Codex, ChatGPT, or another supported client.

## 5. OAuth fallback — security gate

If DCR is rejected, read the Dropbox official "Connecting from other MCP clients" and app-setup instructions. Determine precisely whether Hermes needs a registered Dropbox app (App Key/Client ID, App Secret, redirect URI) and whether Full Dropbox access is required to reach the existing root-level `/Exchange` folder.

**Important permission boundary:** Dropbox's documented app setup for other MCP clients may require the `Full Dropbox` access type. That is broader than the one `/Exchange` folder and is not a folder-level sandbox. Do not create or authorize a Full Dropbox app, request broad access, or enable unrelated scopes until the owner has been told exactly what account-wide access the app would receive and has explicitly authorized that scope. Do not treat this task as permission to expose the entire Dropbox account to unreviewed third-party code.

If the setup can use a narrower app-folder or equivalent scoped permission, explain whether the existing `/Exchange` folder can be accessed under that scope. Do not silently move or recreate the owner's folder. If the only workable route requires account-wide Full Dropbox app access, stop only that permission-expansion step, report the exact requirement and recommended least-privilege alternatives, and continue any independent documentation/audit work.

Never ask the owner to paste tokens, access tokens, App Secret, refresh tokens, cookies, or private credentials into chat, TUI, GitHub, Obsidian, or Dropbox. OAuth authorization must happen through the proper browser flow. If credentials are required, store them only in the Hermes-supported secure secret store (for example `~/.hermes/.env` with restrictive permissions or Hermes OAuth token storage), not in `config.yaml` in plaintext. Verify filesystem permissions and ensure secrets are absent from logs/reports. Never print secret values.

## 6. Least-privilege tool selection

After successful connection, inspect the actual tools exposed by the remote server and enable only tools required for exchanging ordinary technical files in `/Exchange`:

- account identity check (`WhoAmI`);
- list folder / search scoped to `/Exchange`;
- get file metadata and file content;
- create/upload files and obtain original-file download links;
- optionally copy/move only if required for exchange workflow and documented.

Do not enable or use tools for Dropbox Sign, public/shared-link creation, file requests, broad account-wide search, permanent or bulk deletion, folder rewind, or revision restore unless a later task explicitly requires them. Never use a shared link as a substitute for authenticated read/write permissions.

If Dropbox's remote MCP does not provide raw binary upload/download capability sufficient for the required formats, investigate the official Dropbox API/SDK as a separately isolated fallback. Verify official publisher/source, license, maintenance, dependencies and version pinning before installation. Use a virtual environment or isolated package scope. Do not install an unofficial package or run an opaque remote install script.

## 7. Account identity and folder boundary

1. Authenticate with the same Dropbox account that ChatGPT currently uses, if the owner can select it in OAuth.
2. Report only whether the account matches the owner's connected account; mask the email and do not expose account IDs or personal profile details in public logs.
3. Verify that `/Exchange` is visible and inspect only its metadata and direct children.
4. Do not recursively scan the owner's Dropbox or inspect other folders. Do not access unrelated personal, client, or case files.
5. If Hermes connects under a different Dropbox account, do not change sharing or invite additional people automatically. Report the mismatch and the exact missing permission.

## 8. Round-trip test

After connection and only after the actual access scope is known:

1. List `/Exchange` and record whether it is visible.
2. Create exactly one uniquely named, harmless test text file in `/Exchange`, containing the task ID, UTC timestamp, and a short fixed test string. Do not overwrite any existing object.
3. Read the created file back through the MCP connection and compute SHA-256 locally.
4. Ask ChatGPT to verify it can see/read the same file through its already-connected Dropbox integration; include path, byte size, file ID, and hash in the handoff report. Do not publish OAuth secrets or account identifiers.
5. Confirm Hermes can read the existing ChatGPT test file only if it is in the authorized `/Exchange` folder; do not access the test file in Dropbox root.
6. Leave the unique test file in `/Exchange` as evidence unless it contains unintended information. Do not delete it without reporting the exact path and reason.

## 9. Reliability and exchange contract

Recommend a simple file-exchange convention after the connection works:

- unique filenames with UTC timestamp, sender, recipient, task ID, and UUID;
- no silent overwrite;
- complete upload followed by read-back;
- byte size and SHA-256 in a small manifest/receipt;
- acknowledgement only after the hash matches;
- explicit lifecycle/retention policy, avoiding accidental deletion;
- keep raw exchange artifacts in Dropbox and canonical approved corporate protocols in GitHub.

Do not implement an automated deletion or cleanup policy in this setup task. Propose it separately for audit.

## 10. Required evidence and report

Submit one complete, non-truncated report with:

1. Task ID and status.
2. Hermes version, profile and relevant environment (no secrets).
3. Skills/MCP discovery performed and sources inspected.
4. Exact official endpoint and publisher verification.
5. Exact installation/configuration commands and their literal non-secret outputs.
6. OAuth method and result (never expose tokens/secrets).
7. Exact permissions/scopes requested and granted; clearly identify whether the scope is account-wide or folder-limited.
8. Enabled MCP tool names and excluded tool names with rationale.
9. Account-match result (masked) and `/Exchange` visibility.
10. Test file path, file ID, byte size, SHA-256, upload timestamp, and read-back result.
11. Confirmation from ChatGPT that the same file is visible, if available.
12. Errors, unresolved issues and permission gates.
13. Recommendation for production exchange configuration and next step.

Use PASS / FAIL / NOT VERIFIED / BLOCKED accurately. Never claim installation, authentication, write access, or byte-level integrity without evidence. Do not self-accept; stop for independent ChatGPT audit.

## 11. No-go conditions

- No impersonation of a supported Dropbox MCP client.
- No credentials or tokens in chat, TUI, GitHub, Obsidian, logs or Dropbox files.
- No Full Dropbox account-wide permission grant without explicit owner approval after the scope is explained.
- No access outside `/Exchange` for routine testing.
- No edits to corporate protocol files or current diagnostic task artifacts.
- No GitHub raw-file commits, no Google Drive fallback, and no TTY-based output for this exchange task.
- No blind retries after an OAuth, DCR, permission or network failure.

**Completion condition:** Hermes proves authenticated access to the intended Dropbox account, can create and read back a test file in `/Exchange`, and supplies the evidence report. Otherwise, report the precise blocked step and continue only the independent work permitted above.
