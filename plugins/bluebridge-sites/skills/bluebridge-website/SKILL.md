---
name: bluebridge-website
description: Edit Blue Bridge Sites website drafts and inspect hosted build results and protected previews. Use for changing website copy, layout, styles or source, reviewing a draft, or resuming website work.
---

# Update my website

Read [access and capability rules](references/access.md). Select an authorized site and read current status/context through the connector, or through the signed-in local helper when the desktop flow below is available. Check `site.editing.canEdit` and actual execution availability. Website writes require source-read consent, management consent (`sites:manage`) and current owner/editor membership. If unavailable, explain the specific limitation and prepare an unsaved proposal; never route website writes through marketing-document paths. Old `get_site_brief`, `prepare_workspace` and `submit_draft` remain mocks.

## Choose the editing environment

Prefer a local workspace when the agent can read/write a persistent folder, run Node 22+/npm and keep a development server running, and the user/browser can actually reach that preview. Claude Code Desktop is the initial target. Ordinary desktop chat, a phone, a sandbox with no reachable preview or a remote MCP connector alone does not establish those capabilities. Use the hosted flow below when local execution is unavailable. Both paths save through Sites and use the same hosted review/publication boundary.

For local work, first check whether the selected folder already contains `.sites-workspace/state.json`. Reuse a valid workspace with `status`, its saved context and current planning reads; do not download over it. For a different existing folder, choose a new subfolder without replacing its files.

Use the existing MCP connection to authorize the local workspace. Read [local workspace operations](references/local-workspaces.md) for the technical procedure. The helper receives a short-lived, site-scoped handoff; it does not require another browser login. Reuse a valid saved session first. With helper 0.10.0 or newer, refresh an existing workspace in place using `sync`; preserve unsent edits and resolve reported conflicts instead of making backup/replacement folders. Older helpers retain their existing supported workflow until updated. Renew through MCP when needed, preserving unsent edits. If the handoff tool is absent, refresh the connector tool list or use hosted editing; do not fall back to a second helper OAuth login.

Explain the next visible result, such as “I’ll open a preview of your website here so we can try changes together.” Handle commands, downloads and transfer sessions yourself. Save the draft when the user requests it; explain when changes are still only on their computer. Ask for review of the resulting preview before any separate publication.

Before visible local website work and whenever resuming, run `node <helper> preview <folder>` with helper 0.9.0 or later. It installs missing/changed dependencies, reuses a healthy preview or starts a detached one, and returns `{running:true,url}`. Open the returned URL in the Browser pane. Discover the current tool schema: use `preview_start({url})` if URL attachment is supported, or a URL-only `.claude/launch.json` entry with no command/runtime and the matching port, then start that named preview. Preserve other launch entries. Do not start the site as a child of Claude or configure the Browser pane to own its process. Use the same helper on other capable desktop environments and their available browser-opening tool.

Treat a blank, broken or not-loading preview as agent work: run `preview` again, inspect `.sites-workspace/preview.log` on failure and correct the specific cause. Never ask the client to start, restart or check a server. Preserve unsent edits; preview recovery does not reset, download over or submit them. When an app restart is known to be the cause, explain: “Your preview had stopped because the app restarted. I've started it again, and your changes are still here.” Otherwise describe the observed cause without guessing. An app-owned server can stop on app restart; a sleeping or locked computer alone does not establish the cause. If the helper still cannot recover, explain the limitation plainly and use the protected hosted preview where available, making clear that unsent edits remain local.

The user may select the downloaded site folder as the Claude Code Desktop project. Keep client-facing explanations about the working folder and preview; do not require the client to understand Git, branches or hashes. Credentials stay outside that folder, and the helper does not initialize/push Git. Mac desktop behavior is the initial target; actual app verification is separate from automated tests.

## Understand and author

Read the site's guidance and relevant organization strategy, page source and shared layout/navigation/styles. Use inventory, literal search and focused range reads to locate relevant content, then obtain complete files before replacing them. Never reconstruct a whole file from incomplete snippets. Website source has its own draft commit; strategy can have a different pin. Use the current site source commit and draft revision returned by context.

Make the requested change with related files together. Preserve approved identity, unrelated work, contact paths, accessibility and claim-review requirements. Decisions should inform dependent changes; routine authorized edits do not need a new decision record. Do not invent claims or results.

## Search visibility and migrations

Keep deployable source ready for search: never add `noindex` robots meta tags or `Disallow: /` to hide a preview. Sites controls preview indexing at the hostname. Production keeps the site's own `robots.txt`; publication checks block source indexing restrictions when a production hostname is configured. Canonicals and sitemaps should use the approved production domain. Explain: “Your preview is kept out of search by Sites. Your website's search settings stay ready for launch.” Do not promise indexing or rankings. A noindex header does not make a public temporary URL private.

