<p align="center">
  <img src="public/logo-mono.png" width="120" alt="On-Word lotus logo" />
</p>

<h1 align="center">On-Word</h1>

> **One verified human, one locked wallet.** A human-only forum where every post and comment lives on Arkiv (a wallet-owned on-chain database on the Rabdi testnet) with a paid, protocol-enforced lifetime. Web3 stays behind a Web2-feel interface: no RPC URLs, no gas prompts, no private keys for users to manage.

On-Word V1 is feature-complete and closed. This README is the practical reference for the code that ships in this repository: what it does, how it is put together, how to run and verify it, and where the sharp edges are.

---

## Table of contents

1. [What this is](#what-this-is)
2. [Feature status at a glance](#feature-status-at-a-glance)
3. [Tech stack](#tech-stack)
4. [Repository layout](#repository-layout)
5. [How it works](#how-it-works)
   - [Identity and signup](#1-identity-and-signup-world-id)
   - [Wallet ownership and write auth](#2-wallet-ownership-and-write-auth)
   - [Registry](#3-registry)
   - [Content on Arkiv](#4-content-on-arkiv)
   - [Feed, cache, and archive](#5-feed-cache-and-archive)
   - [Comments](#6-comments)
   - [Rate limiting](#7-rate-limiting)
   - [Storage backends: files or KV](#8-storage-backends-files-or-kv)
6. [API reference](#api-reference)
7. [Data model](#data-model)
8. [Environment variables](#environment-variables)
9. [Temporary demo access](#temporary-demo-access)
10. [Setup and running locally](#setup-and-running-locally)
11. [Testing and verification](#testing-and-verification)
12. [Probe scripts](#probe-scripts)
13. [Frontend and design system](#frontend-and-design-system)
14. [Security posture](#security-posture)
15. [Contract deviations from PROMPT.md](#contract-deviations-from-promptmd)
16. [Known limitations](#known-limitations)
17. [V2 roadmap](#v2-roadmap)
18. [Documentation map](#documentation-map)

---

## What this is

Open forums die to bots. CAPTCHAs arm-race, paid gates exclude people, and moderator allowlists concentrate trust in one admin. On-Word takes a different position:

- **Proof of human, not proof of account.** A World ID zero-knowledge proof yields a stable `nullifier` per human per action. A server-side registry binds that nullifier to one wallet address, both unique. One human gets one locked wallet. The binding cannot be changed in V1.
- **Content with protocol-enforced lifetimes.** Every post and comment is an Arkiv entity created with an explicit expiration (`$expiresAt` block). When the lifetime passes, the entity disappears from chain queries without any server having to run a cron job or behave honestly.
- **Cheap for humans, contained for the operator.** A server-side sponsor wallet pays gas (tGLM) and owns the entity on chain. The human's bound wallet is recorded in a server-set `author` column and is the only identity shown in the interface. Users never touch gas, RPC, or keys.
- **Tamper-evident by default.** Arkiv entities are wallet-owned and tamper-evident. Anyone with Rabdi RPC access can re-run the feed query and compare it against what the app serves. The server cannot silently rewrite history on chain, though it can omit rows; omission is detectable rather than impossible.
- **Honest about its limits.** Expiry means "no longer returned by queries," not deletion. Comments are frozen in the UI only. Key loss means permanent lockout in V1. The local archive is the app's cache, not chain history.

The rest of this document explains each piece in detail.

## Feature status at a glance

Verified against the code in this repository on 2026-12-23:

| Area | Status | Notes |
|---|---|---|
| World ID sign-up (RP signature + proof verify + registry binding) | Implemented | Injected wallet required; wallet must sign a server nonce before binding |
| Duplicate protection | Implemented | `409 worldid-reused` and `409 wallet-reused`; exact replay of the same pair is idempotent |
| Post create | Implemented | Lifetimes: **1 hour, 1 day, 3 days, 5 days**; title max 128 UTF-8 bytes; body max 5 KB |
| Post edit | Implemented | Owner only; `patchEntity` on `title` and/or `body` |
| Post extend | Implemented | Owner only; lifetime counts **from now**, not additive; accepts 1h / 1d / 3d / 5d |
| Feed | Implemented | Live and archived sections; 180-character body excerpt; comment counts; countdown timestamps |
| Comments | Implemented | Fixed **1-day** lifetime; flat list; no edit or extend routes exist |
| Comment throttle | Implemented | 5 comments per wallet per rolling 24 hours (`429 rate-limited`); failed writes release the slot |
| Post throttle | **Not enforced currently** | Removed from `POST /api/posts` at user direction on 2026-11-07; the shared limiter library and its tests still exist |
| Wallet-signed write auth | Implemented | Every write and signup requires a fresh `personal_sign` over a server-issued, single-use, 10-minute nonce |
| Shared serverless state | Implemented | Vercel KV / Upstash Redis backend when configured; serialized JSON files otherwise |
| Security hardening | Implemented | Baseline headers; server-only secrets; allowlist-filtered reads; generic error responses |
| Demo open-access flag | Present (temporary) | `DEMO_OPEN_ACCESS=true` bypasses World ID binding; must be removed before launch |
| Full World ID simulator round trip | User-confirmed in log | T-018 records user confirmation with no captured tx hashes; independent verification remains NV-2 in `security-audit/NEEDS-VALIDATION.md` |
| V2 UI reskin (black/white, theme toggle) | Planned only | Detailed plan in `docs/superpowers/plans/2026-11-06-v2-ui-pass.md`; not implemented |

Automated status at the time of writing: `vitest run` passes **82 tests across 12 files**, `npx tsc --noEmit` is clean, and `npm run build` succeeds. Tests emit a harmless Rabdi warning because no Arkiv access key is set locally.

## Tech stack

| Layer | Choice | Version | Role |
|---|---|---|---|
| Framework | Next.js (App Router) | 14.2.18 | Pages, route handlers, production build |
| Language | TypeScript | ^5.5 | Strict full-stack types; shared contracts in `lib/types.ts` |
| UI runtime | React / React DOM | ^18.3.1 | Client pages (`"use client"`) |
| Styling | Tailwind CSS (v4 via `@tailwindcss/postcss`) | ^4.3.4 | CSS-first `@theme` tokens in `app/globals.css` |
| Font | JetBrains Mono via `next/font/google` | - | Single monospace typeface for the entire interface |
| Icons | `@phosphor-icons/react` | ^2.1.10 | Only icon library used |
| Identity | `@worldcoin/idkit` | ^4.0.0 | `IDKitRequestWidget`, `orbLegacy({ signal })` preset |
| Identity (server) | `@worldcoin/idkit-core` | ^4.0.0 | `signRequest` for RP signatures, `hashSignal` for signal checks |
| Chain DB | `@arkiv-network/sdk` | ^1.0.1 | Schemas, entity create/patch/extend, queries, `ExpirationTime` |
| EVM | `viem` | ^2.21.0 | HTTP transport, accounts, `verifyMessage`, hex types |
| Shared state | `@vercel/kv` | ^3.0.0 | Vercel KV / Upstash Redis REST client when configured |
| Tests | Vitest | ^2.1.0 | Node-environment unit and route tests with injected fakes |

Runtime requirement: **Node.js 22.10 or newer** (Arkiv SDK requirement). The Arkiv chain is **Rabdi**: chain id `7794095`, 2-second blocks, gas paid in testnet `tGLM`.

Arkiv package map actually used in code:

- `@arkiv-network/sdk`: `createPublicClient`, `createWalletClient`, `ExpirationTime`, `EntityMutationError`
- `@arkiv-network/sdk/chains`: `rabdi`
- `@arkiv-network/sdk/schema`: `defineSchema`, `addr`, `bytes`, `str`
- `@arkiv-network/sdk/query`: `desc`, `eq`

World ID package map actually used in code:

- `@worldcoin/idkit`: `IDKitRequestWidget`, `orbLegacy`, `type IDKitResult`
- `@worldcoin/idkit-core/signing`: `signRequest`
- `@worldcoin/idkit-core/hashing`: `hashSignal`

## Repository layout

```text
app/
  api/
    auth/challenge/route.ts      GET  /api/auth/challenge?wallet=...
    rp-signature/route.ts        POST /api/rp-signature
    verify-proof/route.ts        POST /api/verify-proof
    world-config/route.ts        GET  /api/world-config
    posts/route.ts               GET/POST /api/posts
    posts/[key]/route.ts         GET  /api/posts/[key]
    posts/[key]/edit/route.ts    POST /api/posts/[key]/edit
    posts/[key]/extend/route.ts  POST /api/posts/[key]/extend
    comments/route.ts            GET/POST /api/comments
  components/SiteHeader.tsx      Logo, wallet profile menu
  lib/wallet.ts                  Client wallet helpers, auth signing, countdown formatting
  page.tsx                       Landing
  signup/page.tsx                Wallet connect + World ID verification
  feed/page.tsx                  Live + archived feed
  post/new/page.tsx              Composer
  post/[key]/page.tsx            Thread, owner edit/extend, comments
  layout.tsx, globals.css

lib/
  types.ts                       Shared API and UI contracts
  arkiv/
    client.ts                    Rabdi chain, public client, sponsor wallet client
    schemas.ts                   Posts and Comments schema definitions
    posts.ts                     Post validation and createEntity
    comments.ts                  Comment validation, createEntity, parent lookup
    manage.ts                    Owner assertion, extendEntity, patchEntity
    feed.ts                      Feed queries, cache, live/archive split, excerpts, detail read
    rateLimit.ts                 Sliding-window limiter with slot release
  auth/
    challenge.ts                 Nonce issue/consume, personal_sign verification, write auth gate
  registry/
    store.ts                     Nullifier-wallet registry, file and KV backends
  store/
    kv.ts                        KV seam, Vercel KV adapter, Lua scripts, key namespaces
  worldid/
    verify.ts                    Proof verification pipeline

tests/                           12 Vitest files, 82 tests
scripts/                         Rabdi connectivity and chain probe scripts (.mjs)
arkiv/                           Arkiv feedback and rationale essays (see docs notes)
security-audit/                  Run-2 audit snapshot (historical, pre-fix posture)
docs/superpowers/plans/          Planned V2 UI pass (not implemented)
PROMPT.md                        Original product spec
AGENTS.md                        Multi-agent operating manual
TIMELINE.md                      Task board (T-001 through T-035)
LOG.md                           Append-only event log with decisions and evidence
```

## How it works

### 1. Identity and signup (World ID)

The signup flow binds a World ID nullifier to a wallet address that the browser must prove it controls.

1. **Connect wallet.** `/signup` calls `eth_requestAccounts` through an injected EVM provider (`window.ethereum`). Manual address paste is not supported. The wallet is lowercased.
2. **Fetch public config.** `GET /api/world-config` returns `app_id`, `rp_id`, `action`, `environment`, and `demoOpenAccess`. Server env `WORLD_*` is preferred; `NEXT_PUBLIC_WORLD_*` is used as fallback. Only public identifiers are returned. It responds `503` when the app id or RP id is not configured.
3. **Request an RP signature.** `POST /api/rp-signature` with `{ action }`. The route accepts only the single configured action (`WORLD_ACTION_REGISTER`, default `human-forum-register-v1`); anything else is `400 bad-action`. The server calls `signRequest({ signingKeyHex: RP_SIGNING_KEY, action })` and returns `{ sig, nonce, created_at, expires_at }`. The signing key never leaves the server.
4. **Collect the proof.** `IDKitRequestWidget` opens with `allow_legacy_proofs`, `preset={orbLegacy({ signal: wallet })}` where `signal` is the lowercased wallet, `environment` from config, and the RP context from step 3.
5. **`handleVerify` runs the backend check.** Before sending the proof, the client requests a wallet challenge and signs it:
   - `GET /api/auth/challenge?wallet=...` issues a 16-byte random hex nonce with a 10-minute TTL.
   - The injected wallet signs the exact message `on-word auth <wallet-lowercased> <nonce>` via `personal_sign`.
   - The client posts `{ idkitResponse, wallet, signature, nonce }` to `/api/verify-proof` and throws on any failure so the IDKit widget reports it.
6. **Server verification (`lib/worldid/verify.ts`).**
   - Rejects a malformed wallet.
   - Rejects a missing or mismatched `idkitResponse.environment` before touching the World API.
   - Requires **every** `responses[].signal_hash` to be present and equal to `hashSignal(walletLower)` (fail closed on omitted fields).
   - Forwards the IDKit response **as-is** (no remapping) to `POST https://developer.world.org/api/v4/verify/{WORLD_RP_ID}`. The RP id comes from server env only.
   - Requires `success === true`, matching `environment`, and exact `action === expectedAction`.
   - Extracts the nullifier from the top-level `nullifier` or from the first successful `results[]` entry.
   - Verifies the wallet signature and consumes the nonce, so a bad proof never burns a nonce and a bad signature never reserves a wallet.
   - Registers the binding and maps duplicate errors to `409 worldid-reused` or `409 wallet-reused`; every other failure maps to `400 verify-failed`.
7. **Success.** `onSuccess` stores the bound wallet in `localStorage` under `human-forum.wallet` and shows a success state. The nonce file/record `data/nonces.json` is touched by the challenge issue/consume.

Error handling on the client throws distinct messages for `worldid-reused` ("This World ID is already bound to a wallet") versus wallet reuse, with no retry loophole.

### 2. Wallet ownership and write auth

A bare `x-wallet` header is never trusted. Every authenticated action (signup binding and all four write routes: create post, edit post, extend post, create comment) must carry three headers, built by `signedWriteHeaders(wallet)` in `app/lib/wallet.ts`:

| Header | Value |
|---|---|
| `x-wallet` | Lowercased wallet address (a hint only) |
| `x-auth-nonce` | Nonce from `GET /api/auth/challenge?wallet=...` |
| `x-auth-signature` | `personal_sign` of `on-word auth <wallet-lowercased> <nonce>` |

`lib/auth/challenge.ts`:

- **Issue:** prunes expired entries on every issue so unauthenticated calls cannot grow state without bound. Re-issuing replaces the previous nonce for that wallet. Nonce TTL is 10 minutes.
- **Verify:** checks the signature with `viem`'s `verifyMessage`, then consumes the nonce. Nonce consumption deletes the record, so replay fails. With KV, consumption uses an atomic compare-and-delete Lua script, so concurrent replays cannot both win.
- **Write gate (`assertWriteAuth`):** requires all three headers; lowercases the wallet; looks up the registry binding (unless demo open access is on); verifies the signature; consumes the nonce; returns the bound wallet. Verification happens before consumption so a bad signature does not burn a good nonce. Every failure throws the same error, and routes map all of them to a generic `403 forbidden` so the API is not an oracle.
- **Challenge endpoint:** `GET /api/auth/challenge` is intentionally open to any well-formed address (signup needs a nonce before a binding exists). Issuance grants nothing because the signature is checked on every use.

### 3. Registry

`lib/registry/store.ts` maps `nullifier <-> wallet` with both sides unique.

- Wallets are validated as `0x` + 40 hex chars and lowercased.
- Nullifiers are validated as `0x` + 64 hex chars and lowercased.
- Registering a new pair writes `{ nullifier, wallet, createdAt }`.
- **Exact replay** (same nullifier and same wallet) returns the existing binding idempotently.
- Same nullifier with a different wallet throws `worldid-reused`.
- Different nullifier with an already bound wallet throws `wallet-reused`.
- `getBinding(wallet)` and `getAllowlist()` are the read helpers used by write auth and feed filtering.

Two backends implement the same `RegistryStore` interface:

- **File backend** (local dev and tests): single-writer promise queue serializes check-and-insert inside one process, and writes go to a temp file then `rename` for atomic replacement. Concurrent duplicate registration produces exactly one winner. This is single-instance only.
- **KV backend** (`createKvRegistryStore`): `HSETNX` on the nullifier hash is the atomic check-and-insert across serverless instances. A second `HSETNX` on the wallet hash records the binding. If the wallet is already taken, the nullifier claim is compensated with `HDEL` so the identity is not permanently orphaned (`wallet-reused`). Reads use `HGET`, and the allowlist uses `HKEYS`.

Key namespaces: `onword:registry:wallets` and `onword:registry:nullifiers`.

### 4. Content on Arkiv

**Schemas** (`lib/arkiv/schemas.ts`):

| Schema tag | Columns |
|---|---|
| `human-forum.posts.v1` | `author` (`addr`, indexed), `postKey` (`str`, indexed), `title` (`str`), `body` (`bytes`) |
| `human-forum.comments.v1` | `postKey` (`str`, indexed), `author` (`addr`, indexed), `body` (`bytes`) |

Schema tags are storage identifiers and are never rendered in the UI or returned in API responses.

**Client** (`lib/arkiv/client.ts`): `rabdi({ accessKey: ARKIV_ACCESS_KEY ?? "" })`, a `publicClient` over `http()`, and a sponsor wallet client built from `SPONSOR_PRIVATE_KEY` (a throwaway testnet key, `0x` prefix normalized). The sponsor pays gas and signs every write.

**Ownership model.** Arkiv entities are owned by whoever signs `createEntity`, so in V1 the **sponsor owns every entity**. The human's bound wallet is stored in the server-set `author` column and is the identity exposed to the UI as `owner`. This is a deliberate decision logged in `LOG.md`: server-side sponsorship gives users a Web2-feel flow without wallets holding gas, while authority is enforced one layer up by the API (signature-authenticated caller, registry binding, and author match). Because anyone can write entities under our schema tag, reads filter by `.ownedBy(sponsorAddress)` and then check the `author` column against the registry allowlist; the `author` attribute is never trusted alone.

**Posts** (`lib/arkiv/posts.ts`):

- Allowed lifetimes: `days` in `{1, 3, 5}` or `hours: 1` (exactly one of the two fields).
- Title max 128 UTF-8 bytes (Arkiv `str` limit). Body max 5 KB (app cap, stricter than Arkiv's 128 KiB `bytes` limit).
- `postKey` is a server-generated random identifier (`<timestamp>-<16 hex chars>`), distinct from the entity key `$key`.
- `createPostEntity` calls `client.createEntity(Posts, values, { expiration })` using `ExpirationTime.fromHours` or `ExpirationTime.fromDays` and returns `{ entityKey, expiresAt, txHash }`.

**Posts management** (`lib/arkiv/manage.ts`):

- `fetchManagedPost` reads an entity directly with `publicClient.getEntity(entityKey, Posts)` and returns `undefined` when absent or wrong schema.
- `assertOwner` requires the authenticated wallet to equal the entity's `author` column **and** to hold a registry binding. Failure is `403`.
- `extendPostEntity` calls `client.extendEntity({ entityKey, expiration })`. In Arkiv a duration counts **from now**, not from the existing expiry; an earlier expiry is rejected. No `permissionlessExtension` flag is set.
- `editPostEntity` calls `client.patchEntity(Posts, entityKey, { set })` with `title` and/or encoded `body`. There is no `updateEntity`; no `readonly` flag is set.

**Comments** (`lib/arkiv/comments.ts`):

- Fixed lifetime: **1 day** (`COMMENT_DAYS = 1`, `ExpirationTime.fromDays(1)`). This was 7 days in the original spec and was reduced to 1 day by task T-027.
- Body must be 1 byte to 5 KB; `postKey` must be non-empty.
- `fetchParentPost` reads the parent by entity key with `getEntity` (thread URLs and comments store the parent's `$key`), checks that `$owner` is the sponsor, that required columns exist, and returns its `expiresAtBlock`.
- Only `POST` and `GET` exist for comments. There are deliberately no edit or extend routes for comments.

**Error mapping:** `EntityMutationError` from the SDK is mapped to a generic `403 forbidden` (or `404 not-found` where appropriate). Raw SDK error messages are never forwarded to clients.

### 5. Feed, cache, and archive

The feed is assembled in `lib/arkiv/feed.ts`.

**Chain read (`fetchLivePosts`):**

- Gets the current block from `publicClient.getBlockTiming()`.
- Selects `$key`, `$owner`, `$expiresAt`, `author`, `postKey`, `title`, `body` from `Posts`.
- Filters `.ownedBy(sponsor)` and orders by `desc("postKey")` (newest first).
- Paginates at 100 rows per page with `limit`/`offset` until a short page returns.
- Decodes `body` cells (supporting `0x` hex strings, plain strings, and byte arrays) and converts `$expiresAt` blocks to ISO timestamps using 2 seconds per block relative to the current block.

**Trust filtering (`splitFeed`):**

- Live posts require `author` (the entity's server-set author column, surfaced to the UI as `owner`) to be in the registry allowlist, and `$expiresAt > currentBlock`.
- When demo open access is on, the allowlist is `null`, meaning every sponsor-owned row is allowed.
- Comment counts are computed per live post with `publicClient.count().from(Comments).ownedBy(sponsor).where(eq("postKey", parentEntityKey))`.

**Excerpts:** each feed card carries a 180-character excerpt made by flattening whitespace and truncating with `...`. The full body is served only by the dedicated thread endpoint.

**Cache (`data/cache.json` or KV key `onword:feedcache:v3`):**

- Cache schema is versioned (`version: 3`). A version mismatch resets the cache to empty once; archived entries repopulate from what the chain still returns.
- KV TTL is 30 days, comfortably longer than the longest 5-day post lifetime.
- **Upsert filter:** only allowlisted authors are ingested into the cache, and rows cached under an older filter are pruned. Unregistered-author rows can never resurface from the archive after expiry.
- **Read-through while indexing lags:** cached unexpired allowlisted rows not yet present in the chain query result are merged into the live section, sorted newest first by `postKey`, without duplicating rows once the index catches up. Malformed cache rows are skipped so one bad entry cannot empty the feed.
- **Write-through on publish:** `POST /api/posts` inserts the freshly created row into the cache immediately so a new post appears on the feed and thread before the chain query index catches up. Cache failures never fail the publish.
- **Archived section:** cached rows whose `expiresAtBlock <= currentBlock`. These are the app's local record of expired posts, because expired Arkiv entities are no longer returned by chain queries. Archived rows pass the same allowlist check and show `commentCount: 0`.

**Thread read (`fetchPostDetail` / `GET /api/posts/[key]`):**

- Validates the key as `0x` + 64 hex chars (`404` otherwise).
- Reads the entity directly with `getEntity` so a just-created post is visible before the query index catches up.
- Requires sponsor ownership, allowlisted author, and an unexpired entity; otherwise returns `404`.
- Returns `{ key, title, body, owner, expiresAt }` where `owner` is the author column.

### 6. Comments

`GET /api/comments?postKey=<entityKey>`:

- Requires `postKey` (`400 bad-request` if missing).
- Queries the last 100 comments for that parent entity key under sponsor ownership, filters them by the registry allowlist (unless demo open access) and by unexpired `$expiresAt`, decodes the body, and derives `expiresAt` from block timing at 2 seconds per block.
- Returns `{ comments: [{ key, author, body, expiresAt }] }`.

`POST /api/comments`:

1. Validates `{ postKey, body }` (types, non-empty key, 1 byte to 5 KB body) and returns `400 bad-request` on failure.
2. Runs the full wallet-signed write auth gate (`403 forbidden` on any failure).
3. Applies the comment throttle **before any chain read** so throttled callers cost nothing; over-limit returns `429 rate-limited`.
4. Resolves the parent post via `getEntity`; missing, wrong owner, or expired returns `404 not-found`; malformed input returns `400 bad-request`. On any failure after the throttle recorded a hit, `releaseSlot` returns the quota slot.
5. Creates the comment with a fixed 1-day expiry and returns `{ entityKey }`. A failed chain write also releases the slot and maps `EntityMutationError` to `403 forbidden`.

### 7. Rate limiting

`lib/arkiv/rateLimit.ts` implements a rolling 24-hour sliding window keyed per wallet, with configurable limit (default 5) and separate quota buckets selected by path name:

- **File backend:** per-path promise queue serializes check-and-record; state is stored in a versioned JSON file via temp file + rename. `releaseSlot` removes the newest hit for compensation after a failed write.
- **KV backend:** `rateHit` Lua script prunes entries older than the window, rejects with `-1` when the count is already at the limit, otherwise records the hit with a TTL; `rateRelease` Lua script drops the newest hit.
- Route paths: comments use `COMMENT_RATELIMIT_PATH` (default `./data/ratelimit-comments.json`). **`POST /api/posts` currently does not call the limiter**; the post quota was removed at user direction after the security audit (see `LOG.md`, entry `post-rate-limit-removed`). `lib/arkiv/rateLimit.ts`, `tests/ratelimit.test.ts`, `tests/posting.test.ts`, and `tests/kv-state.test.ts` still cover the generic limiter.

### 8. Storage backends: files or KV

`lib/store/kv.ts` defines a minimal `KvLike` seam with two implementations: the `@vercel/kv` client adapter (used when KV env vars exist) and an in-memory fake for tests. `resolveKv()` auto-detects production KV when either pair is set:

- `KV_REST_API_URL` + `KV_REST_API_TOKEN` (Vercel KV), or
- `UPSTASH_REDIS_REST_URL` + `UPSTASH_REDIS_REST_TOKEN` (Upstash Redis REST).

When neither pair is set, every store falls back to local files under `data/` (gitignored). File fallbacks are per-instance and single-process; on serverless, configure KV so registry bindings, nonces, rate limits, and the feed cache are shared across instances. The adapter centralizes atomicity in three Lua scripts: compare-and-delete for nonces, sliding-window hit with limit check for rate limiting, and newest-hit removal for compensation. Registry atomicity uses `HSETNX` plus an `HDEL` compensation step.

KV key namespaces:

```text
onword:registry:wallets
onword:registry:nullifiers
onword:feedcache:v3
onword:nonce:<wallet-lowercased>
onword:ratelimit:<bucket>:<wallet-lowercased>
```

## API reference

All error responses share the shape `{ "error": <ApiErrorCode> }` where the code is one of `bad-action`, `verify-failed`, `worldid-reused`, `wallet-reused`, `forbidden`, `not-found`, `rate-limited`, `bad-request`.

| Method | Path | Auth | Request | Success | Errors |
|---|---|---|---|---|---|
| `GET` | `/api/world-config` | none | - | `200 { app_id, rp_id, action, environment, demoOpenAccess }` | `503 bad-request` when unconfigured |
| `POST` | `/api/rp-signature` | none | `{ action }` | `200 { sig, nonce, created_at, expires_at }` | `400 bad-action`; `500 bad-request` when key missing |
| `GET` | `/api/auth/challenge?wallet=<addr>` | none | - | `200 { nonce, expiresAt }` | `400 bad-request` for malformed/missing wallet; `500` on storage failure |
| `POST` | `/api/verify-proof` | wallet signature | `{ idkitResponse, wallet, signature, nonce }` | `200 { ok: true, nullifier }` | `400 verify-failed`; `409 worldid-reused`; `409 wallet-reused` |
| `GET` | `/api/posts` | none | - | `200 { posts: FeedPost[], archived: FeedPost[] }` | `500 bad-request` |
| `POST` | `/api/posts` | signed bound wallet | `{ title, body, days: 1\|3\|5 }` or `{ title, body, hours: 1 }` | `200 { entityKey }` | `400 bad-request`; `403 forbidden` |
| `GET` | `/api/posts/[key]` | none | - | `200 { key, title, body, owner, expiresAt }` | `404 not-found`; `500 bad-request` |
| `POST` | `/api/posts/[key]/extend` | signed bound owner | `{ days: 1\|3\|5 }` or `{ hours: 1 }` | `200 { expiresAt }` (ISO string) | `400 bad-request`; `403 forbidden`; `404 not-found` |
| `POST` | `/api/posts/[key]/edit` | signed bound owner | `{ title?, body? }` at least one | `200 { ok: true }` | `400 bad-request`; `403 forbidden`; `404 not-found` |
| `GET` | `/api/comments?postKey=<entityKey>` | none | - | `200 { comments: [{ key, author, body, expiresAt }] }` | `400 bad-request`; `500 bad-request` |
| `POST` | `/api/comments` | signed bound wallet | `{ postKey, body }` | `200 { entityKey }` | `400 bad-request`; `403 forbidden`; `404 not-found`; `429 rate-limited` |

Write auth headers for the four write routes plus `/api/verify-proof`: `x-wallet`, `x-auth-nonce`, `x-auth-signature`.

Notes:

- `FeedPost` is `{ key, title, excerpt, owner, expiresAt, commentCount, expired }`; `owner` is the shortened/displayable wallet from the entity's `author` column, never the sponsor address.
- `verify-proof` returns the nullifier only to the verifying caller and never logs it.
- The verify route logs only the specific failure reason (for example `signal mismatch`) and never logs the proof, nullifier, or wallet.

## Data model

**Registry binding (server-side, never on chain):**

```json
{
  "nullifier": "0x<64 hex>",
  "wallet": "0x<40 hex lowercased>",
  "createdAt": "ISO-8601"
}
```

Uniqueness is enforced on both `nullifier` and `wallet`. V1 has no usernames. People are shown as shortened wallet addresses.

**Post entity (`human-forum.posts.v1`):**

| Column | Schema type | Notes |
|---|---|---|
| `author` | `addr` indexed | Bound wallet, server-set, never taken from client input |
| `postKey` | `str` indexed | Server-generated `<timestamp>-<hex>`; also used for feed ordering |
| `title` | `str` | Max 128 UTF-8 bytes |
| `body` | `bytes` | Max 5 KB app cap |
| `$owner` | system | Sponsor wallet in V1 |
| `$expiresAt` | system | Block number derived from the chosen lifetime |
| `$key` | system | Entity key used in URLs (`/post/<key>`) and by comments |

**Comment entity (`human-forum.comments.v1`):**

| Column | Schema type | Notes |
|---|---|---|
| `postKey` | `str` indexed | The parent post's entity key (`$key`), not the parent's random `postKey` column |
| `author` | `addr` indexed | Bound wallet, server-set |
| `body` | `bytes` | 1 byte to 5 KB |
| `$owner` | system | Sponsor wallet |
| `$expiresAt` | system | Fixed at 1 day from creation |

**Local files (gitignored, fallbacks when KV is absent):**

- `data/registry.json` - bindings
- `data/nonces.json` (or `NONCE_PATH`) - outstanding wallet challenges
- `data/cache.json` (or `FEED_CACHE_PATH`) - version 3 feed cache with posts, excerpts, owner, `postKey`, and stringified `expiresAtBlock`
- `data/ratelimit-comments.json` (or `COMMENT_RATELIMIT_PATH`) - comment quota hits

## Environment variables

Copy `.env.example` to `.env.local` and fill it in. Never commit real values. Secrets must never be prefixed with `NEXT_PUBLIC_`.

| Variable | Required | Server only | Purpose |
|---|---|---|---|
| `WORLD_APP_ID` | yes for real signup | yes | Developer Portal app id (`app_...`) |
| `WORLD_RP_ID` | yes for real signup | yes | RP id used in the Verify API URL and returned to the widget |
| `RP_SIGNING_KEY` | yes for real signup | **yes** | Hex key used by `signRequest` |
| `WORLD_ACTION_REGISTER` | recommended | yes | Must match the Portal action; default `human-forum-register-v1` |
| `WORLD_ENVIRONMENT` | recommended | yes | `staging` (simulator) or `production`; default `staging` |
| `ARKIV_ACCESS_KEY` | recommended | yes | Arkiv Hub access key; without it the SDK warns and uses the heavily rate-limited public endpoint |
| `SPONSOR_PRIVATE_KEY` | yes | **yes** | Throwaway testnet wallet funded with tGLM from the Arkiv Hub faucet |
| `REGISTRY_PATH` | no | no | Registry file path when KV is off; default `./data/registry.json` |
| `KV_REST_API_URL`, `KV_REST_API_TOKEN` | for serverless | **yes** | Vercel KV shared state |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | alternative | **yes** | Upstash Redis REST shared state |
| `NONCE_PATH` | no | no | Challenge file path; default `./data/nonces.json` |
| `FEED_CACHE_PATH` | no | no | Cache file path; default `./data/cache.json` |
| `COMMENT_RATELIMIT_PATH` | no | no | Comment quota file path; default `./data/ratelimit-comments.json` |
| `DEMO_OPEN_ACCESS` | no (temporary) | **yes** | `true` opens reads and removes the binding requirement on writes; see below |
| `NEXT_PUBLIC_WORLD_APP_ID`, `NEXT_PUBLIC_WORLD_RP_ID`, `NEXT_PUBLIC_WORLD_ACTION`, `NEXT_PUBLIC_WORLD_ENVIRONMENT` | optional | no | Public values for the client widget; `/api/world-config` falls back to these then to server `WORLD_*` values |

Note on paths when KV is on: the `*_PATH` values are ignored for storage, and the rate-limit file basenames still serve as quota bucket names (for example `ratelimit-comments` -> KV key `onword:ratelimit:ratelimit-comments:<wallet>`).

## Temporary demo access

Set `DEMO_OPEN_ACCESS=true` in `.env.local` (and in Vercel Environment Variables, then redeploy) to skip World ID checks while testing. This is a temporary flag (T-035) and must be removed before any real launch.

When enabled:

- Reads (feed, thread detail, comments) skip the registry allowlist and show every sponsor post/comment.
- Writes still require a fresh wallet signature over a server-issued nonce, so every write remains key-attributed. They no longer require a registry binding, so there is no one-wallet-one-human gate.
- `/signup` additionally offers "Continue with wallet only (temporary)" after connecting a wallet.
- `/api/world-config` reports `demoOpenAccess: true`.
- Default is off and fail-closed.

## Setup and running locally

1. Install Node.js 22.10 or newer.
2. `npm install`.
3. Copy `.env.example` to `.env.local` and fill in values:
   - World Developer Portal: `WORLD_APP_ID`, `WORLD_RP_ID`, `RP_SIGNING_KEY`, plus the `NEXT_PUBLIC_WORLD_*` mirrors if desired. Point the client widget environment at `staging` with the World simulator for local work.
   - Arkiv Hub: create an access key (`ARKIV_ACCESS_KEY`) and a throwaway sponsor wallet (`SPONSOR_PRIVATE_KEY`).
4. Fund the sponsor wallet with tGLM at https://hub.arkiv.network/faucet.
5. Verify connectivity with `node --env-file=.env.local scripts/check-rabdi.mjs`. It prints the chain id (expected `7794095`), current block, sponsor address, and tGLM balance, and exits non-zero if funding is missing.
6. `npm run dev` and open http://localhost:3000.
7. For deployment: set the same server variables in Vercel, link a KV store so shared state is configured, set `ARKIV_ACCESS_KEY`, and keep `DEMO_OPEN_ACCESS` off for any real use.

Scripts in `package.json`:

| Script | Command |
|---|---|
| `npm run dev` | `next dev` |
| `npm run build` | `next build` |
| `npm run start` | `next start` |
| `npm test` | `vitest run` |
| `npm run typecheck` | `tsc --noEmit` |

## Testing and verification

`vitest run` uses Node environment and an `@` alias to the repo root (`vitest.config.ts`). Current suite: **82 tests across 12 files**.

| File | Coverage |
|---|---|
| `tests/registry.test.ts` | Binding CRUD, duplicate codes, normalization, invalid formats, concurrent duplicate registration, idempotent replay, allowlist |
| `tests/verify.test.ts` | Happy-path binding, tampered signal, missing `signal_hash`, environment mismatches, action mismatch, reused nullifier/wallet, failed verify, wallet signature required and wrong key |
| `tests/auth-challenge.test.ts` | Nonce issue/use-once, wrong wallet, expiry, cross-wallet nonce, write auth accept/reject, replay rejection, unbound wallet rejection |
| `tests/posting.test.ts` | Generic rate limiter window behavior, post input validation including 1-hour lifetime |
| `tests/ratelimit.test.ts` | Serialized concurrent hits, slot release compensation |
| `tests/posts-route.test.ts` | Missing/unbound wallet, unsigned bound wallet, bad days, oversize body (mocks chain writes) |
| `tests/manage-route.test.ts` | Extend and edit reject bound wallets without a signature |
| `tests/comments.test.ts` | Comment input validation |
| `tests/comments-route.test.ts` | Missing/unbound/unsigned wallet, 6th comment returns `429` |
| `tests/feed.test.ts` | Allowlist filtering, spoof hiding (live and archived), read-through while index lags, dedupe, cache round trip and version reset, archived transition, excerpt truncation, body cell decoding, malformed-row tolerance, demo null allowlist |
| `tests/kv-state.test.ts` | KV-backed registry, nonce, rate limit, and cache behavior with an in-memory fake, including orphan compensation |
| `tests/demo-access.test.ts` | Signed unbound wallet allowed in demo mode; bad signature and malformed wallet still rejected |

Route tests use real Ed25519-style wallet signatures generated in-test (viem accounts), a temporary registry/nonce path, and mocked `fetch` / Arkiv clients. No test sends real transactions or calls the real World ID API.

Manual verification steps historically proven live on Rabdi (see `LOG.md` and `README` history):

- Chain connectivity and sponsor funding.
- Schema writes with transaction receipts and explorer links.
- Allowlist feed hiding a schema-tag entity written from an unregistered author.
- Every `403`/`404` path for posts, comments, extend, and edit with zero unintended chain writes.
- Log entry T-018 records a user-confirmed fresh-identity round trip (signup, duplicate 409s, post, comment, extend, non-owner 403, 6th-post 429) with no transaction hashes captured. The audit's `NV-2` still lists independent simulator end-to-end verification as externally blocked.

## Probe scripts

These are small standalone `.mjs` scripts that mirror the TypeScript paths for live chain checks. They read env values with `node --env-file=.env.local` and spend a small amount of sponsor tGLM where they write.

| Script | Purpose |
|---|---|
| `scripts/check-rabdi.mjs` | Read-only: prints chain id, current block, sponsor address, tGLM balance; exits if unfunded |
| `scripts/probe-create.mjs` | Writes one clearly marked 1-day post from an unregistered probe wallet so it cannot appear in the allowlisted feed; prints entity key, expiry block, tx hash and explorer link; waits for the receipt |
| `scripts/probe-comment.mjs [postKey]` | Writes one 1-day comment on a probe post and counts comments on the parent |
| `scripts/probe-feed.mjs` | Read-only: runs the feed query shape and prints row count and sample entities plus a comment count |

## Frontend and design system

The UI has five screens, all client-rendered (`"use client"`), consuming the API contracts from `lib/types.ts`:

- **`/`** - Landing. Wallet-aware CTAs: a bound visitor sees "Go to the feed" and "New post"; an unbound visitor sees "Read the feed" and "Verify to participate".
- **`/signup`** - Connect injected wallet, permanent-lock warning ("This lock is permanent and cannot be changed"), Verify with World ID button, IDKit widget, inline errors for already-bound states, and the temporary wallet-only button under demo access. The `world-config` endpoint drives widget metadata; an unconfigured state renders a clear message instead of a broken button.
- **`/feed`** - Live post cards (title, 180-character excerpt, countdown, comment count), archived cards under an "Archived" heading, visitor banner for unbound readers, loading skeleton, empty state, and error alert. "New post" appears only when a wallet is stored locally.
- **`/post/new`** - Title field with live UTF-8 byte counter (128 limit), body textarea with byte counter (5120 limit), lifetime pills for 1 hour / 1 day / 3 days / 5 days (default 3 days), a note that extending is possible while live, inline error alert, and publish button that redirects to the new thread.
- **`/post/[key]`** - Loads from the feed first, checks the archived list, falls back to the direct thread endpoint while the chain index lags, and shows a not-found state if none match. Shows title, countdown, body, owner-only Edit (in-place title/body inputs with Save/Cancel) and owner-only Lifetime section (+1h / +1d / +3d / +5d and Extend). Comments are listed with countdowns; copy states "Comments are fixed at 1 day and cannot be edited." A comment box appears for stored wallets and a verify link for visitors.

Client wallet state lives in `localStorage` under `human-forum.wallet`. `app/lib/wallet.ts` provides connect, challenge fetch, `personal_sign` signing, signed header construction, `shortWallet`, and `countdownTo` formatting. The shared `SiteHeader` shows the lotus logo, opens a profile dropdown with the full address, copy confirmation, and disconnect when a wallet is stored, and re-reads local storage on route changes.

Styling is Tailwind v4 with `@theme` tokens in `app/globals.css`: JetBrains Mono everywhere, black ink on white paper (`#000`/`#fff`), a single `14px` card radius, `.btn-press` active scale feedback, `.card-lift` hover transform, and a `prefers-reduced-motion` guard. Icons come from Phosphor only. Headers set `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `X-Frame-Options: SAMEORIGIN` in `next.config.mjs`; HSTS and CSP are left as deploy-time decisions because the World ID widget flow must be retested against any CSP.

The V2 reskin plan (strict black-and-white inverse theme toggle, header refinements) is documented in `docs/superpowers/plans/2026-11-06-v2-ui-pass.md` and has not been executed; the current UI has no dark mode toggle.

## Security posture

**Secrets.** `RP_SIGNING_KEY`, `ARKIV_ACCESS_KEY`, `SPONSOR_PRIVATE_KEY`, and KV tokens live only in server env. No `NEXT_PUBLIC_` variable carries a secret. `.env.local` and the `data/` directory are gitignored. `/api/world-config` returns only public identifiers.

**Authentication and authorization.**

- Identity binding requires both a valid World ID proof and a fresh wallet signature over a server nonce. The signal hash must match the lowercased wallet on every response, the environment and action must match exactly, and omitted fields fail closed.
- Every write requires a bound wallet (except demo mode) plus a valid unconsumed nonce signature. Nonces are single-use, 10 minutes, and consumed atomically in KV.
- Extend and edit require the caller's wallet to equal the entity author column and to hold a registry binding. Comments have no edit or extend route at all.
- Any failure on the write gate returns the same generic `403` and the verify route returns a generic `400 verify-failed`; specific reasons are logged server-side without proofs, nullifiers, or wallets.

**Read trust.** Feed, thread, comments, and counts all filter by `.ownedBy(sponsorAddress)`. The registry allowlist is checked against the server-set author column. Unregistered-author entities written with the project schema tag are hidden from live, archived, cache ingestion, thread detail, and comment lists. The sponsor address is never displayed.

**Abuse controls.** Comment creation is throttled to 5 per rolling day per wallet before any chain read, with compensation on failed writes so quota is not burned. Post submission currently has no route-level throttle (see deviations). Request body sizes and lifetimes are validated server-side, not only in the browser.

**Error hygiene.** SDK mutation errors map to generic statuses; stack traces, file paths, and env values are not returned. HTML rendering uses React escaping; there is no `dangerouslySetInnerHTML`.

**Audit history.** `security-audit/` preserves the run-2 audit at commit `e351be5` (source snapshot before the fixes below). That snapshot found two HIGHs:

- Write routes authenticated solely through a self-claimed `x-wallet` header (fixed by T-021/T-023: server-issued nonce challenges and per-write wallet signatures on all write routes, plus tests).
- Signup could bind an arbitrary pasted wallet without ownership proof, with fail-open signal/action gates (fixed by T-021/T-022/T-023: injected-wallet-only signup, wallet signature before `register()`, fail-closed signal and action checks, plus tests).

It also found a MEDIUM (comments had no throttle; fixed with the 5/day comment quota and slot release in T-020) and LOWs (archived allowlist drift, comment count scope, quota burned on failed writes; fixed in T-020/T-025). Re-audit T-030 verified the fixes and confirmed no secrets, schema tags, or nullifiers in built client bundles. Three items remain listed as needing external validation in `security-audit/NEEDS-VALIDATION.md`: RP key correctness against World-side trust (NV-1), the simulator end-to-end round trip (NV-2), and production deployment controls such as TLS, CSP, and single-instance or KV topology (NV-3).

## Contract deviations from PROMPT.md

The code has intentionally drifted from parts of the original spec. These changes are recorded in `LOG.md` and `TIMELINE.md`; the original spec in `PROMPT.md` was not rewritten.

| Spec in `PROMPT.md` / `AGENTS.md` | Current code |
|---|---|
| Post lifetimes `days` in `{1, 7, 30}` | `days` in `{1, 3, 5}` or `hours: 1` |
| Comments fixed at 7 days | Comments fixed at **1 day** (`COMMENT_DAYS = 1`) |
| 5 posts per day per bound wallet | **No post-level throttle** in `POST /api/posts`; only comments are throttled at 5/day |
| Feed filters by `ownedBy(allowlist)` | Sponsor owns all entities; feed filters `.ownedBy(sponsor)` and checks the author column against the registry allowlist |
| "Archived" cards may have separate cache behavior | Cache version 3 includes excerpts, read-through live rows while the index lags, write-through on publish, and strict allowlist checks on archived rows |
| Brand name Human-Only Forum | Renamed to **On-Word** throughout the UI and docs |

## Known limitations

- **Comments are UI-frozen only, not cryptographically frozen.** The entity owner (the sponsor key holder) can always patch comments through raw RPC. The app simply provides no route or UI to do so.
- **Expiration means disappearance from queries, not archival.** Expired Arkiv entities are not returned by chain queries and Arkiv emits no expiry event. The visible archive is the local `data/cache.json` (or KV feed cache), not chain history. If the cache is lost or reset, archived cards disappear.
- **Key loss means permanent lockout.** The World ID to wallet binding cannot change in V1. There is no recovery or unbind flow.
- **No post rate limit right now.** The generic limiter remains and comments are throttled, but rapid posts are currently not capped at the route layer.
- **Signup requires an injected wallet.** There is no address-paste fallback and no WalletConnect or mobile native flow.
- **The challenge endpoint issues nonces for any well-formed address**, including unbound ones, because signup needs it. Issuance alone grants nothing without a valid signature.
- **File fallbacks are single-instance.** Without KV env vars, the registry, nonce, rate-limit, and cache stores are per-process files with serialized writes; serverless deployments need KV for consistent state.
- **No pagination in the comment list.** `GET /api/comments` returns at most 100 rows for a parent post.
- **Arkiv query constraints shape the feed.** Only indexed columns can be filtered; `bytes` bodies are not indexed, so there is no search. Feed reads paginate at 100 rows per page and ordering is by `postKey` recency.
- **The post rate limit tests and library are broader than the route wiring.** `lib/arkiv/rateLimit.ts` and `tests/posting.test.ts` still describe a 5/day post behavior that the route no longer calls.
- **Simulator round trip evidence is user-reported.** The log records confirmation without transaction hashes, and the audit flags independent simulator verification as blocked (NV-2).
- **Demo open access must not ship.** `DEMO_OPEN_ACCESS=true` removes the human-uniqueness gate on writes and the allowlist on reads.
- **Staging simulator only.** No mainnet, no mobile native app, no production CSP/HSTS configured in the repository.

## V2 roadmap

Ideas captured in `arkiv/reach.md`, `README`, and planning docs for the next version:

1. **Usernames:** opt-in handles mapped to bound wallets, kept in the registry and never written to Arkiv entities.
2. **Per-user entity ownership:** move toward `changeOwnership` so posts can be owned by user wallets and writes can become user-signed as account UX allows.
3. **Moderation:** community flagging with transparent resolution.
4. **UI reskin:** the black-and-white inverse theme and shared header pass described in `docs/superpowers/plans/2026-11-06-v2-ui-pass.md`.
5. **Remove temporary demo access** and restore a post-level abuse cap if needed.

## Documentation map

| File | What it is |
|---|---|
| `README.md` | This document: current implementation reference |
| `PROMPT.md` | Original product spec and build order (source contract; some sections now superseded, see deviations) |
| `AGENTS.md` | Multi-agent operating manual, ownership lanes, workflow rules |
| `TIMELINE.md` | Task board with acceptance evidence for T-001 through T-035 |
| `LOG.md` | Append-only chronological log of decisions, pushes, fixes, blockers, and evidence |
| `docs/superpowers/plans/2026-11-06-v2-ui-pass.md` | Planned V2 UI reskin (unimplemented) |
| `arkiv/why-arkiv.md`, `arkiv/how-you-use-arkiv.md`, `arkiv/reach.md`, `arkiv/friction.md` | Design essays and Arkiv ecosystem feedback; written during design, so status notes may predate the final implementation |
| `security-audit/REPORT.md` | Run-2 security audit at a pre-fix snapshot |
| `security-audit/FINDINGS-DETAIL.md`, `findings.json`, `coverage-ledger.json` | Detailed findings and coverage evidence from that audit |
| `security-audit/NEEDS-VALIDATION.md` | Externally blocked verification items (NV-1, NV-2, NV-3) |
| `security-audit/architecture.md` | Trust boundary model at the audit snapshot |
| `.env.example` | Documented environment template |

---

Built as a prototype on the Arkiv Rabdi testnet. One verified human, one locked wallet, posts that keep their word about time.
