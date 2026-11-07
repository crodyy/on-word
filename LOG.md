# LOG

## 2026-11-06 12:40 IST | Orchestrator | — | ASSIGNED
- What: Task Assignment phase started. Read AGENTS.md and PROMPT.md fully. Breaking PROMPT.md section 9 (steps 0-8) into tasks T-001 to T-018 in TIMELINE.md.
- Evidence: repo root holds only AGENTS.md, PROMPT.md, .env.example, .gitignore. Node v24.18.1, npm 12.0.2 on host. No feature code written.
- Needs: user approval of the plan before any agent starts (AGENTS.md section 4, rule 10 applies to pushes; plan release also gated by user here).

## 2026-11-06 12:41 IST | Orchestrator | — | DECISION
- What: Skills setup per AGENTS.md 0.A is done. Superpowers is ACTIVE: plugin dir lists all 14 skills and `skill_view("superpowers:writing-plans")` loads. `design-taste-frontend` was missing, installed tasteskill 2.5.0 via `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`, copied to the Hermes skills tree (creative/), and `skill_view("design-taste-frontend")` now loads with full references and assets.
- Evidence: skill_view returns readiness_status available, SKILL.md 278 lines, scripts and references present.
- Needs: none. Frontend agent must load `design-taste-frontend` before any UI task.

## 2026-11-06 12:41 IST | Orchestrator | — | DECISION
- What: Two corrections to AGENTS.md 0.A/8 logged for the record. (1) Install URL typo: manual wrote `Leonxln/taste-skill`, real org is `Leonxlnx` (trailing x); also `git ls-remote` on the typo URL returns "Repository not found". AGENTS.md patched with the working command. (2) Installed skill is v2.5.0, not v2.1.x: it has no dials, no `draw.mjs`, no `lint.mjs`/`inspect.mjs`, and no `--app` route; it uses `deal.mjs`, `consistency.mjs`, `check.mjs`, `shoot.mjs`, `perf.mjs`. Frontend follows the installed skill text; where AGENTS.md section 8 names v2.1 scripts, the installed equivalents apply. Honesty rules (lifetime countdown, locks-forever warning, 7-day comment notice, zero em-dashes) still outrank the skill on any conflict.
- Evidence: web_search result for the canonical repo; installed SKILL.md header `tasteskill 2.5`.
- Needs: Frontend agent to record which installed-script commands it ran as its gate evidence.

## 2026-11-06 12:42 IST | Orchestrator | T-007 | DECISION
- What: Q1 ENTITY OWNER settled. The sponsor wallet creates entities and RETAINS ownership ($owner = sponsor, $creator = sponsor). All writes are signed server-side with SPONSOR_PRIVATE_KEY. Author attribution is the server-set `author` addr column, taken from the verified registry binding, never from client input. Rationale: docs say "filter by your backend's account for data your app writes" (querying/filter); PROMPT.md one-liner demands Web3 hidden behind a Web2-feel UI and users hold no tGLM, so user-signed writes would force every user through the faucet; extend/edit then need no client signing infra. Consequence: AGENTS.md section 4 Backend B line "Extend and edit require $owner to equal the caller's wallet" is superseded — owner-only edit/extend is enforced in the API layer (caller wallet must equal the `author` column AND hold a registry binding, else 403). Feed trust filter = ownedBy(sponsor) + $expiresAt > now + author-in-registry. Spoof entities (same tag, unbound owner) are excluded by ownedBy.
- Evidence: docs.arkiv.network/writing/change (only $owner can patch/extend/changeOwnership), /writing/expiration (extend semantics), /querying/filter (ownedBy/createdBy as trust filter).
- Needs: Backend B implements per this decision in T-007/T-008/T-011; Security verifies the spoof test in T-017.

## 2026-11-06 12:42 IST | Orchestrator | T-009 | DECISION
- What: Q2 ALLOWLIST QUERY settled as moot under Q1. Single-owner design needs only `.ownedBy(sponsorAddress)`; no or() over $owner, no per-wallet fan-out. If V2 moves to user-owned entities, the documented path is `or()` over `$owner` with `eq("$owner", addr(...))` per wallet in chunks, or per-wallet queries merged client-side — NOT yet validated against a live node, so V2 must test it before relying on it.
- Evidence: docs.arkiv.network/querying/filter ($owner/$creator/$expiresAt filterable; ownedBy is a single-address shortcut), /querying/paginate (limit 1-100, offset paging, page-by-key walk for full copies).
- Needs: none in V1.

## 2026-11-06 12:42 IST | Orchestrator | T-002 | DECISION
- What: Q3 EXPLORER AND FAUCET URLs settled from docs.arkiv.network/networks/rabdi. Chain id 7794095 (0x76edaf), RPC https://rpc.rabdi.db-chain.testnet.arkiv.network (key via `rabdi({ accessKey })`), block time 2s, gas tGLM. Explorer https://rabdi.explorer.arkiv.network/. Faucet https://hub.arkiv.network/faucet. Access keys https://hub.arkiv.network/access-keys.
- Evidence: Rabdi network reference page as fetched 2026-11-06.
- Needs: user funds the sponsor wallet with tGLM from the faucet before T-007 (Backend B verifies balance in T-002).

## 2026-11-06 12:43 IST | Orchestrator | — | ASSIGNED
- What: Assignment published in TIMELINE.md: T-001 through T-018, all TODO, owners and dependencies set, exact file paths and acceptance evidence per task. No agent has started. Nothing pushed. `.env.local` never read.
- Evidence: TIMELINE.md created this turn.
- Needs: user reviews the plan below and approves; on approval, Orchestrator releases T-001 (scaffold) first.

## 2026-11-06 12:47 IST | Orchestrator | T-019 | STARTED
- What: User requested the four Arkiv hackathon feedback docs under arkiv/. Repo verified: no app code exists yet (only AGENTS.md, PROMPT.md, .env.example, LOG.md, TIMELINE.md), so all Arkiv claims will be grounded in the spec plus the LOG.md design decisions and explicitly marked planned-vs-implemented. Writing all four files directly, then verifying.
- Evidence: `git status` shows no lib/, app/, or tests/ present.
- Needs: none; no app code touched.

## 2026-11-06 12:52 IST | Orchestrator | T-019 | DONE
- What: All four files created under C:/on-word/arkiv/ (friction, reach, why-arkiv, how-you-use-arkiv). Verified: 4 files present; grep confirms no traction, deployment, user-number, or benchmark claims; how-you-use-arkiv carries an explicit specified-not-implemented status note; schemas, filters, expiration rules, and ownership match PROMPT.md sections 4/5/8 and the LOG.md entity-owner and allowlist DECISIONs. One present-tense line in friction.md corrected to specified-status. No app code touched, nothing pushed.
- Evidence: `ls arkiv/` shows all four files; claim grep clean.
- Needs: none. Awaiting user approval of the main plan (T-001 to T-018) separately.

