# Firebase Data Migration

A library of functions for migrating from Firebase: it builds the requests that read Firestore and related resources, translates security rules and Cloud Functions into review drafts, and tracks the phases of a migration run. It writes nothing into your project.

## Contents

1. [Quick start](#1-quick-start)
2. [What it does and does not do](#2-what-it-does-and-does-not-do)
3. [Requirements](#3-requirements)
4. [Install and configure](#4-install-and-configure)
5. [Troubleshooting](#5-troubleshooting)
6. [What it stores and where it sends data](#6-what-it-stores-and-where-it-sends-data)
7. [Limits](#7-limits)
8. [Placeholders](#8-placeholders)

## 1. Quick start

There is no code example for calling an installed extension: the package is a library of migration functions and registers no function or route handler.

1. Read the exported functions in `src/main.ts`.
2. From the package directory, run `bun run test` and `bun run typecheck`.

Every function that reads Firebase takes a sender (`AuthenticatedSender`). The default sender refuses each call and makes no request.

## 2. What it does and does not do

| Source | What the package does |
|---|---|
| Firestore top-level collections | Lists them, reads documents page by page and counts them. The export phase returns counts and checkpoints, not the documents. |
| Firestore subcollections | `listSubcollections` lists them; the export phase does not walk them. |
| Realtime Database (opt-in) | Reads a subtree and returns its nodes. |
| Firestore security rules | Reads one ruleset and rewrites `request.auth` and `resource.data` expressions into Maker-Checker drafts. |
| Cloud Functions (v2) | Lists them and drafts Pathmaker workflow or Gate Studio hook descriptions. Source code is not read. |
| Firebase Storage (opt-in) | The export phase lists buckets and keeps no result. `listStorageObjectsPage` and `downloadStorageObject` list and read objects. |

A run moves through `created`, `exporting`, `importing`, `validating` and `completed`, or `failed`. Phases change only by an explicit call. `runExportPhase`, `runImportPhase` and `runValidationTick` do the work of the middle three.

It does not:

- Create collections, insert documents, activate rules or workflows, or copy files. `runImportPhase` returns drafts in memory; each collection draft holds a name and a source path, with no field list.
- Compare checksums. Validation compares document counts only.
- Serve the routes in the OpenAPI file.
- Install with a service account. `install()` always throws, and the `/hooks/*` paths in the OpenAPI file have no handler.
- Receive webhooks.

The OpenAPI file describes operator routes (operator token) under `/api/firebase-data-migration`: create a run, read its status, run the export, import and validation phases, and read the rule translations under `/runs/{run_id}/rule-translations`.

## 3. Requirements

- Two credential roles of shape `gcp_sa_jwt_bearer`, bound to a Google service account: `firebase-firestore` (Firestore) and `firebase-functions` (Cloud Functions, Firebase Rules, Storage, Realtime Database), which use different scopes. The platform signs the token request and attaches the access token; the extension never holds the key.
- A sender that implements `AuthenticatedSender`. The default one refuses.
- The GCP project id (public), passed on each call: 6 to 30 characters, lowercase letters, digits and hyphens, starting with a letter and not ending with a hyphen.
- Versions: `@k9o/extension-runtime` and `@k9o/extension-manifest` `^1.7.0`; the extension version is `1.0.1`.

## 4. Install and configure

The manifest declares no settings. It asks for these permissions:

| Domain | Action | Qualifier |
|---|---|---|
| `documents` | `read` | `_self` |
| `documents` | `write` | `_self` |
| `collections` | `read` | `*` |
| `collections` | `write` | `*` |
| `files` | `write` | `*` |

It declares these feature flags (project scope): `enable_subcollection_migration`, `enable_rule_translation`, `enable_function_translation`, `enable_dual_write_validation` (on by default), `enable_rtdb_migration`, `enable_storage_migration` (off by default) and `batch_size`. The code does not read the manifest flags: `runExportPhase` takes a batch size (default 500) and its own options (`enableRtdb`, `rtdbDatabaseUrl`, `enableRules`, `enableFunctions`, `enableStorage`).

## 5. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `FIREBASE_DATA_MIGRATION_CREDENTIAL_BROKER_UNAVAILABLE` | `install()` was called, or a read used the default sender | `install()` always refuses; pass a sender to the read functions |
| `FIREBASE_DATA_MIGRATION_VALIDATION_ERROR` | Invalid project id, database URL or `maxNodes` | Read the message |
| `FIREBASE_DATA_MIGRATION_EXPORT_FAILED` | A Google API call failed or returned non-JSON, or a collection or database path is unsafe | Read the status and message |
| `runExportPhase requires phase=exporting` (or the import or validating equivalent) | The run is in another phase | Advance the run with `advancePhase` |
| No Realtime Database nodes | `enableRtdb` or `rtdbDatabaseUrl` is not set | Set both |
| A Cloud Function with an event trigger is drafted as `http` | A function with a service URI is classified as HTTP first | Review the draft |
| A count check matches at 0 | An unavailable Firestore count is recorded as 0 | Confirm the count in Firestore |

## 6. What it stores and where it sends data

The manifest declares no tables, and the functions keep no state: the caller holds the run object and the results.

Requests go to the sender as paths relative to a Google API host; the platform binds the destination. They read data from your Firebase project. The default sender sends nothing.

## 7. Limits

| Limit | Value |
|---|---|
| Export batch size | 500 documents per call by default |
| Collection ids | letters, digits and underscores, not starting with a digit, at most 63 characters; others stop the export |
| Realtime Database nodes | 100 by default; `exportRtdbSubtree` accepts 1 to 10000 |
| Rule file | printable ASCII, at most 16384 characters |
| Storage object listing | 1000 per page by default |
| Storage download | the body is carried as a string; unsuited to binary or large objects |
| Resume | `runExportPhase` returns the run only when the call completes; checkpoints from a call that throws are not returned |

Rule translation is a text rewrite: only unmapped `request.auth.*` expressions or a rejected file mark a draft `partial`, so review every draft. `request.resource.data` becomes `request.document.data`. For auth triggers, a creation event is drafted as an `onboarding` hook and a deletion event as `post-signin`.

## 8. Placeholders

| Placeholder | Stands for | Where to find it |
|---|---|---|
| `{run_id}` | A migration run id, in the OpenAPI paths | The `id` of a run object |
