# Blue Bridge Sites 0.8.0 candidate

Authorized website editors can remove obsolete source files and static assets through hosted changesets or local workspace helper 0.8.0. A batch may contain up to 128 explicit deletions plus eight authored files. Deletions require the exact source revision and existing Git blob identity; stale files, links, protected instructions and configuration remain blocked. Prior source revisions and immutable releases are retained.

The local helper detects missing permitted files, reports pending deletions, preserves its exact payload for interrupted-save recovery and advances the deletion baseline only after acceptance. Refresh the standalone helper outside the site folder; existing valid workspace folders and local edits are preserved. The agent checks requested paths/references and submits through the normal hosted build and review flow. No deletion or save publishes a website.

Requires the matching deployed deletion API and helper 0.8.0. Automated and package verification are separate from actual Claude account update and client acceptance.