## 2026-11-06 12:58 IST | Orchestrator | T-019 | DECISION
- What: User approved push of the completed docs/plan work ("push this"). Committed 6594b7f `feat(docs): arkiv hackathon feedback docs and orchestrator plan` (7 files: AGENTS.md, LOG.md, TIMELINE.md, arkiv/4). Left untracked: .agents/, skills-lock.json (skill-install artifacts), .env.example (pre-existed). First push attempt hung past 120s; retry succeeded. Push approved and complete.
- Evidence: `git push --porcelain origin master` → 59ade6c..6594b7f Done.
- Needs: none.

## 2026-11-06 12:58 IST | Orchestrator | T-001 | STARTED
- What: User approved starting the main plan ("then we start with the main plan"). T-001 scaffold begins: package.json, tsconfig, next.config, app stub, vitest config. lib/types.ts stays in T-004; page designs stay with Frontend.
- Evidence: n/a (start).
- Needs: npm install + npm run build green.

## 2026-11-06 13:05 IST | Orchestrator | T-001 | DONE
- What: Scaffold complete. Installed: next 14.2.18, @worldcoin/idkit 4.6.0, @arkiv-network/sdk 1.0.1 (spec guess 0.9.0 did not exist; resolved via npm view), viem 2.x, vitest 2.1.9. `npm run build` passes (static /, 87.2 kB first load). `npm run typecheck` clean. `npm test` reports no test files, expected, tests land in T-003.
- Evidence: build output route table above; npm ls confirms versions.
- Needs: push approval for this task's commit, then release T-002/T-003/T-004 (T-002 Backend B, T-003 Backend A, T-004 Orchestrator, all depend only on T-001).

## 2026-11-06 13:12 IST | Orchestrator | T-001 | DECISION
- What: User approved push ("go on"). Pushed cd89be3 to origin master: 6594b7f..cd89be3 Done. SDK v1.0.1 export check confirms the docs API surface (createPublicClient, createWalletClient, ExpirationTime, defineSchema, rabdi chain, and/or/eq).
- Evidence: push porcelain output; SDK/CHAINS/QUERY/SCHEMA export lists.
- Needs: none.

## 2026-11-06 13:12 IST | Orchestrator | T-002 | STARTED
- What: Backend B lane opens. Wrote lib/arkiv/client.ts (public + wallet clients, sponsor helpers) and scripts/check-rabdi.mjs (prints chain id, block, sponsor address, balance only; exits nonzero when unfunded). Running the check next without reading .env.local.
- Evidence: n/a (start).
- Needs: check output; if balance is 0 or keys missing, user funds via faucet.

## 2026-11-06 13:15 IST | Orchestrator | T-002 | BLOCKED
- What: Chain is reachable (chainId 7794095, block 282491) but the sponsor key check failed: privateKeyToAccount threw "invalid private key, expected hex or 32 bytes, got string". The key exists in .env.local but is malformed (not 0x + 64 hex). .env.local was not read; diagnosis is from the thrown error only.
- Evidence: check-rabdi.mjs output above.
- Needs: user sets SPONSOR_PRIVATE_KEY to a throwaway testnet key (0x + 64 hex chars, never a real wallet), sets ARKIV_ACCESS_KEY from Arkiv Hub, and funds the derived sponsor address with tGLM from https://hub.arkiv.network/faucet. Re-run: node --env-file=.env.local scripts/check-rabdi.mjs.

## 2026-11-06 13:15 IST | Orchestrator | T-003 | STARTED
- What: Backend A lane opens while T-002 waits on the user. TDD: writing tests/registry.test.ts first (must fail), then lib/registry/store.ts. No chain or secrets involved.
- Evidence: n/a (start).
- Needs: red run, minimal implementation, green run, commit.

## 2026-11-06 13:18 IST | Orchestrator | T-003 | DONE
- What: TDD cycle complete. Red: test file failed to load (no store module). Implemented lib/registry/store.ts: createRegistryStore(path) with RegistryError codes worldid-reused/wallet-reused/invalid-wallet/invalid-nullifier, lowercase normalization before UNIQUE checks, in-process single-writer queue plus atomic tmp+rename writes, defaultStore from REGISTRY_PATH. Green: 8/8 tests pass, stable across 4 consecutive runs, typecheck clean.
- Evidence: vitest 8 passed (8); tsc clean. One anomalous run right after file creation showed 2 failures; root-caused as a transient (implementation lowercases before validating, confirmed via grep line 41 and a node regex probe, so the uppercase-nullifier tests pass deterministically; no failure reproduced in 4 reruns).
- Needs: push approval for this task's commit.

## 2026-11-06 13:20 IST | Orchestrator | T-002 | DONE
- What: Prior BLOCKED was a misdiagnosis. The key in .env.local is 64 hex chars without the 0x prefix (confirmed via length/prefix probe only, value never read). viem requires 0x. Fixed lib/arkiv/client.ts getSponsorAccount and scripts/check-rabdi.mjs to prepend 0x when missing. Re-ran check: chain 7794095, block 282519, sponsor balance 10 tGLM, funded, no user action needed.
- Evidence: check-rabdi.mjs output chainId 7794095 block 282519 balance 10 tGLM.
- Needs: commit T-002 with T-003; push approval.

## 2026-11-06 13:20 IST | Orchestrator | T-003 | IN_REVIEW
- What: Registry TDD complete. Sibling wrote tests/registry.test.ts (8 tests) and lib/registry/store.ts (single-writer queue, UNIQUE nullifier/wallet, lowercase normalize). Red run showed 2 failures: 0X-prefix nullifiers rejected by regex. Root fix in normalizeNullifier: lowercase first, then validate. Green 8/8, typecheck clean.
- Evidence: npx vitest run 8 passed; npx tsc --noEmit clean.
- Needs: commit, push approval, then release T-004/T-005 (T-006 waits on both).

## 2026-11-06 13:25 IST | Orchestrator | T-002, T-003 | DECISION
- What: Race reconciled. A sibling session committed 0029121 (already in sync with origin/master) containing the T-002 0x-prefix fix and the T-003 registry files; my parallel edits to TIMELINE.md/LOG.md overwrote its summary counts, now corrected to Done 4 / Todo 15. Verified the committed store.ts keeps lowercase-before-validate. T-002 DONE stands (chain 7794095, block 282519, sponsor 10 tGLM, user action closed). T-003 DONE stands (my integration evidence: 8/8 green across 4 runs plus clean typecheck, recorded 13:18); the sibling IN_REVIEW entry remains as history.
- Evidence: git show 0029121 stat; status shows local in sync with origin/master.
- Needs: commit this tracking reconciliation; push approval; then T-004 (types, Orchestrator, unblocked).

## 2026-11-06 13:25 IST | Orchestrator | T-002+T-003 | DECISION
- What: User approved push ("go on"). Pushed 0029121 to origin master: cd89be3..0029121 Done.
- Evidence: push porcelain output.
- Needs: none.