Discover `get_capabilities().hosting` before relying on migration hosting support. Where `hosting.redirects.available` is true, author exact redirects in `public/_redirects`, one `from to status` per line. Local submissions need helper 0.8.1 or later; refresh the standalone helper outside the site folder while preserving the workspace and unsent edits. For example:

```text
/old-page /new-page/ 301
/old-page/ /new-page/ 301
/removed-page - 410
```

Limits: 200 rules and 64 KiB; statuses 301, 302, 307, 308 or 410. Use root-relative targets on this site. External HTTPS hosts need an operator-configured allowlist; website changesets cannot grant it. Wildcards, splats, placeholders, conditions and rewrites are unsupported. Duplicate sources and redirect cycles fail validation. Queries are preserved unless the target contains `?`; a trailing `?` clears the query. Redirects run before slash normalization, and chains resolve to one response. Declare both slash variants when needed. A static Astro `Astro.redirect()` or `redirects` configuration produces an HTML meta refresh with HTTP 200; it is not a server redirect on Sites. Do not use it for migration redirects.

Include `src/pages/404.astro` so the build produces `404.html`. Sites serves it with HTTP 404 and noindex; missing paths must not redirect to the homepage. Match the registered URL policy to the site's Astro `trailingSlash` and `build.format`. With `trailingSlash: "always"`, `astro dev` can return 404 for no-slash URLs; check the hosted preview for edge normalization. The public temporary hostname shows the last approved publication. Test current draft work through the protected preview and confirm it matches the saved operation.

For WordPress imports:

- Read current Search Console page/query and indexing exports where connected or provided; use an established export helper if present. Record property, observation date, reporting range and access gaps. Never fabricate data or credentials.
- Inspect old URLs using Search Console, sitemaps, internal links and available backlink evidence. Redirect indexed or linked URLs to relevant replacements, with explicit reasons for other redirects. Avoid blanket redirects to home.
- Check redirect hops, queries, canonicals, sitemaps, missing-page status, mobile navigation and contact paths on the matching hosted build. Preserve the original-site comparison snapshot.
- Keep email and verification DNS records unchanged: MX, SPF, DKIM, DMARC and `google-site-verification` TXT. Domain cutover needs the platform's documented hostname/SSL procedure and separate authorization.

## Inquiry forms

Discover `get_capabilities().forms.available` and the authorized editing context's `site.forms`. Use only an enabled, registered form ID from `site.forms.forms`; a global capability alone does not mean a site's form is configured. If unavailable or absent, preserve the existing preview explanation and approved contact alternatives. Do not promise delivery or add a working-looking action until operator setup is confirmed. Website changesets cannot register forms or change recipients.

For an enabled registered form, author ordinary HTML:

```html
<form method="post" action="/_sites/forms/contact" data-sites-form="contact">
  <input name="name" required autocomplete="name">
  <input name="phone" type="tel" autocomplete="tel">
  <input name="email" type="email" autocomplete="email">
  <textarea name="message" required></textarea>
  <button type="submit">Send</button>
</form>
```

Replace `contact` with the confirmed registered ID and match its required fields. Do not leave an old preview-only script intercepting submission or keep submit disabled without JavaScript. This endpoint works on managed Sites hosts and through helper 0.9.1 or newer at its returned localhost preview URL. A standalone Astro dev port does not implement it. Local posts use the existing site-scoped workspace connection and are saved as preview inquiries; HTML receives a local redirect and JSON includes `preview:true,local:true`. If the connection expires or the service is unavailable, renew the workspace session through MCP and check form setup; never claim success after failure. Update the helper and rerun `preview` to replace an older running helper without losing unsent edits. Test ordinary submissions with synthetic data and verify preview mode.

V1 uses URL-encoded fields: 30 fields, 5,000 characters each and 32 KiB encoded body total. Names must be distinct and at most 100 characters; names starting `_` are reserved. `_next` is an optional local return path; a configured thank-you path wins. HTML success receives 303; `Accept: application/json` returns `{ok:true,id}` or `{ok:false,errors}`. For inline fetch, encode fields with `URLSearchParams`, not multipart `FormData`. Do not claim success after a failed response. Files are unsupported. No Turnstile, honeypot, timestamp or disclaimer is required. Add spam controls only if later enabled for an observed need.

