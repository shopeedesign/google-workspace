---
name: google-workspace
description: Work with Google Docs, Sheets, Slides, and Drive using OAuth or service-account credentials to read, search, export, or update files.
---

# Google Workspace

Use this skill when the user needs to read or manipulate Google Docs, Sheets, Slides, or Drive files.

## Prerequisites

The environment needs:
- Google APIs enabled for the required service
- OAuth desktop credentials at `~/.config/google/client_secret.json` or a service account key
- A token such as `~/.config/google/oauth_token.json`
- Python packages:
  `google-api-python-client`, `google-auth`, `google-auth-httplib2`, `google-auth-oauthlib`

## Preferred Approach

If a maintained helper script already exists locally, use it.
If not, create a small one-off Python helper for the exact task instead of assuming `~/.claude/...` scripts exist.

## Common Tasks

- Read a Google Doc by document ID
- Read a sheet range or inspect sheet metadata
- Append rows to a sheet
- Replace text in a Slides deck
- Search Drive by filename or full text
- Export a file to PDF, XLSX, or PPTX

## Workflow

1. Extract the file ID from the provided URL if necessary.
2. Confirm the service and operation.
3. Use the minimal API surface needed for the task.
4. Return the result in a user-friendly format.

## Rules

- Be explicit about required scopes and permissions.
- If access is denied, distinguish auth failure from file sharing failure.
- Do not claim helper scripts exist unless they are present on disk.
