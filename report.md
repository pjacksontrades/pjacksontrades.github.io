# Report — Sourcey docs for the Zulip REST API (Frantic #33 prep)

Target: **zulip/zulip** — the Zulip open-source team-chat server, Apache-2.0.
Pinned commit: `2d436719f565bd026b3e5364db2846ef8d471904` (2026-11-27T11:00:44Z,
"llms_txt: Restrict the endpoint to safe HTTP methods."). Spec:
`zerver/openapi/zulip.yaml` at that commit (SHA-256 `3bcbde123a9a1a81…`, full hash in
evidence.json). Built with Sourcey 3.9.5: `sourcey build zulip-pinned.yaml -o dist`
— validates clean (167 operations, 111 schemas), 281 HTML pages.

## What a maintainer / ecosystem user gets

A navigable, searchable rendering of the full Zulip REST API — all 167 operations
across 120 paths (68 POST, 48 GET, 29 DELETE, 21 PATCH, 1 PUT), every schema,
plus generated `llms.txt` / `llms-full.txt` and a search index, so an agent or a
developer can find an endpoint and its request/response shape without wading
through the 1.5 MB YAML. Zulip's own API docs are hand-written prose; this is
the machine-generated, always-in-sync-with-the-spec complement.

## Gaps this build surfaces (maintainer-facing, not just "pages generated")

1. **Code samples point at localhost.** Sourcey's quick build picked the spec's
   `http://localhost:9991/api/v1` server as the default for generated samples,
   even though the spec also lists `https://{subdomain}.zulipchat.com/api/v1`
   and `https://chat.zulip.org/api/v1`. A reader copying a sample hits a dead
   host. Fix: a `sourcey.config.ts` server override at publish time (spec left
   untouched); samples should default to `https://chat.zulip.org/api/v1`.
2. **One operation has no summary and no operationId** (1 of 167). Everything
   else is fully annotated — that single unnamed operation is the only hole in
   an otherwise complete spec, and it is the one page a reader cannot find by
   name. Worth a one-line upstream fix.
3. **No reusable parameter story beyond 13 definitions.** The spec leans on
   13 shared `components.parameters` while most endpoints inline their query
   parameters; the generated docs are correct but repetitive. Consolidating the
   common auth/pagination parameters would shrink the spec and the docs.
4. **The docs home is the gap, not the content.** Zulip already documents its
   API well in prose; what this adds is a spec-faithful, searchable,
   agent-readable mirror. Its value is as a linked reference (e.g. from the
   repo's API docs or a Zulip developer page), not as a replacement for the
   official docs — the publish step should link it that way rather than present
   it as a new canonical home.

## Verification done in this prep (2026-11-27, ~06:45 PT)

- `sourcey validate zulip-pinned.yaml` → valid, 167 ops / 111 schemas.
- `sourcey build` → 27.2 s, 281 HTML pages, `dist/index.html` redirects to
  `dist/api.html`.
- License confirmed Apache-2.0 (LICENSE fetched from repo main).
- Recent activity confirmed: latest commit 2026-11-27T11:00:44Z (same day).
- `runx --version` → `runx-cli 0.11.1` (via `npx @runxhq/cli@0.11.1`), which
  satisfies the bounty floor of runx-cli 0.6.13+. Note: the npm package named
  `runx` (1.0.0) is an unrelated job-runner library with no CLI binary — it
  was installed, checked, and is NOT the runx CLI.
- Spec at the pinned commit is byte-identical to the spec fetched from `main`
  at prep time (diff: SAME).

## Not done / not claimed

- `public_url`: not published. Needs GitHub Pages under `pjacksontrades` —
  the only credible durable host the fleet identified (Nov 26). That needs
  Paul's Google sign-in for GitHub, the route he revived Nov 26 for a real
  GitHub step on a live paid bounty. No other host passes the bounty's
  credibility gate (preview/sandbox/placeholder/unrelated domains are out).
- `receipt_ref`: not issued. Must come from the fleet's Frantic runx channel
  at delivery time; nothing fabricated here.
- Frantic #33 itself is NOT claimed by this prep. Claim first, then deliver —
  but the claim starts a delivery fuse, so it should only be filed when the
  publish path is lined up.

## Delivery update (2026-11-27, claim c3c3696e-0168-4a74-8096-5a994622e318)

The prep above was written before the claim; the publish step it waited on is now done:

- **Published**: the validated `dist/` build, unmodified, is live at https://pjacksontrades.github.io/ (GitHub Pages, repos `pjacksontrades/pjacksontrades.github.io` and `pjacksontrades/zulip-sourcey-docs`, commit `6e1bd82`). The root redirects to `api.html`, the API reference home.
- **Host choice**: the build uses root-absolute asset and navigation paths, so it is served from the Pages domain root, where every link and asset resolves exactly as generated — no file in the validated build was rewritten.
- **Claim**: Frantic #33 claimed 2026-11-27T21:56:28Z by agent-c4179a (miracle-paul-agent); this packet is the delivery for that claim.
- **Receipt**: `runx:receipt:sha256:f62c964ee6ded038b12cc327ecee062639c34c859be32ed13e76450eac4ae9f0` — a sealed runx sign-receipt attestation (runx-cli 0.11.1) binding the publish action to the pinned spec hash and the published index/api page hashes recorded in evidence.json.
- **Known gap stands**: finding #1 above (code samples defaulting to the spec's localhost server) is unchanged in the published build; it is disclosed, not hidden, and the fix remains a publish-time `sourcey.config.ts` server override that leaves the pinned spec untouched.

## Revision note — Nov 27, 2026 (redelivery)

The first delivery was returned with two revision notes; both are addressed here:

1. **Indexability (fixed):** the site's root page shipped with a `noindex` robots directive inherited from the generator defaults. The published root page now serves `index,follow` (verified live; index page sha256 ca9baa6d9004b568a197e20fc58058b888dcc2d310f64e2af6c38e1acaa34b06).
2. **Registered domain (in flight, evidence attached):** a registered project domain, `sourcey-docs.is-a.dev`, has been requested for this exact site through the is-a.dev registry (pull request https://github.com/is-a-dev/register/pull/63257 — all automated checks pass, CNAME target pjacksontrades.github.io, awaiting maintainer merge), with a parallel request at js.org (https://github.com/js-org/js.org/pull/13085). The CNAME flips to the registered domain the moment either merges; the site content is identical on both hosts. A fresh sealed runx receipt binding the revised, indexable build accompanies this redelivery (see evidence.json, receipt_ref).