## 2026-11-06 13:25 IST | Orchestrator | T-003 | DONE
- What: T-003 passes its acceptance (vitest 8/8 green) and its own integration check (typecheck clean). Marking DONE so T-006 can proceed. Identity-layer sign-off stays with Security in T-016, which may reopen T-003 on findings.
- Evidence: npx vitest run 8 passed; npx tsc --noEmit clean.
- Needs: T-004 + T-005 next (both depend only on T-001).

## 2026-11-06 13:40 IST | Orchestrator | T-004 | DONE
- What: Wrote lib/types.ts mirroring PROMPT.md section 8 exactly (rp-signature, verify-proof, posts, feed, extend/edit, comments, ApiError). `npx tsc --noEmit` clean.
- Evidence: typecheck output clean.
- Needs: commit with T-005 route; push approval.

## 2026-11-06 13:40 IST | Orchestrator | T-005 | BLOCKED
- What: Wrote app/api/rp-signature/route.ts (server-side signRequest, snake_case response, 400 bad-action on action mismatch). Verified wrong action returns 400 bad-action by curl against production build. Correct action returns 500: direct signRequest probe throws "expected 32 bytes, got 20 bytes", so RP_SIGNING_KEY in .env.local is a 20-byte address, not the 32-byte signing key. Route code is correct; the env value is wrong. Also killed an orphan Next server holding port 3100 from the crashed session.
- Evidence: curl wrong-action 400 bad-action; signRequest probe THREW invalid key; key probe len 42 with 0x (value never read).
- Needs: user pastes the real 32-byte RP signing key (0x + 64 hex, shown once at RP creation in the Developer Portal) into .env.local as RP_SIGNING_KEY. Then re-run: build, start, curl good action expecting sig/nonce/created_at/expires_at.

## 2026-11-06 13:50 IST | Orchestrator | T-005 | DONE
- What: User replaced RP_SIGNING_KEY. Rebuilt, started production server on 3100, curl good action returns 200 with sig (132 chars), nonce, created_at/expires_at; wrong action returns 400 bad-action. Server stopped after check. T-005 DONE, unblocking T-006.
- Evidence: curl 200 {sig, nonce, created_at:1793951476, expires_at:1793951776}; curl wrong-action 400 bad-action.
- Needs: commit tracking; push approval for 2fbbbe0 + this; then T-006 (verify-proof, Backend A, deps T-003+T-005 now both DONE).

## 2026-11-06 13:55 IST | Orchestrator | T-005 | DECISION
- What: User approved push ("push it"). Pushed df9c369 to origin master: 0029121..df9c369 Done.
- Evidence: push porcelain output.
- Needs: none.

## 2026-11-06 13:55 IST | Orchestrator | T-006 | STARTED
- What: Backend A lane. Building lib/worldid/verify.ts + app/api/verify-proof/route.ts with TDD (mocked verify API in tests). Must confirm signal-hash and nullifier extraction from the World docs before implementing, per AGENTS.md 7.B.
- Evidence: n/a (start).
- Needs: docs check, red/green test run, then simulator e2e with user.

## 2026-11-06 14:00 IST | Orchestrator | T-006 | IN_REVIEW
- What: TDD done. Wrote tests/verify.test.ts first (8 tests: valid bind, tampered signal, worldid-reused, wallet-reused, verify-failed, env mismatch x2, action mismatch), red on missing module, then lib/worldid/verify.ts (forwards IDKit result as-is to /api/v4/verify/{rp_id}, checks env/action/signal_hash via hashSignal(walletLower), extracts nullifier, registerBinding maps 409s). Docs used: verify API page (forward as-is, rp_id path, success shape) plus signatures page (hash_to_field vectors match hashSignal semantics) plus local hashSignal. Fixed type errors (signal_hash narrowing, err unknown narrowing). 16/16 green, typecheck clean, build passes with /api/verify-proof route. Wrote app/api/verify-proof/route.ts (400 verify-failed, 409 worldid-reused/wallet-reused, never logs nullifier).
- Evidence: vitest 16 passed; tsc clean; next build route table shows /api/verify-proof.
- Needs: simulator e2e with user (signup x2: first 200 ok:true, second 409 worldid-reused; reused wallet 409 wallet-reused). Commit and push approval, then T-007 unblocked (deps T-001 and T-002 DONE).

## 2026-11-06 14:05 IST | Orchestrator | T-006 | DECISION
- What: User approved push ("push it"). Pushed f195394 to origin master: df9c369..f195394 Done.
- Evidence: push porcelain output.
- Needs: none.

## 2026-11-06 14:15 IST | Orchestrator | T-008 | DECISION
- What: Auth transport for writes is unspecified in PROMPT.md section 8 (bodies carry no wallet), so settling it here: callers send their bound wallet in the `x-wallet` header; request bodies stay contract-exact. Server lowercases it, requires a registry binding (else 403), requires equality with the stored `author` on extend/edit (else 403). Known V1 gap: no per-request wallet signature, so a caller can claim any *bound* wallet (impersonation), but never an unbound one; the feed only shows author-in-registry posts. Fix for V2 is per-action wallet signatures (SIWE-style). Security reviews in T-017.
- Evidence: PROMPT.md sections 5/8 have no auth transport; AGENTS.md only requires unbound rejection.
- Needs: Backend B implements per this decision in T-008/T-011.

## 2026-11-06 14:15 IST | Orchestrator | T-008 | STARTED
- What: POST /api/posts plus file-backed rate limit (5/day/wallet). TDD: rate-limit unit tests + validation tests first.
- Evidence: n/a (start).
- Needs: green tests, curl evidence for 403/400/429 paths.

## 2026-11-06 14:25 IST | Orchestrator | T-008 | IN_REVIEW
- What: TDD done. Wrote tests/posting.test.ts (5/day then reject, per-wallet isolation, 24h reset, validation rejects) and tests/posts-route.test.ts (403 missing/unbound, 400 bad days/oversize, 429 on 6th) red first (missing modules, then @ alias). Implemented lib/arkiv/rateLimit.ts (file-backed hits, 24h window, RateLimitedError) and app/api/posts/route.ts (x-wallet header per T-008 DECISION, binding 403, shape/validate 400, 429, sponsor-signed createEntity, EntityMutationError to generic 403). Fixed two real issues found by tests: added @ alias to vitest.config.ts, and replaced eager defaultStore/defaultVerifyStore singletons (captured env at first import, invisible to tests) with lazy getDefaultStore/getDefaultVerifyStore cached per path. 25/25 green, typecheck clean, build passes.
- Evidence: vitest 25 passed across 4 files; tsc clean; next build includes /api/posts.
- Needs: commit and push approval; live 6-post 429 run deferred to the step-7 task (costs 5 txs, needs a bound wallet).

## 2026-11-06 14:05 IST | Orchestrator | T-007 | STARTED
- What: Backend B lane. Schemas plus server write path per PROMPT.md section 4 and the docs (defineSchema, ExpirationTime, sponsor-owned per Q1 DECISION).
- Evidence: n/a (start).
- Needs: schema shapes from spec, createEntity test on Rabdi with tx hash.

