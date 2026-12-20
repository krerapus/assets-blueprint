---
name: init-project
description: "Prepare a project before other work. Write or refresh root ARCHITECTURE.md (how the project works) and CREDENTIALS.md (service accounts, secrets, config, risks). Use when the user says /init-project, init this project, prepare the project, or wants those two files before coding. Assessment only: no secret values, no remediation, no cloud API calls."
disable-model-invocation: true
---

# /init-project — Project prep

Run this before other work on a project. Two files, in order, at the project root:

1. `ARCHITECTURE.md` — how the project works
2. `CREDENTIALS.md` — credentials and IAM, concise enough for a developer who is not a security engineer

One project, one `CREDENTIALS.md`. The project is the repo you were asked to prepare. Do not pull inventories from other repos.

## Do not

- Print or write passwords, API keys, tokens, private keys, or connection strings. Name the credential. Describe what it is for.
- Rotate, delete, revoke, or edit secrets, IAM, source, or deploy config.
- Call cloud or cluster APIs (`gcloud`, `kubectl get secret`, Secret Manager reads). Evidence is files in the repo.
- Install dependencies.
- Change any file except `ARCHITECTURE.md` and `CREDENTIALS.md`.
- Reset these files from `/start`. They are stable project docs.

If a file already exists, read it first. Keep what is still true. Replace what the repo now contradicts. Do not overwrite blindly.

## 1. ARCHITECTURE.md

Read the repo enough to explain it: entry points, main parts, and how a request or job moves through them.

```markdown
# Architecture — [PROJECT_NAME]

## Overview

[What this project is, in a short paragraph.]

## Workflow

[How work moves through it, in prose a newcomer can follow.]

## Components

[Main parts and how they connect.]

## External systems

[Systems this project talks to. "None found in the repo" if that is the case.]
```

Add a Mermaid diagram only when the workflow is real. Skip the diagram when it would only decorate the prose. Keep extra headings that are still accurate.

## 2. CREDENTIALS.md

Scan this repo only: Kubernetes manifests, Helm, Terraform, env examples, app config, CI config, and source. Then write the report below.

### Secrets

For each secret name (Kubernetes Secret, Secret Manager reference, env var, DB or API credential, key, CI secret reference):

- Purpose from real use, not from the name alone.
- Where it is referenced, including env injection, shared libraries, and deploy manifests.
- Status: **Active** (used in code or runtime config), **Legacy** (evidence it was replaced), **Unused** (no reference in the scan scope, including indirect ones), **Unknown** (not enough evidence).
- A secret that only exists in Secret Manager is not Active by default. Do not mark Unused just because one source file has no mention.

### Service accounts and IAM

Find accounts in Kubernetes / Workload Identity, deploy and Helm config, Terraform, and app auth code. Note which component uses each account and which GCP resource it touches.

Role titles come from Google's docs, copied exactly, including `(Beta)`:

- https://docs.cloud.google.com/iam/docs/roles-permissions
- https://docs.cloud.google.com/iam/docs/choose-predefined-roles

The Permission / Role cell is that title. Not the Role ID. Not a single permission such as `pubsub.topics.publish`. Prefer the predefined role that contains the needed permissions and nothing broader. Do not pick Admin or Editor because the name sounds close. A custom role keeps its title and is labeled `Custom Role`.

If a binding is missing, read the GCP client calls before using Unknown. Map operations to roles only after checking the docs. These are candidates, not answers: publish → Pub/Sub Publisher, consume → Pub/Sub Subscriber, metadata get/list → Pub/Sub Viewer, create task → Cloud Tasks Enqueuer, delete task → Cloud Tasks Task Deleter, read object → Storage Object Viewer, upload object → Storage Object Creator.

Classification, used inside the Usage cell when it is not Verified:

| Classification | Meaning |
|---|---|
| Verified | A binding or infra file shows this role is assigned. Usage is the plain action only. |
| Inferred | Derived from code. Start Usage with `Inferred.` |
| Recommended | Least-privilege suggestion, not shown as assigned. Start Usage with `Recommended, not assigned.` |
| Unknown | Code and config are both too thin. Start Usage with `Unknown.` and say what is missing. |

Do not invent a role from the account name. An account with no GCP use gets one row whose Usage says that, instead of a made-up role. Keep project-level and resource-level scope visible in Usage when both exist.

### ConfigMaps

For each security-relevant key: purpose, where it is used, and Active / Legacy / Unused / Unknown. No token values.

### Findings

Call out excessive IAM, unused or legacy credentials, secrets in source, cross-project sharing when the repo shows it, and a declared role that does not match what the code does. Severity: Critical, High, Medium, Low, Info. Each row needs evidence, or the evidence cell states what is uncertain. No finding from a guess.

### Report shape

```markdown
# Credentials — [PROJECT_NAME]

## 1. Overview

| Item | Value |
|---|---|
| Project | [PROJECT_NAME] |
| Scan Date | [YYYY-MM-DD] |
| Environment | [DEV / STAGING / PROD / UNKNOWN] |
| Scan Status | [Completed / Partial / Failed] |

## 2. Credentials Inventory

### 2.1 Service Accounts & IAM Permissions

| Service Account | Permission / Role | Usage |
|---|---|---|
| [SERVICE_ACCOUNT] | Pub/Sub Publisher | Publish messages to Pub/Sub |
| | Pub/Sub Subscriber | Inferred. Consume messages from Pub/Sub |
| | Storage Object Viewer | Recommended, not assigned. Read files from GCS |

### 2.2 Secrets

| Secret | Usage | Status |
|---|---|---|
| [SECRET_NAME] | [What it is for, and where it is referenced] | [Active / Legacy / Unused / Unknown] |

### 2.3 ConfigMaps

| Key | Purpose | Status |
|---|---|---|
| [KEY] | [Purpose and where it is used] | [Active / Legacy / Unused / Unknown] |

## 3. Findings

| Finding | Severity | Evidence |
|---|---|---|
| [What is wrong] | [Critical / High / Medium / Low / Info] | [Where you saw it] |

## 4. Limitations

- [What could not be checked, or "None within the verified scan scope."]
```

Group roles for one account together. Later roles leave the Service Account cell empty. If a section has no rows, say so in one sentence instead of an empty table. If there are no findings, write that none were identified in the verified scan scope.

Scan Status is Partial when a category could not be checked. Failed only when the repo could not be read.

## Finish

Check that both files exist, the credential tables use the columns above, no secret value appears in either file or in the reply, and no other file changed. Then summarize: project name, file paths, counts of accounts, secrets, and config keys, and how many findings at each severity.
