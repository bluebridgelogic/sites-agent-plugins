# Blue Bridge Sites 0.11.0 candidate

The website skill uses helper 0.10.0 to synchronize existing local site folders in place. Only changed files are transferred; local-only edits, dependencies and previews stay in place. Cached text baselines support non-overlapping Git merges, conflicts remain agent work, and interrupted application can resume or abort without discarding newer edits. Routine folder backups and full re-downloads are no longer the refresh path.

Backward compatible: existing plugins, helper commands, schema-1 metadata and scoped workspace APIs remain supported. Older helpers can retain the previous workflow until updated; no forced update, fresh OAuth login or publication is introduced. Package checks do not establish actual Claude Desktop session acceptance.

# Blue Bridge Sites 0.10.1 candidate

Website agents can test forms through helper 0.9.1 at its returned localhost URL using the existing workspace session. Submissions are saved by the private preview intake service; expired connections report failure and can be renewed without losing edits. Direct Astro dev ports still have no form endpoint.

Configured internal email tests are saved and sent only to the private test recipient on all hosts, including production; ordinary previews do not send client mail. No recipients or secrets are included in this plugin. Requires the matching backend/helper rollout; package validation does not establish actual app acceptance or client form publication.

# Blue Bridge Sites 0.10.0 candidate

The website skill uses the registered inquiry-form contract only when backend capability and site context confirm it. It documents native HTML/JSON responses, URL-encoded limits, required fields, preview delivery suppression and replacing old preview-only scripts. Standalone Astro previews do not implement the managed endpoint; verify form behavior on a matching managed preview.

V1 delivers email with private operator recovery records. No client inbox/status UI, spam challenge, disclaimer, file upload, autoresponder or SMS is required. Operator registration, actual recipient verification, matching backend deployment and separate client publication remain necessary. Package checks do not establish real email delivery or actual app acceptance.

# Blue Bridge Sites 0.9.0 candidate

The website skill now ensures the local preview before visible work and on resume, and owns recovery when a preview stops loading. Helper 0.9.0 reuses healthy detached previews, installs missing or changed dependencies, retains a stable loopback URL and preserves unsent local edits. Browser panes attach by URL rather than owning the process. Agents inspect local logs and handle restart/stop operations; clients are not asked to run servers.

Requires the separately deployed standalone helper 0.9.0. Helper lifecycle and package tests do not establish actual Claude Desktop Browser attachment or app-update acceptance. Optional reboot persistence and SessionStart context hooks are deferred. No client publication is bundled.

# Blue Bridge Sites 0.8.1 candidate

The website skill now explains hostname-based preview indexing, exact migration redirects, custom 404 pages, protected-preview versus published versions, WordPress migration evidence and preservation of email/verification DNS records. Redirect guidance requires the connected backend to advertise hosting support; the new platform implementation must be deployed separately. Static Astro meta-refresh pages are not server redirects.

Managed inquiry forms remain unavailable. The proposed v1 focuses on email delivery, internal recovery records and preview isolation, without a client-facing inbox or delivery-status UI, with spam controls deferred and no mandatory platform disclaimer. The skill does not promise a working endpoint, recipients or delivery. Actual account plugin update and deployed backend verification remain separate from package checks. No client content or DNS changes are bundled.

# Blue Bridge Sites 0.8.0 candidate

Authorized website editors can remove obsolete source files and static assets through hosted changesets or local workspace helper 0.8.0. A batch may contain up to 128 explicit deletions plus eight authored files. Deletions require the exact source revision and existing Git blob identity; stale files, links, protected instructions and configuration remain blocked. Prior source revisions and immutable releases are retained.

The local helper detects missing permitted files, reports pending deletions, preserves its exact payload for interrupted-save recovery and advances the deletion baseline only after acceptance. Refresh the standalone helper outside the site folder; existing valid workspace folders and local edits are preserved. The agent checks requested paths/references and submits through the normal hosted build and review flow. No deletion or save publishes a website.

Requires the matching deployed deletion API and helper 0.8.0. Automated and package verification are separate from actual Claude account update and client acceptance.