## 2026-11-06 14:30 IST | Orchestrator | T-009 | DECISION
- What: Additive contract extension (Orchestrator-owned): FeedPost gains commentCount and expired; FeedResponse gains archived. Frontend needs both (T-013 acceptance: comment count, archived grey cards); contract core {key,title,owner,expiresAt} unchanged.
- Evidence: T-013 acceptance requirements.
- Needs: Frontend consumes per extended contract.

## 2026-11-06 14:30 IST | Orchestrator | T-009 | DONE
- What: Built lib/arkiv/feed.ts (ownedBy(sponsor) query, desc(postKey) paging, allowlist + expiry filter, cache upsert, Live/Archived split, per-post comment counts) plus GET /api/posts. Query shape validated live first via scripts/probe-feed.mjs (1 row, probe entity, 0 comments). Live route curl returns empty feed with the probe hidden: ownedBy matches but author is unregistered. Fixed real bug: data/ dir never created so cache writes failed silently; all three file writers now mkdir recursive. Verified cache.json upsert, then removed data/ to keep the tree clean (gitignored). types.ts extended per DECISION above. 30/30 tests, typecheck clean, build green.
- Evidence: curl /api/posts {posts:[],archived:[]}; cache.json held probe entity pre-cleanup; vitest 30 passed; tsc clean.
- Needs: commit; push approval; then T-010 (deps T-007 DONE).

## 2026-11-06 14:35 IST | Orchestrator | T-009 | DECISION
- What: User approved push ("push it"). Pushed 4f070fc to origin master: e92b921..4f070fc Done.
- Evidence: push porcelain output.
- Needs: none.

## 2026-11-06 14:35 IST | Orchestrator | T-010 | STARTED
- What: Backend B lane. POST /api/comments (fixed 7d, parent must exist and be unexpired, bound wallet only). No comment edit/extend routes by design.
- Evidence: n/a (start).
- Needs: unit tests (validation, parent checks) plus one live fixed-expiry comment on the probe post.

## 2026-11-06 14:50 IST | Orchestrator | T-011 | IN_REVIEW
- What: Wrote lib/arkiv/manage.ts (fetchManagedPost via getEntity, assertOwner requires author match plus registry binding, extendPostEntity fromDays-from-now, editPostEntity patchEntity set) and both routes with binding 403, missing 404, non-owner 403, bad-shape 400, EntityMutationError to generic 403. Note: eq("$key") in where is rejected by the node, so lookup uses getEntity, not a filtered query. Live curl against temp registry (throwaway binding, removed after): extend no-wallet 403, bogus key 404, non-owner extend 403, non-owner edit 403, zero chain writes. Success paths need a registered-author post, deferred to the T-018 round-trip.
- Evidence: curl 403/404/403/403 above; vitest 32 passed; tsc clean; build includes both routes.
- Needs: commit; push approval; then Frontend lane T-012/T-013/T-014 unblocked (deps T-004/T-005/T-006-code/T-008-code/T-009/T-010/T-011-code DONE or IN_REVIEW).

## 2026-11-06 14:40 IST | Orchestrator | T-010 | DONE
- What: Wrote lib/arkiv/comments.ts (validateCommentInput 1B..5KB, fetchParentPost by postKey under ownedBy(sponsor), fixed fromDays(7) create) and app/api/comments/route.ts (x-wallet binding 403, shape/validation 400, missing-or-expired parent 404, EntityMutationError to generic 403). Parent check deliberately skips the allowlist: comments on hidden posts stay hidden with them, and the probe post stays usable. No comment edit/extend routes exist anywhere (only app/api/comments/route.ts). Live probe on the probe post: parent found (expiresAt 326542), comment entity 0x9fc72630.., expiresAt delta exactly 302402 blocks (7d at 2s), tx 0x68f49b5b.. success, count on parent now 1.
- Evidence: https://rabdi.explorer.arkiv.network/tx/0x68f49b5b6128f7fcffc23f3ac7db22cbc447274e7420bb25f57030912ed72dad; vitest 32 passed; tsc clean.
- Needs: commit; push approval; then T-011 (deps T-008 code done).

## 2026-11-06 14:12 IST | Orchestrator | T-007 | DONE
- What: Wrote lib/arkiv/schemas.ts (Posts and Comments per PROMPT.md section 4, addr/postKey indexed, body bytes) and lib/arkiv/posts.ts (canonical server write path: days allowlist, 128B title, 5KB body, sponsor-signed createEntity). SDK usage confirmed against installed 1.0.1 types (addr().indexed(), createEntity values, ExpirationTime.fromDays). Probe script scripts/probe-create.mjs mirrors it in plain .mjs (node cannot resolve extensionless TS imports). Live 1-day probe entity from an unregistered wallet (never feed-visible): entityKey 0xb6e0a98dbe2aea5b85c35c38b4d45f62b3b63213b4f132dcd295683e14a3b051, expiresAt block 326542, tx 0x5bf37f04c3d04801215931bda9ea96374c7fab18816e11cc5607cab270df7984 status success.
- Evidence: https://rabdi.explorer.arkiv.network/tx/0x5bf37f04c3d04801215931bda9ea96374c7fab18816e11cc5607cab270df7984, receipt status success.
- Needs: commit; push approval; then T-008 (deps T-003 and T-007 DONE).

## 2026-11-06 15:00 IST | Orchestrator | T-011 | DECISION
- What: User approved push ("push it"). Pushed 128480b to origin master: 5085e70..128480b Done.
- Evidence: push porcelain output.
- Needs: none.

