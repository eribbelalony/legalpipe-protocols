# LegalPipe — Current Audit Control

> Stable public entry point for Qwen. Read this file on every invocation. The contents are updated in place; do not rely on an older copied version.

## Control metadata

- Document: `CONTROL/AUDIT_CURRENT.md`
- Status: `ANALYSIS_ONLY`
- Audit cycle: `LP-AUDIT-20261230-001`
- Updated: 2026-12-30
- Scope: corporate LegalPipe protocols, contracts, governance, routing, consistency, and verification.
- Canonical corporate source of truth: GitHub (target architecture approved by the owner; migration and reconciliation are not yet complete).
- Client/case materials: remain outside GitHub in the designated local storage. Never copy or publish them here.

## Current state

The first independent audit cycle has been initiated as a **strictly read-only inspection**. The executor has been instructed to inspect the current repository state, compare it with the local canonical materials, verify preliminary findings, and prepare a report. No protocol changes are authorized by this audit cycle.

The audit report is pending. Until verified findings and an explicit execution authorization are published in this document, treat all observations as analysis only.

## Instructions for Qwen

1. Read the complete current contents of this file each time this link is supplied.
2. Treat the `Status` field as the controlling authorization state.
3. When status is `ANALYSIS_ONLY` or `AWAITING_OWNER_APPROVAL`, do not formulate or pass implementation instructions as approved work. You may summarize findings and prepare a proposed task for the owner's review.
4. Only when status is explicitly `APPROVED_FOR_EXECUTION` may you convert the approved scope into a precise Hermes task. Preserve the stated boundaries and acceptance criteria. Do not broaden the scope.
5. If the file contains no approved task, tell the owner that execution is not authorized yet.
6. Do not assume that a finding, recommendation, task ID, or report by itself grants permission to modify protocols.
7. Do not request, copy, or publish client files, personal data, evidence, credentials, tokens, or secrets.

## Instructions for Hermes task preparation

When an approved task is published here, the task prepared for Hermes must:
- identify the exact approved files and scope;
- state prohibited changes and out-of-scope areas;
- define tests and objective acceptance criteria;
- require a report with changed paths, commit SHA(s), test results, and any unresolved issues;
- avoid placing client/case materials or secrets in GitHub.

Hermes must not change unrelated files or reinterpret corporate policy beyond the approved task.

## Owner authorization

**Current authorization: NONE.**

This document currently authorizes inspection and preparation of proposals only. It does not authorize implementation changes. The owner must explicitly approve an execution scope before this status is changed to `APPROVED_FOR_EXECUTION`.

## Update policy

Update this same file in place for each audit cycle. Keep the stable URL unchanged. Include the audit date, repository HEAD commit SHA, verified findings, evidence and file paths, proposed tasks, acceptance criteria, status of prior tasks, and explicit authorization state. Keep sensitive and client-specific information out of this public document.
