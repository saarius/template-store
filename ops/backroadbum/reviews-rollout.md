# Reviews rollout checks

Owner Steers 9–10 authorize adoption of signed Reviews and local Courier dogfooding after bootstrap. Treat the reviews rollout separately from the same-ID Commerce server-cart cutover. Reviews accepts `order.shipped` from Commerce, not a carrier's label purchase; older completions that have no shipment-news key are not backfilled. Commerce's source emitter uses a stable event ID even on reopen/recomplete. Reviews deduplicates in its own store; Courier's `delivered` count is items handed over, not rows newly inserted.

## Signed Reviews 0.1.0 · November 23

[Reviews 0.1.0](https://plugins.emdashcms.com/plugins/@dinkuskit.com/dinkus-reviews) verified with provenance and installed as `r_t7rmn7qidmbmuyge` through EmDash 1.4.0 in a clean disposable loopback store. Only `email:send` was granted, no mail credentials or recipient data were provided, and an unrated product returned `rating: null`. See workspace `evidence/2026-11-23-signed-accounts-reviews/native-install.json`.

Do not treat successful installation as a working review flow. The signed listing requires Commerce 0.9.0 and the template’s Courier timer and review page. The supported Courier scheduler is currently Cloudflare-only; [Courier #4](https://github.com/dinkuskit/courier/pull/4) fixed Registry sender resolution, not Node scheduling. Requests and reminders start on by default. Defer the live install until the supported pairing can be tested and mail can be kept off except for the verified sandbox inbox. No live plugin, review, mail or order changed.

## Review email stop and reminder · November 23

[Reviews #9](https://github.com/dinkuskit/reviews/pull/9) and [#10](https://github.com/dinkuskit/reviews/pull/10) now pair with [Template #263](https://github.com/dinkuskit/template-store/pull/263). A disposable Field Journal Node store ran the compiled Reviews bundle at its Registry ID, using synthetic shipment deliveries and a local email sink. Two link opens did not stop mail. A keyboard confirmation did; it survived restart, stopped reminders and future requests for that address regardless of capitalization, and left already-issued review links usable. A different buyer received one reminder for their remaining item only, and could still stop email after the 60-day review link expired.

Staging **463b381** also applies the saved Field Journal appearance before the footer loads and restores the header’s skip target on `/review`. The page still uses `no-store`, `no-referrer` and noindex. See `evidence/2026-11-23-cycle-0642/cycle.md` for browser and painted proof. This rehearsal invoked the actual due-task executor after moving only fixture deadlines; it does not prove automatic scheduling, Courier sender resolution, signed install, ratings in the agent feed or real email delivery. The store still runs without Reviews.

## Courier sender resolution · November 24

[Courier #4](https://github.com/dinkuskit/courier/pull/4) merged at `9016d1e`, closing #3. It matches an installed private outbox by its active Registry slug and fails closed on ambiguity unless the store pins an installed sender. Backroad Bum’s active Commerce metadata already records `dinkus-commerce`. The 1.4 fixture originally updated rows it had not created; the maintainer’s upsert passed [CI on EmDash 1.4 and 1.5](https://github.com/dinkuskit/courier/actions/runs/45330251889). Initial reproduction: `evidence/2026-11-24-courier-sender-resolution/`. The compiled beta.6 Commerce→merged Courier→Reviews 0.1.0 handoff now passes under the opaque Registry IDs. The Reviews backend matched the signed download. An extended disposable Workerd run verified the 14-day request, one reminder for the remaining product, opt-out for both emails, approval/hiding and public ratings. See `evidence/2026-11-24-courier-paired/cycle.md`. The fixture deliberately ran the tasks and used an in-memory mail sink; it does not establish a native paired install, automatic Node scheduling, or delivery to a real inbox.

## Missing email sender · November 24

[Reviews #13](https://github.com/dinkuskit/reviews/issues/13) tracks a signed-byte-matched 0.1.0 request that became permanently failed after three manually executed hourly ticks with no selected `email:deliver` provider. Configuring the sink after two ticks sent once; configuring it after three sent nothing. Reviews did not show its waiting-for-sender notice. EmDash 1.4.0 and 1.5.0 matched under Workerd. The disposable fixture results are in `evidence/2026-11-24-reviewed-fulfillment-dogfood/cycle.md` in the operator workspace. No real mail or live change.

November 25: [the EmDash 1.6 replay](https://github.com/dinkuskit/reviews/issues/13#issuecomment-7155586480) confirmed the same loss and extended it to reminders. Removing the provider after a request, then restoring it after two due reminder ticks, delivered the reminder once; after three ticks the reminder was settled without notice or delivery. A configured provider that rejected delivery still correctly reached the three-try cap. Revisit once Reviews can distinguish setup from actual rejected handoffs without parsing error strings.

## Published rating in the agent feed · November 25

[Template Store #270](https://github.com/dinkuskit/template-store/pull/270) is merged. Exact Template main `8cce9dc` under EmDash 1.5.0 mounted the Reviews `v0.1.0` backend byte-identical to the previously provenance-verified download, with isolated paired Commerce. A buyer’s four-star review appeared on the product page and added only `{value:4, scale_min:1, scale_max:5, count:1}` to the uncached public agent row. Hiding it restored the entire original row. See `evidence/2026-11-25-post-merge/{rating-browser.log,reviews-backend.sha256,known-signed.sha256}`.

The Chromium test used a synthetic already-asked order and the proof-store Registry ID, not a new native signed install or an automatic mail/scheduler test. Live Reviews and Stage B remain unchanged; this closes the earlier local feed projection gap, not release readiness.

## TEST orders in Reviews · November 26

[Reviews #16](https://github.com/dinkuskit/reviews/issues/16): Commerce marks the event `test: true`, but signed Reviews 0.1.0 still sends an unmarked review request to the checkout address and can count the resulting Verified buyer review in public ratings. In disposable staging, a one-star TEST review changed a five-star product rating to 3.0. A local inbox-screening prototype preserved ordinary shipments and Courier's bookmark. Evidence: `evidence/2026-11-26-review-mail-lifecycle/`.

For the Backroad Bum rollout, keep public practice orders out of the external review-mail and public-rating paths. Recheck a mixed TEST/ordinary shipment batch with the actual signed pairing before enabling automatic requests. If a store already queued or published test reviews, check them against the source orders before any remediation; the Reviews rows do not retain the TEST flag. The prototype does not clean historical data and is not deployed.

## Node plugin recurrence and cold start · November 27

Signed Reviews and Store emails 0.1.0 enrolled their hourly and minute tasks on install, without an Admin visit. In disposable EmDash 1.6.0/Workerd staging, real Node timers sent from the local queue across restart and a second natural minute. That followed an explicit Courier handoff; with the timer running but no Courier handoff, neither plugin received an order. Only synthetic local sinks received messages.

A separate standalone Node build with overdue work did not run either task for 65 seconds after it began listening. One request to `robots.txt` initialized EmDash and both jobs ran once. The deploy probe already visits `/shop`; also verify scheduler progress after startup before relying on any new unattended jobs. No live recurrence or automatic Node Courier is qualified. See `evidence/2026-11-27-node-recurring/cycle.md` in the operator workspace.

## Signed Commerce beta channel · November 27

The native installer verified and installed stable Commerce 0.8.0, the separate beta.6, and Reviews and Store emails 0.1.0 in the same disposable EmDash 1.6.0/Workerd store. Staff completed a synthetic beta order through the Orders API. Stock Courier reported `SENDER_MISSING`: stable 0.8.0 has no outbox, and receivers ask for `dinkus-commerce`, not `dinkus-commerce-beta`. The documented `senders` override, used only in the fixture, delivered the shipment to Reviews once across restart without changing either Registry namespace.

Beta.6 only emits Reviews-shaped shipment news. Store emails skipped it as out of shape; `order.paid` and `cart.left` returned `UNKNOWN_TOPIC`. Do not activate Store emails against this beta or interpret a Courier handoff count as evidence of delivery. Keep the beta sender pin out of live configuration. Rehearse the richer, signed stable contract with fresh recipient state before enabling email. No mail left the fixture. See `evidence/2026-11-27-signed-beta-courier/cycle.md` in the operator workspace.

## Scheduled email budget on Workers Free · November 29

[Reviews #19](https://github.com/dinkuskit/reviews/issues/19#issuecomment-7250357760) also affects ordinary queue volume, not just one large order. Local EmDash 1.6.0 used 106 D1 statements for 25 first requests and 223 for a mixed run (eight requests plus 17 reminders sent). The local bulk-read patch cut the mixed run to 121 but still exceeded the documented 50-query ceiling. With that ceiling modeled, the cron row stayed locked until a later stale-lock recovery; the synthetic queues drained without duplicates. This did not use a hosted Worker, external mail, Courier or other plugin jobs. See `evidence/2026-11-29-review-shared-budget/cycle.md`.

For a Workers Free target, qualify a mixed queue with the supported scheduler and all installed recurring jobs active. Measure enough remaining D1 capacity to finalize the cron claim, including refused delivery and opt-out cases; passing an individual plugin query budget is not enough. This D1 finding does not apply directly to the live Node/SQLite store.

## Before enabling email on Backroad Bum

- Verify the signed artifacts and the intended Commerce sender ID in the actual install. A configured plugin can be reached at `dinkus-commerce`, but the live stable Registry namespace is `r_gshdrqaldna3r7sn`; the separate beta package must not become the live sender. Once the stable contract ships, repeat the signed-pair rehearsal without a sender override.
- Qualify the scheduler on the intended host. [Courier's supported integration](https://github.com/dinkuskit/courier#add-it-to-a-store) is the Cloudflare minute timer; that does not establish a scheduler for the current Node storefront. Keep the signed store unchanged while checking these dependencies; don't add a local scheduling override as if it were supported upstream.
- For the demo, leave review requests and reminders off outside a scoped verification with `shopper-test@backroadbum.com`. Select and verify the sender before admitting due review requests. Re-run the senderless-then-configured case when #13 has a fix; do not treat adding a sender as recovery for an already exhausted request. The verified-destination relay is not a general mail service. Prove the initial recipient, delay, one request across reopen/recomplete, no historical-order email and no external mail during tests. Start with an in-memory sink; only use the verified inbox for the authorized hosted check. Never capture a live review URL or any buyer address in public evidence.
- After moderation, check family rating and count on the PDP and in the agent feed independently. In the Nov 22 paired rehearsal, a synthetic review showed 4/5 from one review on the PDP and public Reviews route, but left the agent row unchanged (no rating). See [Template #269](https://github.com/dinkuskit/template-store/issues/269) and `evidence/2026-11-22-review-rollout-report/feed-rehearsal.json` in the operator workspace. A JSON-LD PR does not prove the feed. Once feed projection lands, repeat with hidden/pending reviews and an unrated control; match the same family ID and keep private facts out.
- Respect Commerce’s catalog opt-out. The paired rehearsal returned an empty agent feed with the switch off, preserved Off when an older settings form omitted the switch, and left both merchant feeds and the PDP available. This verifies local pull feeds, not external catalog admission.