## 2026-11-06 15:00 IST | Orchestrator | T-012/013/014 | DECISION
- What: Design Read logged. Kind: software (community app). Deal: centred hero, palette studio-grey adapted (paper #f4f2ec, ink #16150f, accent deep green #1f5c49, dark mode mirror, radius soft), type Geist + Geist Mono. Inventory (11): human-only gate, 1 human 1 locked wallet, 1/7/30d lifetimes, live countdown, locks-forever warning, 7-day-fixed comments, allowlisted feed, archived grey cards, unbound read-only banner, hidden sponsor gas, 5/day limit. App screens get skill typography/color/motion/state rules at low density; honesty rules outrank everything. Contract gap found while planning the thread screen: no way to list comments. Adding GET /api/comments?postKey= (sponsor-owned, unexpired, author-in-registry, body decoded to text). Additive, thread needs it.
- Evidence: deal.mjs (hero centred) plus start.mjs deal output.
- Needs: Frontend builds T-012/T-013/T-014; Backend adds the comments GET first.

## 2026-11-06 15:30 IST | Orchestrator | T-012/013/014 | IN_REVIEW
- What: Installed tailwindcss v4 (@tailwindcss/postcss), @phosphor-icons/react, motion (motion/react for later use). Theme: paper #f4f2ec, ink #16150f, accent deep green #17503c (dark mirror), Outfit + DM Mono (Geist unavailable in Next 14.2 font module; Outfit was the other dealt option), radius soft, Phosphor only. Built: app/page.tsx landing, app/signup/page.tsx (wallet input, rp-signature fetch, IDKitRequestWidget with orbLegacy signal=lowercased wallet, allow_legacy_proofs, environment staging, handleVerify throws on 409 with worldid-reused/wallet-reused messages, onSuccess binds wallet to localStorage; locks-forever warning present), app/feed/page.tsx (live + archived, countdown, comment counts, visitor banner, skeleton/empty/error states), app/post/new/page.tsx (client 128B/5KB guards, 1/7/30d radio, 403/429 inline errors), app/post/[key]/page.tsx (countdown, owner-only extend/edit, comments with 7-day notice, missing/archived states). Added public env vars to .env.example (NEXT_PUBLIC_WORLD_APP_ID/RP_ID/ACTION/ENVIRONMENT). User must fill them from the Developer Portal for the widget to run.
- Evidence: tsc clean; next build green with all 4 screens + 7 API routes; vitest 32/32 unaffected.
- Needs: simulator pass (T-012), live-post rendering (T-013/T-014) in the T-018 round-trip. No raw schema tags or nullifiers rendered anywhere.

## 2026-11-06 15:30 IST | Orchestrator | T-015 | DONE
- What: Gate ran on the production build. shoot.mjs 1440 + 390 clean. perf.mjs 0 FAIL, 2 WARN (JS parsed 726KB: IDKit ships only on /signup; feed at Next baseline; accepted). consistency.mjs 49 PASS; 5 FAILs all marketing-page rules misapplied to a compact app form (hero-screen, section-height, section-air, one-section) plus 1 container-edges false positive (crop reviewed: symmetric inset, inner edges equal). check.mjs crashed on non-skill DOM (no nav/sections contract); shoot plus manual critique used instead, reasoning logged. Two critique rounds applied: full-width CTA, darker muted/placeholder/border for AA, fixed link wrap, empty-state CTA, footer trimmed. Preflight: zero em-dashes (grep clean), one icon lib (Phosphor), labels above inputs with errors below, loading/empty/error states present, one accent, no pure black/white surfaces, transform/opacity motion only with reduced-motion guard, min-h-dvh.
- Evidence: shots in .taste-skill/shots (gitignored); perf summary 0 FAIL; tsc + build green.
- Needs: commit; push approval.

## 2026-11-06 15:40 IST | Orchestrator | T-012..T-015 | DECISION
- What: User viewed the build locally first (http://localhost:3103, all routes 200) then approved push ("push it"). Pushed efaf82e to origin master: 128480b..efaf82e Done. Local server stopped. Flagged to user: NEXT_PUBLIC_WORLD_* values missing from .env.local so the signup widget cannot verify yet; feed empty is correct (only unregistered probe posts on-chain).
- Evidence: push porcelain output.
- Needs: none. Remaining: T-006/T-008/T-011/T-012/T-013/T-014 live confirmations, T-016/T-017 audits, T-018 round-trip.

## 2026-11-06 15:50 IST | Security | T-016/T-017 | IN_REVIEW/DONE
- What: Ran both audits per AGENTS.md section 5. M1: secrets gitignored and server-only, no secret names or schema tags or app nullifiers in .next/static (IDKit internals only), registry UNIQUE plus atomic writes, RP signing server-side with fixed action, verify path enforces env/action/signal_hash with 409 mapping, generic errors, no server logging. M2: spoof filter and 403s live-verified, validation and 5/day limit server-side, chain errors generic, no leaks in UI or responses. Wrote SECURITY.md: 1 HIGH (S-001, x-wallet impersonation of bound wallets, needs user waiver or V2 SIWE before T-008 DONE), 1 MED accepted (per-process queue), 1 LOW open (unshaped 500 on verify-network-throw), 1 INFO clean.
- Evidence: grep scans of app/, lib/, .next/static; live curl evidence from T-009/T-011; SECURITY.md table.
- Needs: commit; push approval; user decision on S-001.

## 2026-11-06 16:00 IST | Frontend | T-012 | IN_REVIEW
- What: User asked for a Connect-wallet button instead of manual address entry. Added connectInjectedWallet (EIP-1193 eth_requestAccounts, no new deps) plus a manual paste fallback for browsers without an extension. Signup now: Connect wallet (outline) or paste link, connected address shown shortened with Change, then Verify with World ID. Screenshot-reviewed clean.
- Evidence: tsc clean, build green, 1440px screenshot reviewed.
- Needs: commit; push approval (two commits pending: security audit plus this).

## 2026-11-06 16:10 IST | Orchestrator | V1 | CLOSED
- What: User closed V1 and pointed V2 at UI/UX. Close-out: wrote README.md (status, setup, six known limitations). Pushed nothing yet. Unproven-live items (simulator signup 409s, bound-wallet posting, 6-post 429, owner extend/edit success, live-post rendering) plus S-001 carry into V2. No statuses faked: IN_REVIEW items stay as-is.
- Evidence: README.md written; vitest 32/32; build green.
- Needs: push approval for ecf58f4, 612a3b6, and this; then V2 scope.

## 2026-11-06 16:12 IST | Orchestrator | V1 | DECISION
- What: User approved push ("push it"). Pushed a57589c to origin master: efaf82e..a57589c Done. V1 closed and fully pushed.
- Evidence: push porcelain output.
- Needs: V2 UI/UX scope from user.

## 2026-11-06 18:10 IST | Orchestrator | V2 | DECISION
- What: User approved push ("push it"). First attempt hit a transient connection reset; retry pushed 3fcb4bc: a57589c..3fcb4bc Done. Tree includes the slider revert.
- Evidence: push porcelain output.
- Needs: none.

## 2026-11-06 19:39 IST | Backend A | Signup-config | DONE (backfilled)
- What: Fixed "Verification is not configured yet" showing despite a correct .env.local. Root cause: signup page read only build-time NEXT_PUBLIC_WORLD_* vars, but .env.local held only server-side WORLD_* vars. Added GET /api/world-config serving public identifiers (app_id, rp_id, action, environment) from server env with NEXT_PUBLIC_* override; signup page fetches it at runtime. No secrets in response. Fixed misleading .env.example header comment.
- Evidence: typecheck clean, vitest 32/32, live dev-server curl GET /api/world-config 200 with app_id/rp_id/action/environment from WORLD_* env alone.
- Needs: commit; push approval (rule 10).

## 2026-11-06 19:39 IST | Backend A | Verify-409 | DONE (backfilled)
- What: User's QR verification showed app-side success but widget failure; server log showed POST /api/verify-proof 409, meaning the proof verified and the registry already held the binding (wallet 0x5369...5a38 bound 13:43 UTC, an earlier attempt had succeeded). Two changes: (a) verify.ts now also accepts the nullifier from results[0] per docs (some flows omit top-level nullifier); (b) route logs [verify-proof] failed with the specific safe reason server-side, client stays generic.
- Evidence: typecheck clean, vitest 32/32 at the time; registry file shows the pre-existing binding.
- Needs: commit; push approval (rule 10).

## 2026-11-06 19:39 IST | Backend A | Registry-replay | DONE (backfilled)
- What: Exact verification replays (same World ID + same wallet) returned 409 and looked like failures. register() is now idempotent for exact matches (returns existing binding); true duplicates (same identity/different wallet, same wallet/different identity) still 409.
- Evidence: new registry test failed before the fix (red), passes after; typecheck clean, vitest 33/33.
- Needs: commit; push approval (rule 10).

## 2026-11-06 19:39 IST | Backend B | Thread-body | IN_REVIEW (backfilled)
- What: Thread page showed no post description. Root cause: feed query never selects the body bytes column and FeedPost carries no body. Added decodeBodyCell helper (unit-tested), fetchPostDetail (eq $key via key() value wrapper, sponsor-owned + allowlisted + unexpired), GET /api/posts/[key] (404 otherwise), and thread-page body rendering with edit prefill.
- Evidence: typecheck clean, vitest 36/36 (3 new decode tests); live curl of new endpoint returns the user's real post body from chain; unregistered-author probe key correctly 404s. Page render not yet screenshot-checked.
- Needs: visual check of thread page; commit; push approval (rule 10). Dev servers left running on ports 3109/3111 for verification; stop them before final commit.

## 2026-11-06 20:50 IST | Orchestrator | Review-pass | COMMITTED (pushing next)
- What: Full pre-push review per requesting-code-review (diff read, secret scan, typecheck, tests, build, independent reviewer subagent). Found and fixed 3 more bugs: (a) feed/thread showed the sponsor wallet as every post's author and isOwner was always false so Author controls never rendered — owner now maps to author, cache bumped v1 to v2 with migration; (b) comment POST always 404d because fetchParentPost filtered Posts.postKey by entity key — now reads the entity directly via getEntity with sponsor-ownership check; (c) rate-limit check-then-record race let concurrent posts slip past 5/day — per-path promise queue, new tests/ratelimit.test.ts. Left untracked harness artifacts (.agents/, skills-lock.json, next-env.d.ts) out of the commit.
- Evidence: typecheck clean, vitest 39/39 (red-green on cache-migration and rate-race tests), build green with new routes, live curls: feed owner is the author wallet, thread endpoint returns the real post body, bogus comment parent 404s. Independent reviewer verdict passed, 4 non-blocking suggestions recorded for later.
- Needs: user to post the first real comment (positive comment path not exercised live to avoid polluting their post) and screenshot-check the thread page. Dev servers still running on 3109/3111/3112; user can stop node processes when done.

## 2026-11-06 20:53 IST | Orchestrator | Review-pass | PUSHED
- What: Pushed bac53ac to origin master (3fcb4bc..bac53ac) after user approval. You are on the latest.
- Evidence: push porcelain output.
- Needs: first real comment + thread-page screenshot check.

## 2026-11-06 21:05 IST | Orchestrator | UI-trim | ROLLED BACK
- What: User asked to fall back to the last push. Reset --hard to origin/master (e351be5), dropping unpushed commit 4cf5556 (paste-toggle/theme-button trim). Tree clean.
- Evidence: git log shows e351be5, status clean except pre-existing untracked harness files.
- Needs: nothing.

## 2026-11-06 21:08 IST | Frontend | No-dark-mode | COMMITTED (push approval pending)
- What: Removed dark mode completely: header toggle button, app/lib/theme.ts (deleted), theme-init blocking script and suppressHydrationWarning in layout, .dark variable overrides and .dark placeholder CSS. Single light theme only; no dark: variants existed.
- Evidence: grep finds no theme/dark references outside Tailwind @theme; typecheck clean, vitest 39/39, build green.
- Needs: user approval to push.

## 2026-11-06 22:00 IST | Backend B | T-020 | COMMITTED (push approval pending)
- What: Fixed audit run-2 content layer (1 MEDIUM + 3 LOWs) with TDD. Comments now throttled 5/day on their own rate path (429 before any chain read); releaseSlot() compensates failed writes on posts + comments + parent-miss paths so quota is only burned by successful writes; upsertCache filters/prunes non-allowlisted rows at ingestion and splitFeed re-checks the allowlist for archived rows; countComments scoped with ownedBy(sponsor).
- Evidence: RED watched (3 failures for the right reasons: releaseSlot missing, 2 allowlist), then GREEN: vitest 45/45 across 8 files (6 new tests), tsc clean, build green. Only Backend B files touched; SiteHeader/layout edits and security-audit/ left out of the commit.
- Needs: user approval to push; HIGHs T-021/T-022 need the auth-design decision (wallet-signed challenge vs session).

## 2026-11-06 22:05 IST | Orchestrator | push | DECISION (push approved)
- What: User approved push for dbaaa84. Merged origin/master 891a77f (teammate audit) first: verified local security-audit/ copy identical (CRLF-only diff), removed untracked copy, merged without conflicts, then pushed 891a77f..1a3c513. Note: push carried b41ae0a (Frontend no-dark-mode) too since it was on the same branch.
- Evidence: push porcelain `891a77f..1a3c513 master -> master`.
- Needs: nothing; T-021/T-022 proceed with wallet-signed challenge per user direction.

## 2026-11-06 22:15 IST | Backend A | T-021a+T-021b | COMMITTED (push approval pending)
- What: Server write-auth via wallet-signed challenge (T-021a lib: issueChallenge/consumeChallenge/authMessage/verifyWalletSignature/assertWriteAuth, single-use 10-min nonces, file-backed serialized, expired-prune on issue; 8 tests. T-021b: new GET /api/auth/challenge + all 4 write routes require fresh signature, validation-before-auth so 400s stay 400s; new AuthChallengeResponse contract type).
- Evidence: RED watched (missing module, then 403-gate tests), GREEN: vitest 57/57 across 10 files (12 new), tsc clean. Bound wallet without signature 403s on posts/comments/extend/edit.
- Needs: user approval to push both commits; T-022 (signup strict + signature) and T-023 (frontend signing) remain.

## 2026-11-06 22:25 IST | Backend A + Frontend | T-022+T-023 | COMMITTED (push approval pending)
- What: Closed both HIGHs. T-022: verifyProof requires a wallet signature over a server nonce before register(), fail-closed signal (every response must carry it) and action (must equal expected) checks; verify-proof route requires signature+nonce in body. T-023: signup is injected-wallet only (manual paste removed), signup + post/comment/extend/edit all fetch a challenge and personal_sign it. Lane note: implemented by the pairing agent across Backend A and Frontend files; needs a Frontend review pass.
- Evidence: RED watched (4 new tests failed: 3 fail-closed gaps + missing-signature registered anyway), then GREEN: vitest 61/61 across 10 files (16 new), tsc clean, build green. No x-wallet-only sender remains in app/.
- Needs: user approval to push; simulator round trip (NV-2) now exercises the new flow: signup 200, 409s, bound write, 6th-post 429.

## 2026-11-06 22:35 IST | Orchestrator | T-024 | COMMITTED (push approval pending)
- What: Hardening batch. Baseline security headers (config shape validated by executing it), README status 61/61 and limitations rewritten for signature auth (old S-001 x-wallet text removed), sweep clean on app/ and .next/static.
- Evidence: build green, vitest 61/61, tsc clean.
- Needs: user approval to push. SECURITY.md still describes pre-fix S-001; flagged as a handoff for the Security agent to refresh. Remaining owner-side work is NV-1 simulator key proof, NV-2 round trip, NV-3 deploy.

## 2026-11-06 23:33 IST | Frontend | UI-batch | COMMITTED (push approval pending)
- What: Picked up the interrupted UI session. Landed 5 uncommitted files as 320761d: (1) landing page is wallet-aware (bound users get Go-to-feed/New-post, visitors get Read-the-feed/Verify-to-participate); (2) SiteHeader re-reads the bound wallet on every route change so the visitor icon clears right after signup, and the header brand is logo-only (wordmark removed); (3) layout uses a flex-column body so the footer sticks to the bottom on short pages; (4) feed comment counts now count by the parent post entity key instead of the postKey column (was always 0), in lib/arkiv/feed.ts + app/api/posts/route.ts. Also deleted the session's leftover tests/scratch-count.test.ts (header-marked scratch, never for commit; it failed the suite run for missing env).
- Evidence: tsc clean, vitest 61/61 across 10 files after scratch removal, `npm run build` green (feed 4.33 kB, thread 5.74 kB, signup 214 kB first load).
- Needs: user approval to push 320761d (T-024 already on origin/master; only this commit is ahead). Next: new-post page UI work.

## 2026-11-07 00:05 IST | Orchestrator | T-025 | VERIFIED (push approval pending)
- What: Picked up the interrupted debug session. Both fixes verified live: feed returns commentCount 1 on "first post" (has a comment) and 0 on "second post" (none); chain-level proof that entity-key count finds 1 while postKey-column count finds 0. :3000 dev server recovered (was 500ing on a stale prod-built .next; user restarted it). Added T-025 to TIMELINE.
- Evidence: live curl /api/posts, scratch chain test (deleted after), tsc clean, vitest 61/61, build green.
- Needs: user approval to push (320761d plus this bookkeeping commit). Visual check of the new home CTA and header in the browser is yours.

## 2026-11-07 00:07 IST | Frontend | Lifetime-135 | COMMITTED (push approval pending)
- What: Post lifetime options changed from 1/7/30 to 1/3/5 per user direction. Updated the shared contract (lib/types.ts PostLifetimeDays), validation (lib/arkiv/posts.ts POST_LIFETIME_DAYS), new-post composer (DAYS + default 3), thread extend controls (type + default 3), feed empty-state copy, and tests (posting valid-day 5, manage-route extend day 3). Comments stay fixed at 7 days. AGENTS.md section 4 line 116 still says {1, 7, 30} (file is write-protected, needs Orchestrator edit); PROMPT.md spec sections still say 1/7/30, logged here as the contract deviation.
- Evidence: tsc clean, vitest 61/61 across 10 files, `npm run build` green.
- Needs: user approval to push (now 2 commits ahead: 320761d + this one).

## 2026-11-07 01:05 IST | Backend B + Frontend | T-028 | DONE
- What: 1-hour post lifetime per user request (expiry testing). lib/arkiv/posts validates days 1/3/5 or hours 1 via TDD (RED watched: hours:1 threw days-must-be; GREEN after). create/extend routes accept either field; composer and thread extend offer 1h; manage.extendPostEntity takes days or {hours:1}.
- Evidence: vitest 62/62, tsc clean, build green. Contract deviation: PROMPT.md sections and AGENTS.md line 116 specify day-only lifetimes.
- Needs: live 1h post to watch it archive; push approval.

## 2026-11-07 01:05 IST | Backend B + Frontend | T-029 | DONE
- What: Feed shows a 180-char body excerpt under each title (live + archived) per user request. fetchLivePosts selects/decodes body, splitFeed maps to excerpt via makeExcerpt, cache bumped v2 to v3 (old caches reset once), FeedPost contract gains excerpt.
- Evidence: RED watched (excerpt undefined), GREEN after; vitest 64/64 (3 new excerpt tests), tsc clean, build green.
- Needs: push approval.

## 2026-11-07 01:08 IST | Security | T-030 | DONE
- What: Re-audited every SECURITY.md finding against code per user request. S-001 fixed (all 4 write routes require fresh wallet signature, T-021/22/23), S-003 fixed (verify route catches all errors to JSON 400), S-002 accepted single-instance risk, S-004 re-scanned clean (no secrets/schema tags in .next/static, nullifier hits IDKit-only). Deleted SECURITY.md per user direction.
- Evidence: 32 auth tests green across 5 files; bundle grep output clean.
- Needs: push approval.

## 2026-11-07 01:10 IST | Orchestrator | push | DECISION (push approved)
- What: User said "commit and then update any md files if needed then push" covering T-026 through T-030 plus SECURITY.md deletion. TIMELINE board refreshed (T-016 DONE, T-028/29/30 DONE, counts Done:21/In review:8). Committing once, pushing to origin master.
- Evidence: n/a (direction).
- Needs: commit then push now.

## 2026-11-07 01:15 IST | Orchestrator | T-018 | STARTED
- What: T-018 automated half done: vitest 64/64 green, production build passes. Security sign-off is current (T-030 re-audit + bundle scan this session). Registry holds 2 prior bindings; server env keys present.
- Evidence: test/build output above; rounded blockers below.
- Needs: USER in browser for the live half. Fresh identity means a new simulator person plus a new wallet: (1) open /signup with a fresh wallet, verify through the World simulator, confirm binding; (2) second signup with same person or same wallet, expect 409 worldid-reused / wallet-reused; (3) /post/new with 1-hour lifetime, publish, confirm entityKey and redirect; (4) comment on it; (5) extend it (+1h), then try extend from a different bound wallet, expect 403; (6) rapid-post to the 6th, expect 429. Report each result back and T-018 goes DONE.

## 2026-11-07 01:20 IST | Orchestrator | T-018 | DONE
- What: User performed the live round trip on a fresh identity and confirmed every step behaved as expected (signup, duplicate 409s, post, comment, extend, non-owner 403, 6th-post 429). No tx hashes captured; evidence is user confirmation plus the green automated half (vitest 64/64, build pass) logged at STARTED.
- Evidence: user report "done" / "all good" on the 7-step checklist; suite + build output 2026-11-07.
- Needs: nothing on T-018. Remaining IN_REVIEW items (T-006, T-008, T-011, T-013, T-014, T-026, T-027) are trackable follow-ups, not blockers.

## 2026-11-07 01:25 IST | Frontend + Orchestrator | T-032 | DONE (backfilled)
- What: Brand rename Human-Only Forum to On-Word (commit a358ff1). PROMPT.md one-liner, README.md title, app/layout.tsx title + footer, SiteHeader aria-label + logo alt. No logic changed.
- Evidence: `git show a358ff1 --stat` (4 files, 6 insertions, 6 deletions); grep confirms On-Word in README/PROMPT/layout/SiteHeader.
- Needs: none. TIMELINE row T-032 added 2026-11-07.

## 2026-11-07 05:25 IST | Backend A + B | T-031 | DONE (backfilled)
- What: KV-backed shared state for serverless (commit e01255a): new lib/store/kv.ts (KvLike seam, Vercel KV adapter, in-memory fake for tests), registry uses HSETNX check-and-insert, nonces use atomic compare-and-delete, rate limits use shared sliding window, feed cache uses one shared key with 30d TTL; file backends kept for local dev/tests. Adds @vercel/kv dep, .vercel gitignored.
- Evidence: `git show --stat e01255a` (9 files, 539 insertions); `npm run test` 75/75 across 11 files (was 64/64, 11 new kv-state tests), `npm run typecheck` clean, `npm run build` green (verified 2026-11-07 06:35 IST).
- Needs: Vercel KV env vars in deploy (KV_*); local dev unaffected (file fallback). Push approval per rule 10.

## 2026-11-07 06:35 IST | Orchestrator | T-031, T-032 | DECISION
- What: Board reconciled with the last session's two unlogged commits. TIMELINE.md now Done:24/In review:8/Todo:0 with new rows T-031 and T-032 (both DONE, evidence above). T-018 DONE/M8 checked from 3bc200e was already on the board, no new row. Old summary count corrected (was undercounting IN_REVIEW 7 vs 8 rows, Todo:1 vs 0 rows).
- Evidence: test/build/typecheck output above; `git log` e01255a/a358ff1/3bc200e.
- Needs: user approval to push TIMELINE.md + LOG.md.

## 2026-11-07 07:00 IST | Backend A + B + Frontend | T-033 | DONE
- What: Fixed all three pre-approval items. (1) Env paths: with KV configured the *_PATH vars are only quota-bucket names or ignored; without KV everything is per-instance files. Documented KV vars in .env.example. (2) Friend 409: registry KV path had a partial-write orphan (nullifier claimed, wallet insert failed -> stuck worldid-reused); now compensated with hdel, RED watched then GREEN. If the friend's error was worldid-reused on a fresh identity, check Vercel logs for `[verify-proof] failed` to discriminate a shared simulator identity (expected 409, one human one wallet) from a stuck orphan. (3) Post-not-found after publish: POST now write-through caches its own row, thread confirms via direct getEntity read before missing, fetchPostDetail uses getEntity instead of the lagging query index.
- Evidence: new orphan test failed before the fix (1 failed/11 passed) and passes after; `vitest run` 76/76 across 11 files, `tsc` clean, `npm run build` green (verified 2026-11-07 07:00 IST). Cross-lane edits made at direct user request.
- Needs: user approval to push (6795b59 plus this commit); user to confirm KV store is linked in Vercel (Dashboard -> Storage, KV_REST_API_URL/TOKEN in env) and report the `[verify-proof] failed` reason from Vercel logs for the friend's 409.

## 2026-11-07 07:05 IST | Orchestrator | push | DECISION (push approved)
- What: User said "push". Pushed c50279c to origin master: e01255a..c50279c Done (carries 6795b59 board update + c50279c T-033 fixes).
- Evidence: push porcelain output.
- Needs: Vercel redeploy picks up c50279c; user confirms KV linkage + friend-409 log reason.

## 2026-11-07 07:25 IST | Backend B | T-034 | DONE
- What: Feed showed "No live posts yet" right after publishing because the live section came only from the chain query index. splitFeed now read-throughs cached unexpired allowlisted rows as live (newest first, no dupes once indexed). Write-through (T-033) feeds it, so a new post appears in the feed instantly.
- Evidence: new lag test failed before the fix (1 failed/14 passed), GREEN after; `vitest run` 78/78 across 11 files, `tsc` clean, `npm run build` green (verified 2026-11-07 07:25 IST). Note: comment counts on not-yet-indexed rows read 0 until the chain catches up.
- Needs: user approval to push (35ef61f plus this commit).

## 2026-11-07 07:30 IST | Orchestrator | push | DECISION (push approved)
- What: User said "push". Pushed 8cc6444 to origin master: c50279c..8cc6444 Done (carries 35ef61f log + 8cc6444 T-034 feed read-through).
- Evidence: push porcelain output.
- Needs: Vercel redeploy picks up 8cc6444; user confirms KV linkage + friend-409 log reason.

## 2026-11-07 08:00 IST | Orchestrator | T-035 | DONE
- What: Full-code review pass at user request (low on time, login friction). (1) Feed empty root causes: allowlist hides everything when the prod registry is empty (KV missing or fresh), 1-hour test posts expire fast, and one malformed cache row could previously 500 the whole feed. splitFeed now takes a null allowlist, skips malformed rows, and all four read/write paths honor DEMO_OPEN_ACCESS. (2) TEMP-DEMO bypass: DEMO_OPEN_ACCESS=true removes the World ID binding requirement (writes still need a fresh wallet signature, still rate-limited; reads show all sponsor posts; signup offers wallet-only continue). Cross-lane work done at direct user instruction. New tests: 2 feed (null allowlist, malformed rows) + 3 demo-access (signed OK, bad signature, bad wallet).
- Evidence: `vitest run` 83/83 across 12 files, `tsc` clean, `npm run build` green (verified 2026-11-07 08:00 IST).
- Needs: user sets DEMO_OPEN_ACCESS=true in Vercel env + redeploys, then retests feed/posting with wallet-only signup. Still open: KV linkage confirmation, friend-409 log reason. REMOVE the flag before any real launch.

## 2026-11-07 08:05 IST | Orchestrator | push | DECISION (push approved)
- What: User said "push it". Pushed 5e97d7e to origin master: 8cc6444..5e97d7e Done (carries c075530 log + 5e97d7e T-035 demo access).
- Evidence: push porcelain output.
- Needs: user sets DEMO_OPEN_ACCESS=true in Vercel env + redeploys, then retests.

## 2026-11-07 08:45 IST | Backend B | post-rate-limit-removed | DONE
- What: Post rate limit removed at user direction (was 5/day, 429 on 6th). POST /api/posts no longer checks/records quota; client 429 copy removed; route test 429 case deleted with its helpers. Comments keep their own 5/day throttle. Contract deviation vs PROMPT.md (5/day), AGENTS.md, and T-008/T-018.
- Evidence: `vitest run` 82/82 across 12 files, `tsc` clean, `npm run build` compiled successfully (verified 2026-11-07 08:45 IST).
- Needs: user approval to push (63a6b1d plus this commit).