Sites operators configure recipients and secrets server-side. The client receives email; private records support operator retries/recovery. There is no client-facing inbox or delivery-status UI. Protected/temporary/localhost preview submissions return success with `preview:true` in JSON and never send to client recipients. Operators may configure an internal test email domain: matching submitted email addresses are saved as tests on every host, including production, and mail only the configured test recipient with a `[TEST]` subject. JSON adds `test:true`; retry preserves the test destination. Do not hard-code this routing or recipients into the site. This is a test-routing convention, not visitor authentication. Explain: “Preview forms don't send to your client inbox. Configured internal tests go only to the test inbox. Published customer inquiries go to the configured recipient.” Name a recipient only when authorized current configuration confirms it; recipient addresses are not exposed by editing context. A ready preview or successful build does not establish real email delivery or authorize publication.

Disclaimers and consent checkboxes are optional website copy under the site's existing guidance; do not add them automatically or make them a platform activation requirement.

## Save a draft and check its preview

Call `apply_website_changeset` with `siteId`, `expectedCommit`, `expectedRevision`, a stable fresh `idempotencyKey`, a short `summary` and `changes: [{path, content, expectedSha256}]`. A replacement uses the complete prior file SHA256; a new file uses null and must be absent. Submit exact UTF-8 source, with no hidden rewriting. Maximum eight authored files, 256 KiB each and 512 KiB total content, plus up to 128 deletions. Only permitted text files under the registered `src/` and `public/` roots are writable. Still-image additions use the explicit image schema below. Arbitrary binary uploads, binary replacements, automatic renaming, dependencies/configuration, instructions and other sites are unsupported. Offer alternatives or record follow-up work without bypassing these bounds.

For requested deletions, discover `editing.deletions.available` and load `get_website_workspace` at the current commit/revision. Select exact permitted files from that inventory and use `{path: projectPath + '/' + file.path, delete: true, expectedGitBlob: file.gitBlob}` without content. Source text and supported static images, scripts, fonts and media can be removed. Check references and update dependent pages/styles in the same batch where needed. Never guess unused files from their age or names. The server permits up to 128 deletions together with eight authored files, retains prior Git revisions/releases and rejects stale blob identities, protected paths, links and configuration deletion. Hosted checks must pass before presenting the new preview. If deletion capability is absent, report it rather than bypassing restrictions.

Retain the returned operation ID and poll `get_website_operation` at reasonable intervals. `status: committed` means source saved and preparation pending; `status: queued` identifies an accepted draft revision/build, not a ready preview. Confirm `build.state: succeeded` and `preview.matchesOperation` before claiming the requested preview is ready. Link `portalURL` for the user to open the protected preview after sign-in. If the build is pending, report it as pending; closing the conversation does not cancel accepted work.

After a failed build, inspect the available status/logs and correct the specific source problem through another changeset. Explain that the retained last successful preview shows an older version when `preview.isStale` is true. A successful build does not establish visual correctness; use available browser verification or request review of the actual preview before describing appearance as verified.

## Resume and recover

Start another conversation with `get_editing_context` and `list_website_operations`, then inspect the relevant operation and source. Do not replay remembered edits blindly. Multiple changesets may accumulate on the same draft before release review.

If a submission response is lost, retry the same exact payload and idempotency key or use `retry_website_operation` for the discovered ID. Reusing a key for different content fails. A source conflict requires rereading/reconciling and a new key, never a forced overwrite. For a failed build with unchanged current source, `retry_website_build` takes the exact current commit/revision and does not reapply edits. After one recovery attempt, if the same failure persists without new evidence, stop retrying, report the operation ID/status and request Blue Bridge follow-up. Do not invent a repair or create repeated commits to work around infrastructure failures.

Describe results as draft saved, build pending/failed or preview ready, with the relevant limitation. Keep source hashes/branches in tool calls and technical records unless asked. Preparing a preview never creates or approves a release, merges source to main or publishes the site. Human review and separate publication stay in Sites.

## Images in hosted changesets

Discover `editing.imageUploads` before promising an upload. Where the agent can access the exact image bytes, image additions can share `apply_website_changeset` with text changes: canonical base64 content, `encoding: "base64"`, `expectedSha256: null`, and the selected project path followed by `public/uploads/<decoded-SHA256>.<png|jpg|webp>`. Use the canonical format extension (`jpg` for JPEG). Never guess image bytes or hashes, pass a remote URL as file content, or turn unsupported attachments into a fabricated upload. If the environment cannot access the bytes, explain that limitation and use a capable desktop environment. Container validation does not establish browser rendering. The same 256 KiB/file, eight-file and 512 KiB decoded batch limits apply, with server dimension limits. Do not split a requested atomic batch silently. Image save creates no approval/publication.
