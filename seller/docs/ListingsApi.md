# ListingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAiDetectionDispute**](ListingsApi.md#createAiDetectionDispute) | **POST** /v1/ai-detections/{id}/dispute | Dispute an AI-image detection on your photo (sends it to Crossly review).
[**createEvent**](ListingsApi.md#createEvent) | **POST** /v1/events | Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.
[**createEventPublish**](ListingsApi.md#createEventPublish) | **POST** /v1/events/{id}/publish | Publish an event: its page goes live, and with notifyFollowers your followers are told once.
[**createListing**](ListingsApi.md#createListing) | **POST** /v1/listings | Create a listing and fan out crosspost jobs across platforms.
[**createListingBulk**](ListingsApi.md#createListingBulk) | **POST** /v1/listings/bulk | Create up to 50 listings in one call, with a result per item.
[**createListingBulkAttachShow**](ListingsApi.md#createListingBulkAttachShow) | **POST** /v1/listings/bulk-attach-show | Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).
[**createListingBulkAutomation**](ListingsApi.md#createListingBulkAutomation) | **POST** /v1/listings/bulk-automation | Run a one-click bulk automation (offers, share, relist, price drop) on a selection.
[**createListingBulkAutomationPreview**](ListingsApi.md#createListingBulkAutomationPreview) | **POST** /v1/listings/bulk-automation/preview | Preview a one-click bulk automation: which listings are eligible and why the others are skipped.
[**createListingBulkCheckStatus**](ListingsApi.md#createListingBulkCheckStatus) | **POST** /v1/listings/bulk-check-status | Check listing status on platforms
[**createListingBulkCrosspost**](ListingsApi.md#createListingBulkCrosspost) | **POST** /v1/listings/bulk-crosspost | Bulk crosspost (no delist phase)
[**createListingBulkCrosspostPreflight**](ListingsApi.md#createListingBulkCrosspostPreflight) | **POST** /v1/listings/bulk-crosspost/preflight | Preflight a bulk crosspost: which marketplaces can take the selection
[**createListingBulkDelete**](ListingsApi.md#createListingBulkDelete) | **POST** /v1/listings/bulk-delete | Bulk archive + delist
[**createListingBulkDelist**](ListingsApi.md#createListingBulkDelist) | **POST** /v1/listings/bulk-delist | Bulk delist from platforms
[**createListingBulkDelistPreview**](ListingsApi.md#createListingBulkDelistPreview) | **POST** /v1/listings/bulk-delist-preview | Preview which marketplaces a delist would touch
[**createListingBulkDuplicate**](ListingsApi.md#createListingBulkDuplicate) | **POST** /v1/listings/bulk-duplicate | One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.
[**createListingBulkHardDelete**](ListingsApi.md#createListingBulkHardDelete) | **POST** /v1/listings/bulk-hard-delete | Permanently delete listings (live ones need allowLive)
[**createListingBulkRelist**](ListingsApi.md#createListingBulkRelist) | **POST** /v1/listings/bulk-relist | Bulk relist across platforms
[**createListingBulkUpdate**](ListingsApi.md#createListingBulkUpdate) | **POST** /v1/listings/bulk-update | Bulk update listing fields
[**createListingBulkUpdatePreview**](ListingsApi.md#createListingBulkUpdatePreview) | **POST** /v1/listings/bulk-update/preview | Preview a bulk listing field update
[**createListingById**](ListingsApi.md#createListingById) | **POST** /v1/listings/by-ids | Fetch hydrated listings by ID
[**createListingChangeSetRevert**](ListingsApi.md#createListingChangeSetRevert) | **POST** /v1/listings/change-sets/{id}/revert | Undo a change set.
[**createListingCheckDuplicate**](ListingsApi.md#createListingCheckDuplicate) | **POST** /v1/listings/check-duplicates | Check whether the seller already owns something matching this title/photo, and what to do about it.
[**createListingCombine**](ListingsApi.md#createListingCombine) | **POST** /v1/listings/combine | Combine duplicate listings into one: sums their stock, delists and archives the rest.
[**createListingCsvExport**](ListingsApi.md#createListingCsvExport) | **POST** /v1/listings/csv/export | Export listings as CSV: the listings list query as &#x60;filter&#x60;, or &#x60;listingIds&#x60;, with &#x60;columns&#x60; [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).
[**createListingCsvImportCommit**](ListingsApi.md#createListingCsvImportCommit) | **POST** /v1/listings/csv/import/commit | Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.
[**createListingCsvImportValidate**](ListingsApi.md#createListingCsvImportValidate) | **POST** /v1/listings/csv/import/validate | Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.
[**createListingDelistOutcomeRetry**](ListingsApi.md#createListingDelistOutcomeRetry) | **POST** /v1/listings/delist-outcomes/{id}/retry | Retry a sale&#39;s failed delist on one marketplace.
[**createListingDiscrepancyResolve**](ListingsApi.md#createListingDiscrepancyResolve) | **POST** /v1/listings/{id}/discrepancies/{discrepancyId}/resolve | Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.
[**createListingDuplicate**](ListingsApi.md#createListingDuplicate) | **POST** /v1/listings/{id}/duplicate | Copy a listing into 1-50 new drafts titled like the original (no \&quot;[COPY]\&quot; suffix; &#x60;duplicatedFromId&#x60; links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).
[**createListingImportByUrl**](ListingsApi.md#createListingImportByUrl) | **POST** /v1/listings/{id}/import-by-url | Attach a real platform listing to this listing by pasting its live URL.
[**createListingIssueDismiss**](ListingsApi.md#createListingIssueDismiss) | **POST** /v1/listings/issues/{key}/dismiss | Dismiss a listing issue for 7 or 30 days, or for good.
[**createListingIssueFix**](ListingsApi.md#createListingIssueFix) | **POST** /v1/listings/issues/{key}/fix | Run a listing issue&#39;s one-click fix.
[**createListingMagicFill**](ListingsApi.md#createListingMagicFill) | **POST** /v1/listings/{id}/magic-fill | Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.
[**createListingMarketplaceFit**](ListingsApi.md#createListingMarketplaceFit) | **POST** /v1/listings/marketplace-fit | Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.
[**createListingMerge**](ListingsApi.md#createListingMerge) | **POST** /v1/listings/merge | Merge the same item listed on different marketplaces into one listing; all stay live.
[**createListingPhotoCleanup**](ListingsApi.md#createListingPhotoCleanup) | **POST** /v1/listings/photos/cleanup | Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan&#39;s monthly photo edits (failed photos are free). Returns a jobId to poll.
[**createListingPhotoVariantRevert**](ListingsApi.md#createListingPhotoVariantRevert) | **POST** /v1/listings/photos/variants/{variantId}/revert | Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).
[**createListingProposal**](ListingsApi.md#createListingProposal) | **POST** /v1/listings/proposals | Propose listing changes for review.
[**createListingProposalApply**](ListingsApi.md#createListingProposalApply) | **POST** /v1/listings/proposals/{id}/apply | Approve proposed changes.
[**createListingProposalRegenerate**](ListingsApi.md#createListingProposalRegenerate) | **POST** /v1/listings/proposals/{id}/regenerate | Rewrite proposed changes with a new instruction.
[**createListingProposalReject**](ListingsApi.md#createListingProposalReject) | **POST** /v1/listings/proposals/{id}/reject | Reject proposed changes.
[**createListingPublishTaskDiscard**](ListingsApi.md#createListingPublishTaskDiscard) | **POST** /v1/listings/publish-tasks/{id}/discard | Discard a failed publish task.
[**createListingPublishTaskRetry**](ListingsApi.md#createListingPublishTaskRetry) | **POST** /v1/listings/publish-tasks/retry | Retry failed publish tasks.
[**createListingRevisionRestore**](ListingsApi.md#createListingRevisionRestore) | **POST** /v1/listings/{id}/revisions/{revisionId}/restore | Restore a listing to an earlier version.
[**createListingSchedule**](ListingsApi.md#createListingSchedule) | **POST** /v1/listings/schedule | Schedule a publish, delist or relist of listings for a time, or on a drip over days.
[**createListingSearchParse**](ListingsApi.md#createListingSearchParse) | **POST** /v1/listings/search/parse | Turn a request in words (\&quot;sold Nike over $50 this month\&quot;) into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in &#x60;dropped&#x60;.
[**createListingTagBulk**](ListingsApi.md#createListingTagBulk) | **POST** /v1/listings/tags/bulk | Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). &#x60;dryRun&#x60; reports what would change.
[**createListingTagRename**](ListingsApi.md#createListingTagRename) | **POST** /v1/listings/tags/rename | Rename a tag on every listing; merges into &#x60;to&#x60; when it already exists.
[**createListingUnschedule**](ListingsApi.md#createListingUnschedule) | **POST** /v1/listings/{id}/unschedule | Take a listing off the scheduled queue.
[**createListingWordCheck**](ListingsApi.md#createListingWordCheck) | **POST** /v1/listings/word-check | Check a listing&#39;s words against the store&#39;s word alerts.
[**createListingWordRule**](ListingsApi.md#createListingWordRule) | **POST** /v1/listing-word-rules | Add a word alert to the store.
[**createLiveDestination**](ListingsApi.md#createLiveDestination) | **POST** /v1/live/destinations | Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.
[**createLiveDestinationTest**](ListingsApi.md#createLiveDestinationTest) | **POST** /v1/live/destinations/{id}/test | Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.
[**createLiveStream**](ListingsApi.md#createLiveStream) | **POST** /v1/live-streams | Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); &#x60;fromVault&#x60; names those that ship from your Crossly vault.
[**createLiveStreamClip**](ListingsApi.md#createLiveStreamClip) | **POST** /v1/live-streams/{id}/clips | Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.
[**createLiveStreamConnection**](ListingsApi.md#createLiveStreamConnection) | **POST** /v1/live-streams/{id}/connection | The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured&#x3D;false (with a reason) when the deployment has no streaming provider.
[**createLiveStreamConnectionRotate**](ListingsApi.md#createLiveStreamConnectionRotate) | **POST** /v1/live-streams/{id}/connection/rotate | Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.
[**createLiveStreamEnd**](ListingsApi.md#createLiveStreamEnd) | **POST** /v1/live-streams/{id}/end | End the show. Idempotent.
[**createLiveStreamNextLineup**](ListingsApi.md#createLiveStreamNextLineup) | **POST** /v1/live-streams/next/lineup | Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.
[**createLiveStreamPinLaunch**](ListingsApi.md#createLiveStreamPinLaunch) | **POST** /v1/live-streams/{id}/pin-launch | Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns &#x60;{ ok }&#x60;.
[**createLiveStreamStart**](ListingsApi.md#createLiveStreamStart) | **POST** /v1/live-streams/{id}/start | Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.
[**createPassport**](ListingsApi.md#createPassport) | **POST** /v1/passports | Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).
[**createPassportDraft**](ListingsApi.md#createPassportDraft) | **POST** /v1/passports/drafts | Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.
[**createPassportDraftActivate**](ListingsApi.md#createPassportDraftActivate) | **POST** /v1/passports/drafts/{id}/activate | Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.
[**createPassportDraftCaptureLink**](ListingsApi.md#createPassportDraftCaptureLink) | **POST** /v1/passports/drafts/{id}/capture-link | A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.
[**createPassportPrint**](ListingsApi.md#createPassportPrint) | **POST** /v1/passports/print | Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.
[**createPassportRevoke**](ListingsApi.md#createPassportRevoke) | **POST** /v1/passports/{id}/revoke | Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.
[**createPassportTag**](ListingsApi.md#createPassportTag) | **POST** /v1/passports/{id}/tag | Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.
[**createRentalBulkRentable**](ListingsApi.md#createRentalBulkRentable) | **POST** /v1/rentals/bulk-rentable | Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).
[**createShopLimitRequest**](ListingsApi.md#createShopLimitRequest) | **POST** /v1/shop-limits/requests | Ask for a higher Crossly Shop selling limit.
[**createStory**](ListingsApi.md#createStory) | **POST** /v1/stories | Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.
[**createVariationGroup**](ListingsApi.md#createVariationGroup) | **POST** /v1/variation-groups | Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\&quot;buy any 3\&quot;).
[**createVariationGroupGenerate**](ListingsApi.md#createVariationGroupGenerate) | **POST** /v1/variation-groups/generate | Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.
[**createVariationGroupGenerateMatrix**](ListingsApi.md#createVariationGroupGenerateMatrix) | **POST** /v1/variation-groups/generate-matrix | Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.
[**createVariationGroupPublish**](ListingsApi.md#createVariationGroupPublish) | **POST** /v1/variation-groups/{id}/publish | Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.
[**createVideoStudioFinalize**](ListingsApi.md#createVideoStudioFinalize) | **POST** /v1/video-studio/finalize | Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing&#39;s video.
[**createVideoStudioUploadUrl**](ListingsApi.md#createVideoStudioUploadUrl) | **POST** /v1/video-studio/upload-url | Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.
[**deleteEvent**](ListingsApi.md#deleteEvent) | **DELETE** /v1/events/{id} | Delete a draft, or cancel a published event (its page then says it was called off).
[**deleteListing**](ListingsApi.md#deleteListing) | **DELETE** /v1/listings/{id} | Delist a listing (optionally narrowed to specific platforms via ?platforms&#x3D;).
[**deleteListingTag**](ListingsApi.md#deleteListingTag) | **DELETE** /v1/listings/tags/{tag} | Remove a tag (any case) from every listing.
[**deleteListingWordRule**](ListingsApi.md#deleteListingWordRule) | **DELETE** /v1/listing-word-rules/{id} | Remove a word alert.
[**deleteLiveClip**](ListingsApi.md#deleteLiveClip) | **DELETE** /v1/live-clips/{clipId} | Take a clip down.
[**deleteLiveDestination**](ListingsApi.md#deleteLiveDestination) | **DELETE** /v1/live/destinations/{id} | Remove a simulcast destination. Refused while a live show is sending to it.
[**deleteLiveStreamPinLaunch**](ListingsApi.md#deleteLiveStreamPinLaunch) | **DELETE** /v1/live-streams/{id}/pin-launch | Unpin the launch from your live show. Returns &#x60;{ ok }&#x60;.
[**deleteRentalOffer**](ListingsApi.md#deleteRentalOffer) | **DELETE** /v1/rentals/offers/{platformListingId} | Stop offering a listing for rent (existing bookings stand).
[**deleteStory**](ListingsApi.md#deleteStory) | **DELETE** /v1/stories/{id} | Take one story slide down before it expires.
[**deleteVariationGroup**](ListingsApi.md#deleteVariationGroup) | **DELETE** /v1/variation-groups/{id} | Dissolve a group. Its options stay as ordinary listings.
[**getEvent**](ListingsApi.md#getEvent) | **GET** /v1/events/{id} | One of your events.
[**getEventAnalytic**](ListingsApi.md#getEventAnalytic) | **GET** /v1/events/{id}/analytics | Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).
[**getListing**](ListingsApi.md#getListing) | **GET** /v1/listings/{id} | Get one listing with its platform rows.
[**getListingChangeSet**](ListingsApi.md#getListingChangeSet) | **GET** /v1/listings/change-sets/{id} | Get a change set with its revisions.
[**getListingCsvColumn**](ListingsApi.md#getListingCsvColumn) | **GET** /v1/listings/csv/columns | The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.
[**getListingDefault**](ListingsApi.md#getListingDefault) | **GET** /v1/listing-defaults | Get the store&#39;s listing defaults.
[**getListingFacet**](ListingsApi.md#getListingFacet) | **GET** /v1/listings/facets | Distinct brands + categories across listings + inventory.
[**getListingPhotoCleanup**](ListingsApi.md#getListingPhotoCleanup) | **GET** /v1/listings/photos/cleanup/{jobId} | A photo cleanup&#39;s progress and every photo it replaced (sourceUrl → url, with the variant id to revert).
[**getListingProposal**](ListingsApi.md#getListingProposal) | **GET** /v1/listings/proposals/{id} | Get a proposal with its items.
[**getListingReadiness**](ListingsApi.md#getListingReadiness) | **GET** /v1/listings/{id}/readiness | Check whether a listing has everything each marketplace requires before publishing.
[**getListingSkuExist**](ListingsApi.md#getListingSkuExist) | **GET** /v1/listings/sku-exists | Check whether a SKU is already used by one of this user&#39;s items.
[**getListingWordRule**](ListingsApi.md#getListingWordRule) | **GET** /v1/listing-word-rules | List the store&#39;s word alerts.
[**getLiveDestination**](ListingsApi.md#getLiveDestination) | **GET** /v1/live/destinations | The store&#39;s simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported&#x3D;false when this deployment&#39;s video provider cannot re-broadcast.
[**getLiveSetting**](ListingsApi.md#getLiveSetting) | **GET** /v1/live-settings | The store&#39;s live-show defaults: the control room&#39;s preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool&#39;s starting entry rule (follow | comment + keyword | tip) and winner count.
[**getLiveShowUpcoming**](ListingsApi.md#getLiveShowUpcoming) | **GET** /v1/live/shows/upcoming | Your shows that can still take listings (scheduled or live), soonest first. include&#x3D;whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).
[**getLiveStreamAnalytic**](ListingsApi.md#getLiveStreamAnalytic) | **GET** /v1/live-streams/{id}/analytics | A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.
[**getLiveStreamDestination**](ListingsApi.md#getLiveStreamDestination) | **GET** /v1/live-streams/{id}/destinations | Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly&#39;s chat and checkout.
[**getLiveStreamPromote**](ListingsApi.md#getLiveStreamPromote) | **GET** /v1/live-streams/{id}/promote | A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).
[**getLiveStreamPromoteSetting**](ListingsApi.md#getLiveStreamPromoteSetting) | **GET** /v1/live-streams/promote-settings | Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).
[**getLiveStreamRecap**](ListingsApi.md#getLiveStreamRecap) | **GET** /v1/live-streams/{id}/recap | The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.
[**getPassport**](ListingsApi.md#getPassport) | **GET** /v1/passports/{id} | One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.
[**getPassportDraft**](ListingsApi.md#getPassportDraft) | **GET** /v1/passports/drafts/{id} | A passport draft and its passports (photos, serial, tag and label state of each).
[**getPassportPrint**](ListingsApi.md#getPassportPrint) | **GET** /v1/passports/print/{jobId} | Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.
[**getPricingSetting**](ListingsApi.md#getPricingSetting) | **GET** /v1/pricing/settings | Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.
[**getPricingSoldComp**](ListingsApi.md#getPricingSoldComp) | **GET** /v1/pricing/sold-comps | What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.
[**getRentalPolicy**](ListingsApi.md#getRentalPolicy) | **GET** /v1/rentals/policy | The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.
[**getRentalSetting**](ListingsApi.md#getRentalSetting) | **GET** /v1/rentals/settings | The store’s rental defaults (every item inherits them) and its payout timing.
[**getShopLimit**](ListingsApi.md#getShopLimit) | **GET** /v1/shop-limits | Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.
[**getStockxCatalog**](ListingsApi.md#getStockxCatalog) | **GET** /v1/stockx/catalog | Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.
[**getStockxCatalogVariantMarketData**](ListingsApi.md#getStockxCatalogVariantMarketData) | **GET** /v1/stockx/catalog/{productId}/variants/{variantId}/market-data | Lowest ask, highest bid and suggested prices for one StockX size.
[**getStoryAnalytic**](ListingsApi.md#getStoryAnalytic) | **GET** /v1/stories/{id}/analytics | One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.
[**listCalendar**](ListingsApi.md#listCalendar) | **GET** /v1/calendar | Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.
[**listEventAttendees**](ListingsApi.md#listEventAttendees) | **GET** /v1/events/{id}/attendees | Who RSVPd: display name, avatar, going or interested, and when. No contact details.
[**listEvents**](ListingsApi.md#listEvents) | **GET** /v1/events | Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.
[**listListingAiDetections**](ListingsApi.md#listListingAiDetections) | **GET** /v1/listings/{id}/ai-detections | Crossly&#39;s AI-image detections for a listing&#39;s photos.
[**listListingChangeSets**](ListingsApi.md#listListingChangeSets) | **GET** /v1/listings/change-sets | List change sets (edits that can be undone).
[**listListingDelistOutcomes**](ListingsApi.md#listListingDelistOutcomes) | **GET** /v1/listings/delist-outcomes | List delist outcomes: per sale, what happened on every other marketplace.
[**listListingDiscrepancies**](ListingsApi.md#listListingDiscrepancies) | **GET** /v1/listings/{id}/discrepancies | List detected marketplace-drift discrepancies for a listing.
[**listListingIds**](ListingsApi.md#listListingIds) | **GET** /v1/listings/ids | Filter listings → return matching id list (no pagination).
[**listListingIssues**](ListingsApi.md#listListingIssues) | **GET** /v1/listings/issues | List listing issues: what needs attention across the inventory, each with a one-click fix.
[**listListingProposals**](ListingsApi.md#listListingProposals) | **GET** /v1/listings/proposals | List proposed listing changes.
[**listListingPublishTasks**](ListingsApi.md#listListingPublishTasks) | **GET** /v1/listings/publish-tasks | List publish tasks (the Publishing queue).
[**listListingRevisions**](ListingsApi.md#listListingRevisions) | **GET** /v1/listings/{id}/revisions | List a listing&#39;s revisions.
[**listListingScheduled**](ListingsApi.md#listListingScheduled) | **GET** /v1/listings/scheduled | List the scheduled queue: every publish, delist and relist booked in a window, soonest first.
[**listListingTagSuggest**](ListingsApi.md#listListingTagSuggest) | **GET** /v1/listings/tags/suggest | Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); &#x60;known&#x60; &#x3D; you already use the tag.
[**listListingTags**](ListingsApi.md#listListingTags) | **GET** /v1/listings/tags | Your listing tags with how many listings carry each, most used first (case-insensitive; &#x60;q&#x60; filters).
[**listListings**](ListingsApi.md#listListings) | **GET** /v1/listings | List active platform listings.
[**listLiveStreamClips**](ListingsApi.md#listLiveStreamClips) | **GET** /v1/live-streams/{id}/clips | The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.
[**listLiveStreams**](ListingsApi.md#listLiveStreams) | **GET** /v1/live-streams | Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.
[**listPassportEvents**](ListingsApi.md#listPassportEvents) | **GET** /v1/passports/{id}/events | A passport’s event history, newest first (never a buyer or a price).
[**listPassportPrintTargets**](ListingsApi.md#listPassportPrintTargets) | **GET** /v1/passports/print-targets | Your printer agents (online, printers, default) and the passport label templates each can print.
[**listPassports**](ListingsApi.md#listPassports) | **GET** /v1/passports | Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.
[**listRentalOffers**](ListingsApi.md#listRentalOffers) | **GET** /v1/rentals/offers | What you offer for rent. Each offer carries &#x60;policy&#x60;: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with &#x60;returnPolicyOverride&#x60; when the offer writes its own return text.
[**listStockxCatalogVariants**](ListingsApi.md#listStockxCatalogVariants) | **GET** /v1/stockx/catalog/{productId}/variants | List the sizes (variants) of a StockX catalog product.
[**listStories**](ListingsApi.md#listStories) | **GET** /v1/stories | Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.
[**listStoryAuto**](ListingsApi.md#listStoryAuto) | **GET** /v1/stories/auto | Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.
[**updateEvent**](ListingsApi.md#updateEvent) | **PATCH** /v1/events/{id} | Edit an event. Omitted fields are unchanged; null clears.
[**updateHotspot**](ListingsApi.md#updateHotspot) | **PUT** /v1/hotspots | Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.
[**updateListing**](ListingsApi.md#updateListing) | **PATCH** /v1/listings/{id} | Edit a listing and fan out update jobs to existing platform listings.
[**updateListingAssignee**](ListingsApi.md#updateListingAssignee) | **PATCH** /v1/listings/assignee | Assign many listings to a teammate, round robin across several, or unassign them (null).
[**updateListingAssigneeById**](ListingsApi.md#updateListingAssigneeById) | **PATCH** /v1/listings/{id}/assignee | Assign one listing to a teammate, or unassign it (null).
[**updateListingCsvPreset**](ListingsApi.md#updateListingCsvPreset) | **PUT** /v1/listings/csv/presets | Replace the store&#39;s saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).
[**updateListingCustom**](ListingsApi.md#updateListingCustom) | **PUT** /v1/listings/{id}/customs | Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.
[**updateListingDefault**](ListingsApi.md#updateListingDefault) | **PUT** /v1/listing-defaults | Update the store&#39;s listing defaults.
[**updateListingPlatformListing**](ListingsApi.md#updateListingPlatformListing) | **PATCH** /v1/listings/{id}/platform-listings/{plId} | Set one marketplace copy&#39;s price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy&#39;s own currency.
[**updateListingWordRule**](ListingsApi.md#updateListingWordRule) | **PATCH** /v1/listing-word-rules/{id} | Change a word alert.
[**updateLiveDestination**](ListingsApi.md#updateLiveDestination) | **PATCH** /v1/live/destinations/{id} | Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).
[**updateLiveSetting**](ListingsApi.md#updateLiveSetting) | **PUT** /v1/live-settings | Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.
[**updateLiveStream**](ListingsApi.md#updateLiveStream) | **PATCH** /v1/live-streams/{id} | Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).
[**updateLiveStreamDestination**](ListingsApi.md#updateLiveStreamDestination) | **PUT** /v1/live-streams/{id}/destinations | Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.
[**updateLiveStreamLineup**](ListingsApi.md#updateLiveStreamLineup) | **PUT** /v1/live-streams/{id}/lineup | Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. &#x60;fromVault&#x60; names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted &#x3D; every item keeps its source): when one sells the vault ships it, you never pack it.
[**updateLiveStreamPromote**](ListingsApi.md#updateLiveStreamPromote) | **PUT** /v1/live-streams/{id}/promote | Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.
[**updateLiveStreamPromoteSetting**](ListingsApi.md#updateLiveStreamPromoteSetting) | **PUT** /v1/live-streams/promote-settings | Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.
[**updatePassport**](ListingsApi.md#updatePassport) | **PATCH** /v1/passports/{id} | Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).
[**updatePassportDraft**](ListingsApi.md#updatePassportDraft) | **PATCH** /v1/passports/drafts/{id} | Move a draft to a step, pick its label template, add items or remove draft passports.
[**updatePricingSetting**](ListingsApi.md#updatePricingSetting) | **PUT** /v1/pricing/settings | Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.
[**updateRentalOffer**](ListingsApi.md#updateRentalOffer) | **PUT** /v1/rentals/offers/{platformListingId} | Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.
[**updateRentalSetting**](ListingsApi.md#updateRentalSetting) | **PUT** /v1/rentals/settings | Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).
[**updateStoryAuto**](ListingsApi.md#updateStoryAuto) | **PUT** /v1/stories/auto/{kind} | Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.
[**updateVariationGroup**](ListingsApi.md#updateVariationGroup) | **PATCH** /v1/variation-groups/{id} | Retitle a group, rename its axis, or change a group&#39;s purchase rule (written into every member&#39;s description).


<a name="createAiDetectionDispute"></a>
# **createAiDetectionDispute**
> CreateAiDetectionDisputeResponse createAiDetectionDispute(id).execute();

Dispute an AI-image detection on your photo (sends it to Crossly review).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      CreateAiDetectionDisputeResponse result = apiInstance.createAiDetectionDispute(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createAiDetectionDispute");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**CreateAiDetectionDisputeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createEvent"></a>
# **createEvent**
> EventResponse createEvent(createEventRequest).execute();

Create an event. A draft unless publish:true. Linked listings, the live show, the drop and the discount code must all be yours.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateEventRequest createEventRequest = new CreateEventRequest(); // CreateEventRequest | 
    try {
      EventResponse result = apiInstance.createEvent(createEventRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createEvent");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createEventRequest** | **CreateEventRequest**|  |

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createEventPublish"></a>
# **createEventPublish**
> EventResponse createEventPublish(id).execute();

Publish an event: its page goes live, and with notifyFollowers your followers are told once.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      EventResponse result = apiInstance.createEventPublish(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createEventPublish");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListing"></a>
# **createListing**
> CreateListingResponse createListing(createListingRequest).execute();

Create a listing and fan out crosspost jobs across platforms.

Listing fields go in &#x60;data&#x60;. Channel apps can also send &#x60;categoryId&#x60; (GET /v1/categories/search), &#x60;itemSpecifics&#x60; (validated against GET /v1/categories/:id/aspects; &#x60;warnings&#x60; lists soft problems), &#x60;condition&#x60;, &#x60;brand&#x60;, per-marketplace &#x60;overrides&#x60; and &#x60;policies&#x60; (preset ids from GET /v1/policies), folded in the way the web form does: an override replaces the master value on that marketplace, anything derived only fills blanks.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingRequest createListingRequest = new CreateListingRequest(); // CreateListingRequest | 
    try {
      CreateListingResponse result = apiInstance.createListing(createListingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListing");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingRequest** | **CreateListingRequest**|  |

### Return type

**CreateListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulk"></a>
# **createListingBulk**
> CreateListingBulkResponse createListingBulk(createListingBulkRequest).execute();

Create up to 50 listings in one call, with a result per item.

Each item is a POST /v1/listings body plus a required &#x60;clientReferenceId&#x60; (your id for it). Items run in order and independently: &#x60;data[i].status&#x60; is &#x60;created&#x60;, &#x60;existing&#x60; (that reference was already used — the listing is returned, nothing is created) or &#x60;error&#x60; with the code the single route would give. &#x60;error&#x60; means no listing exists for the item. A listing that was saved but could not be sent to a platform (e.g. no weight) is &#x60;created&#x60;, with that platform in &#x60;skipped&#x60; (reason, code, details). &#x60;meta&#x60; counts each. Retrying a batch only creates what is missing.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkRequest createListingBulkRequest = new CreateListingBulkRequest(); // CreateListingBulkRequest | 
    try {
      CreateListingBulkResponse result = apiInstance.createListingBulk(createListingBulkRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulk");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkRequest** | **CreateListingBulkRequest**|  |

### Return type

**CreateListingBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkAttachShow"></a>
# **createListingBulkAttachShow**
> CreateListingBulkAttachShowResponse createListingBulkAttachShow().execute();

Add listings to a show. source crossly: each listing’s Crossly copy joins the show’s lineup (mode lineup). source whatnot: the listing’s Whatnot tab records the show (mode lineup, reserved_for_live or flash_sale with flash.percent).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      CreateListingBulkAttachShowResponse result = apiInstance.createListingBulkAttachShow()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkAttachShow");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateListingBulkAttachShowResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkAutomation"></a>
# **createListingBulkAutomation**
> CreateListingBulkAutomationResponse createListingBulkAutomation().execute();

Run a one-click bulk automation (offers, share, relist, price drop) on a selection.

Body &#x60;{ verb, listingIds, params, filters? }&#x60;. &#x60;verb&#x60;: &#x60;offer_likers&#x60; (params &#x60;{ percent | amountCents, base?: \&quot;current\&quot; | \&quot;original\&quot;, shippingDiscount?, message?, platforms? }&#x60;: a private offer to likers, and to eBay watchers; each marketplace&#39;s minimum discount, cooldown and per-listing count apply, and no offer goes below the seller&#39;s offer floor or break-even), &#x60;share&#x60; (&#x60;{ platforms? }&#x60;), &#x60;relist&#x60; (&#x60;{ platforms?, minAgeDays? }&#x60;) or &#x60;price_drop&#x60; (&#x60;{ percent | amountCents, floorCents?, platforms? }&#x60;). Up to 500 listings. Each listing comes back with &#x60;eligible&#x60;, the &#x60;platforms&#x60; it runs on and why any copy was &#x60;skipped&#x60;; &#x60;skippedWhy&#x60; counts the reasons. Starts one workflow run per kind of step (listed in &#x60;runs&#x60;, visible in the seller&#39;s Automation run history); the automation guardrails and plan limits apply to every step.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      CreateListingBulkAutomationResponse result = apiInstance.createListingBulkAutomation()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkAutomation");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateListingBulkAutomationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkAutomationPreview"></a>
# **createListingBulkAutomationPreview**
> CreateAiExtractReceiptResponse createListingBulkAutomationPreview().execute();

Preview a one-click bulk automation: which listings are eligible and why the others are skipped.

Body &#x60;{ verb, listingIds, params, filters? }&#x60;. &#x60;verb&#x60;: &#x60;offer_likers&#x60; (params &#x60;{ percent | amountCents, base?: \&quot;current\&quot; | \&quot;original\&quot;, shippingDiscount?, message?, platforms? }&#x60;: a private offer to likers, and to eBay watchers; each marketplace&#39;s minimum discount, cooldown and per-listing count apply, and no offer goes below the seller&#39;s offer floor or break-even), &#x60;share&#x60; (&#x60;{ platforms? }&#x60;), &#x60;relist&#x60; (&#x60;{ platforms?, minAgeDays? }&#x60;) or &#x60;price_drop&#x60; (&#x60;{ percent | amountCents, floorCents?, platforms? }&#x60;). Up to 500 listings. Each listing comes back with &#x60;eligible&#x60;, the &#x60;platforms&#x60; it runs on and why any copy was &#x60;skipped&#x60;; &#x60;skippedWhy&#x60; counts the reasons. Changes nothing.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      CreateAiExtractReceiptResponse result = apiInstance.createListingBulkAutomationPreview()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkAutomationPreview");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateAiExtractReceiptResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkCheckStatus"></a>
# **createListingBulkCheckStatus**
> CreateListingBulkDeleteResponse createListingBulkCheckStatus(createListingBulkDeleteRequest).execute();

Check listing status on platforms

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkDeleteRequest createListingBulkDeleteRequest = new CreateListingBulkDeleteRequest(); // CreateListingBulkDeleteRequest | 
    try {
      CreateListingBulkDeleteResponse result = apiInstance.createListingBulkCheckStatus(createListingBulkDeleteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkCheckStatus");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkCrosspost"></a>
# **createListingBulkCrosspost**
> CreateListingBulkCrosspostResponse createListingBulkCrosspost(createListingBulkCrosspostRequest).execute();

Bulk crosspost (no delist phase)

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkCrosspostRequest createListingBulkCrosspostRequest = new CreateListingBulkCrosspostRequest(); // CreateListingBulkCrosspostRequest | 
    try {
      CreateListingBulkCrosspostResponse result = apiInstance.createListingBulkCrosspost(createListingBulkCrosspostRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkCrosspost");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkCrosspostRequest** | **CreateListingBulkCrosspostRequest**|  |

### Return type

**CreateListingBulkCrosspostResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkCrosspostPreflight"></a>
# **createListingBulkCrosspostPreflight**
> CreateListingBulkCrosspostPreflightResponse createListingBulkCrosspostPreflight(createListingBulkCrosspostPreflightRequest).execute();

Preflight a bulk crosspost: which marketplaces can take the selection

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkCrosspostPreflightRequest createListingBulkCrosspostPreflightRequest = new CreateListingBulkCrosspostPreflightRequest(); // CreateListingBulkCrosspostPreflightRequest | 
    try {
      CreateListingBulkCrosspostPreflightResponse result = apiInstance.createListingBulkCrosspostPreflight(createListingBulkCrosspostPreflightRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkCrosspostPreflight");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkCrosspostPreflightRequest** | **CreateListingBulkCrosspostPreflightRequest**|  |

### Return type

**CreateListingBulkCrosspostPreflightResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkDelete"></a>
# **createListingBulkDelete**
> CreateListingBulkDeleteResponse createListingBulkDelete(createListingBulkDeleteRequest).execute();

Bulk archive + delist

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkDeleteRequest createListingBulkDeleteRequest = new CreateListingBulkDeleteRequest(); // CreateListingBulkDeleteRequest | 
    try {
      CreateListingBulkDeleteResponse result = apiInstance.createListingBulkDelete(createListingBulkDeleteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkDelete");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkDelist"></a>
# **createListingBulkDelist**
> CreateListingBulkDeleteResponse createListingBulkDelist(createListingBulkDeleteRequest).execute();

Bulk delist from platforms

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkDeleteRequest createListingBulkDeleteRequest = new CreateListingBulkDeleteRequest(); // CreateListingBulkDeleteRequest | 
    try {
      CreateListingBulkDeleteResponse result = apiInstance.createListingBulkDelist(createListingBulkDeleteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkDelist");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkDelistPreview"></a>
# **createListingBulkDelistPreview**
> CreateListingBulkDelistPreviewResponse createListingBulkDelistPreview(createListingBulkDeleteRequest).execute();

Preview which marketplaces a delist would touch

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkDeleteRequest createListingBulkDeleteRequest = new CreateListingBulkDeleteRequest(); // CreateListingBulkDeleteRequest | 
    try {
      CreateListingBulkDelistPreviewResponse result = apiInstance.createListingBulkDelistPreview(createListingBulkDeleteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkDelistPreview");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkDelistPreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkDuplicate"></a>
# **createListingBulkDuplicate**
> CreateListingBulkDuplicateResponse createListingBulkDuplicate(createListingBulkDuplicateRequest).execute();

One draft copy of each listing (1-100), titled like the original. A listing that cannot be copied is reported on its row; after a plan-limit refusal the rest are reported refused.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkDuplicateRequest createListingBulkDuplicateRequest = new CreateListingBulkDuplicateRequest(); // CreateListingBulkDuplicateRequest | 
    try {
      CreateListingBulkDuplicateResponse result = apiInstance.createListingBulkDuplicate(createListingBulkDuplicateRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkDuplicate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDuplicateRequest** | **CreateListingBulkDuplicateRequest**|  |

### Return type

**CreateListingBulkDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkHardDelete"></a>
# **createListingBulkHardDelete**
> CreateListingBulkHardDeleteResponse createListingBulkHardDelete(createListingBulkDeleteRequest).execute();

Permanently delete listings (live ones need allowLive)

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkDeleteRequest createListingBulkDeleteRequest = new CreateListingBulkDeleteRequest(); // CreateListingBulkDeleteRequest | 
    try {
      CreateListingBulkHardDeleteResponse result = apiInstance.createListingBulkHardDelete(createListingBulkDeleteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkHardDelete");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkDeleteRequest** | **CreateListingBulkDeleteRequest**|  |

### Return type

**CreateListingBulkHardDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkRelist"></a>
# **createListingBulkRelist**
> CreateListingBulkDeleteResponse createListingBulkRelist(createListingBulkRelistRequest).execute();

Bulk relist across platforms

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkRelistRequest createListingBulkRelistRequest = new CreateListingBulkRelistRequest(); // CreateListingBulkRelistRequest | 
    try {
      CreateListingBulkDeleteResponse result = apiInstance.createListingBulkRelist(createListingBulkRelistRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkRelist");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkRelistRequest** | **CreateListingBulkRelistRequest**|  |

### Return type

**CreateListingBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkUpdate"></a>
# **createListingBulkUpdate**
> CreateListingBulkUpdateResponse createListingBulkUpdate(createListingBulkUpdateRequest).execute();

Bulk update listing fields

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkUpdateRequest createListingBulkUpdateRequest = new CreateListingBulkUpdateRequest(); // CreateListingBulkUpdateRequest | 
    try {
      CreateListingBulkUpdateResponse result = apiInstance.createListingBulkUpdate(createListingBulkUpdateRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkUpdate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkUpdateRequest** | **CreateListingBulkUpdateRequest**|  |

### Return type

**CreateListingBulkUpdateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingBulkUpdatePreview"></a>
# **createListingBulkUpdatePreview**
> CreateListingBulkUpdatePreviewResponse createListingBulkUpdatePreview(createListingBulkUpdatePreviewRequest).execute();

Preview a bulk listing field update

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingBulkUpdatePreviewRequest createListingBulkUpdatePreviewRequest = new CreateListingBulkUpdatePreviewRequest(); // CreateListingBulkUpdatePreviewRequest | 
    try {
      CreateListingBulkUpdatePreviewResponse result = apiInstance.createListingBulkUpdatePreview(createListingBulkUpdatePreviewRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingBulkUpdatePreview");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingBulkUpdatePreviewRequest** | **CreateListingBulkUpdatePreviewRequest**|  |

### Return type

**CreateListingBulkUpdatePreviewResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingById"></a>
# **createListingById**
> CreateListingByIdResponse createListingById(createListingByIdRequest).execute();

Fetch hydrated listings by ID

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingByIdRequest createListingByIdRequest = new CreateListingByIdRequest(); // CreateListingByIdRequest | 
    try {
      CreateListingByIdResponse result = apiInstance.createListingById(createListingByIdRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingById");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingByIdRequest** | **CreateListingByIdRequest**|  |

### Return type

**CreateListingByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingChangeSetRevert"></a>
# **createListingChangeSetRevert**
> CreateListingChangeSetRevertResponse createListingChangeSetRevert(id).execute();

Undo a change set.

Puts every listing of the change set back to its old values and pushes them to the marketplaces. Returns &#x60;changeSetId&#x60; (the undo, itself undoable), &#x60;reverted&#x60;, &#x60;skipped&#x60; ([{ listingId, field }]) and &#x60;bulkJobId&#x60;. 409 &#x60;change_set_already_reverted&#x60; when it was undone already; 400 &#x60;change_set_nothing_to_revert&#x60; when every field was edited again since, &#x60;change_set_revert_too_large&#x60; over 100 listings for fields other than title / description / price.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      CreateListingChangeSetRevertResponse result = apiInstance.createListingChangeSetRevert(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingChangeSetRevert");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**CreateListingChangeSetRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingCheckDuplicate"></a>
# **createListingCheckDuplicate**
> CreateListingCheckDuplicateResponse createListingCheckDuplicate().createListingCheckDuplicateRequest(createListingCheckDuplicateRequest).execute();

Check whether the seller already owns something matching this title/photo, and what to do about it.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingCheckDuplicateRequest createListingCheckDuplicateRequest = new CreateListingCheckDuplicateRequest(); // CreateListingCheckDuplicateRequest | 
    try {
      CreateListingCheckDuplicateResponse result = apiInstance.createListingCheckDuplicate()
            .createListingCheckDuplicateRequest(createListingCheckDuplicateRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingCheckDuplicate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCheckDuplicateRequest** | **CreateListingCheckDuplicateRequest**|  | [optional]

### Return type

**CreateListingCheckDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingCombine"></a>
# **createListingCombine**
> CreateListingCombineResponse createListingCombine(createListingMergeRequest).execute();

Combine duplicate listings into one: sums their stock, delists and archives the rest.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingMergeRequest createListingMergeRequest = new CreateListingMergeRequest(); // CreateListingMergeRequest | 
    try {
      CreateListingCombineResponse result = apiInstance.createListingCombine(createListingMergeRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingCombine");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMergeRequest** | **CreateListingMergeRequest**|  |

### Return type

**CreateListingCombineResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingCsvExport"></a>
# **createListingCsvExport**
> String createListingCsvExport().execute();

Export listings as CSV: the listings list query as &#x60;filter&#x60;, or &#x60;listingIds&#x60;, with &#x60;columns&#x60; [{ key, header }] (default: every column). Round-trips through csv/import (keep the Id column to update instead of adding).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      String result = apiInstance.createListingCsvExport()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingCsvExport");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**String**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/csv, application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | A CSV file. |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingCsvImportCommit"></a>
# **createListingCsvImportCommit**
> CreateListingCsvImportCommitResponse createListingCsvImportCommit(createListingCsvImportCommitRequest).execute();

Import a listings CSV, all or nothing: rows without an Id become drafts, rows with one update only the cells that changed (blank cells are left alone). Any row problem is a 400 and nothing is written.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingCsvImportCommitRequest createListingCsvImportCommitRequest = new CreateListingCsvImportCommitRequest(); // CreateListingCsvImportCommitRequest | 
    try {
      CreateListingCsvImportCommitResponse result = apiInstance.createListingCsvImportCommit(createListingCsvImportCommitRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingCsvImportCommit");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCsvImportCommitRequest** | **CreateListingCsvImportCommitRequest**|  |

### Return type

**CreateListingCsvImportCommitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingCsvImportValidate"></a>
# **createListingCsvImportValidate**
> CreateListingCsvImportValidateResponse createListingCsvImportValidate(createListingCsvImportCommitRequest).execute();

Check a listings CSV (at most 1000 rows) without writing: drafts it adds, listings it changes, row problems.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingCsvImportCommitRequest createListingCsvImportCommitRequest = new CreateListingCsvImportCommitRequest(); // CreateListingCsvImportCommitRequest | 
    try {
      CreateListingCsvImportValidateResponse result = apiInstance.createListingCsvImportValidate(createListingCsvImportCommitRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingCsvImportValidate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingCsvImportCommitRequest** | **CreateListingCsvImportCommitRequest**|  |

### Return type

**CreateListingCsvImportValidateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingDelistOutcomeRetry"></a>
# **createListingDelistOutcomeRetry**
> CreateListingDelistOutcomeRetryResponse createListingDelistOutcomeRetry(id, createListingDelistOutcomeRetryRequest).execute();

Retry a sale&#39;s failed delist on one marketplace.

Returns { saleId, platform, code, message }: &#x60;pending&#x60; when the delist was sent again, &#x60;already_delisted&#x60; when the listing is no longer live there. 404 &#x60;not_found&#x60; without that outcome; 409 &#x60;conflict&#x60; when it did not fail.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    CreateListingDelistOutcomeRetryRequest createListingDelistOutcomeRetryRequest = new CreateListingDelistOutcomeRetryRequest(); // CreateListingDelistOutcomeRetryRequest | 
    try {
      CreateListingDelistOutcomeRetryResponse result = apiInstance.createListingDelistOutcomeRetry(id, createListingDelistOutcomeRetryRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingDelistOutcomeRetry");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **createListingDelistOutcomeRetryRequest** | **CreateListingDelistOutcomeRetryRequest**|  |

### Return type

**CreateListingDelistOutcomeRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingDiscrepancyResolve"></a>
# **createListingDiscrepancyResolve**
> CreateListingDiscrepancyResolveResponse createListingDiscrepancyResolve(id, discrepancyId, createListingDiscrepancyResolveRequest).execute();

Resolve a detected marketplace-drift discrepancy: accept the platform value, push ours back, relist to apply it, or dismiss.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    UUID discrepancyId = UUID.randomUUID(); // UUID | 
    CreateListingDiscrepancyResolveRequest createListingDiscrepancyResolveRequest = new CreateListingDiscrepancyResolveRequest(); // CreateListingDiscrepancyResolveRequest | 
    try {
      CreateListingDiscrepancyResolveResponse result = apiInstance.createListingDiscrepancyResolve(id, discrepancyId, createListingDiscrepancyResolveRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingDiscrepancyResolve");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **discrepancyId** | **UUID**|  |
 **createListingDiscrepancyResolveRequest** | **CreateListingDiscrepancyResolveRequest**|  |

### Return type

**CreateListingDiscrepancyResolveResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingDuplicate"></a>
# **createListingDuplicate**
> CreateListingDuplicateResponse createListingDuplicate(id, createListingDuplicateRequest).execute();

Copy a listing into 1-50 new drafts titled like the original (no \&quot;[COPY]\&quot; suffix; &#x60;duplicatedFromId&#x60; links back). Content, photos and overrides are copied; marketplace state, stats and sale state never are. Works on sold and archived listings too (list similar).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    CreateListingDuplicateRequest createListingDuplicateRequest = new CreateListingDuplicateRequest(); // CreateListingDuplicateRequest | 
    try {
      CreateListingDuplicateResponse result = apiInstance.createListingDuplicate(id, createListingDuplicateRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingDuplicate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **createListingDuplicateRequest** | **CreateListingDuplicateRequest**|  |

### Return type

**CreateListingDuplicateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingImportByUrl"></a>
# **createListingImportByUrl**
> CreateListingImportByUrlResponse createListingImportByUrl(id, createListingImportByUrlRequest).execute();

Attach a real platform listing to this listing by pasting its live URL.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    CreateListingImportByUrlRequest createListingImportByUrlRequest = new CreateListingImportByUrlRequest(); // CreateListingImportByUrlRequest | 
    try {
      CreateListingImportByUrlResponse result = apiInstance.createListingImportByUrl(id, createListingImportByUrlRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingImportByUrl");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **createListingImportByUrlRequest** | **CreateListingImportByUrlRequest**|  |

### Return type

**CreateListingImportByUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingIssueDismiss"></a>
# **createListingIssueDismiss**
> CreateListingIssueDismissResponse createListingIssueDismiss(key, createListingIssueDismissRequest).execute();

Dismiss a listing issue for 7 or 30 days, or for good.

Returns { key, until } (until null &#x3D; for good). The issue leaves the queue while it lasts.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String key = "key_example"; // String | The issue key (from GET /api/v1/listings/issues).
    CreateListingIssueDismissRequest createListingIssueDismissRequest = new CreateListingIssueDismissRequest(); // CreateListingIssueDismissRequest | 
    try {
      CreateListingIssueDismissResponse result = apiInstance.createListingIssueDismiss(key, createListingIssueDismissRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingIssueDismiss");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **String**| The issue key (from GET /api/v1/listings/issues). |
 **createListingIssueDismissRequest** | **CreateListingIssueDismissRequest**|  |

### Return type

**CreateListingIssueDismissResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingIssueFix"></a>
# **createListingIssueFix**
> CreateListingIssueFixResponse createListingIssueFix(key).execute();

Run a listing issue&#39;s one-click fix.

delist (sold_but_live, partially_delisted), push_quantity, apply_price (the suggested price), retry_publish, check_status or link_inventory. Returns { key, verb, status, message, bulkJobId }: status &#x60;queued&#x60; (sent to the marketplace), &#x60;done&#x60; or &#x60;cleared&#x60; (nothing left to fix). 400 &#x60;manual_fix&#x60; for add_sku.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String key = "key_example"; // String | The issue key (from GET /api/v1/listings/issues).
    try {
      CreateListingIssueFixResponse result = apiInstance.createListingIssueFix(key)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingIssueFix");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **key** | **String**| The issue key (from GET /api/v1/listings/issues). |

### Return type

**CreateListingIssueFixResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingMagicFill"></a>
# **createListingMagicFill**
> CreateListingMagicFillResponse createListingMagicFill(id, createListingMagicFillRequest).execute();

Auto-fill empty fields on one platform tab from the master listing + AI/deterministic taxonomy resolution.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    CreateListingMagicFillRequest createListingMagicFillRequest = new CreateListingMagicFillRequest(); // CreateListingMagicFillRequest | 
    try {
      CreateListingMagicFillResponse result = apiInstance.createListingMagicFill(id, createListingMagicFillRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingMagicFill");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **createListingMagicFillRequest** | **CreateListingMagicFillRequest**|  |

### Return type

**CreateListingMagicFillResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingMarketplaceFit"></a>
# **createListingMarketplaceFit**
> CreateListingMarketplaceFitResponse createListingMarketplaceFit(createListingMarketplaceFitRequest).execute();

Rank your marketplaces for an item: est. net after fees and price rules, days to sell, sell-through.

Pass &#x60;listingIds&#x60; (up to 200), or describe the item with &#x60;categoryId&#x60; (master category), &#x60;brand&#x60; and &#x60;price&#x60; (major units); &#x60;platforms&#x60; narrows the marketplaces (default: every one you are connected to). Each row: &#x60;listPriceCents&#x60; (per-platform override, else your price rules), &#x60;feeCents&#x60; and &#x60;feeSource&#x60; (schedule | history | flat), &#x60;estNetCents&#x60;, your &#x60;medianDaysToSell&#x60; and 30-day &#x60;sellThrough&#x60; there over the last 365 days for that category/brand, &#x60;sampleSize&#x60;, &#x60;estimated&#x60; (the segment had fewer than 5 sales there, so your overall figures were used), &#x60;score&#x60;, &#x60;recommended&#x60; (top 3) and a plain-words &#x60;reason&#x60;. Best first. A listingIds set with none of yours is a 404.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingMarketplaceFitRequest createListingMarketplaceFitRequest = new CreateListingMarketplaceFitRequest(); // CreateListingMarketplaceFitRequest | 
    try {
      CreateListingMarketplaceFitResponse result = apiInstance.createListingMarketplaceFit(createListingMarketplaceFitRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingMarketplaceFit");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMarketplaceFitRequest** | **CreateListingMarketplaceFitRequest**|  |

### Return type

**CreateListingMarketplaceFitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingMerge"></a>
# **createListingMerge**
> CreateListingMergeResponse createListingMerge(createListingMergeRequest).execute();

Merge the same item listed on different marketplaces into one listing; all stay live.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingMergeRequest createListingMergeRequest = new CreateListingMergeRequest(); // CreateListingMergeRequest | 
    try {
      CreateListingMergeResponse result = apiInstance.createListingMerge(createListingMergeRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingMerge");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingMergeRequest** | **CreateListingMergeRequest**|  |

### Return type

**CreateListingMergeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingPhotoCleanup"></a>
# **createListingPhotoCleanup**
> CreateListingPhotoCleanupResponse createListingPhotoCleanup(createListingPhotoCleanupRequest).execute();

Clean up listing photos in bulk: remove the background, white or colour background, auto-crop, square, shadow. Each edited photo becomes a new photo; the one it replaced is kept and can be put back. Metered against the plan&#39;s monthly photo edits (failed photos are free). Returns a jobId to poll.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingPhotoCleanupRequest createListingPhotoCleanupRequest = new CreateListingPhotoCleanupRequest(); // CreateListingPhotoCleanupRequest | 
    try {
      CreateListingPhotoCleanupResponse result = apiInstance.createListingPhotoCleanup(createListingPhotoCleanupRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingPhotoCleanup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingPhotoCleanupRequest** | **CreateListingPhotoCleanupRequest**|  |

### Return type

**CreateListingPhotoCleanupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingPhotoVariantRevert"></a>
# **createListingPhotoVariantRevert**
> CreateListingPhotoVariantRevertResponse createListingPhotoVariantRevert(variantId).execute();

Put back the photo a cleanup replaced (409 when the edited photo is no longer on the listing).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID variantId = UUID.randomUUID(); // UUID | 
    try {
      CreateListingPhotoVariantRevertResponse result = apiInstance.createListingPhotoVariantRevert(variantId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingPhotoVariantRevert");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **variantId** | **UUID**|  |

### Return type

**CreateListingPhotoVariantRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingProposal"></a>
# **createListingProposal**
> ListingProposalResponse createListingProposal().createListingProposalRequest(createListingProposalRequest).execute();

Propose listing changes for review.

Exactly one of: &#x60;{ listingIds, generate: { fields: [title, description, specifics, tags], instructions? } }&#x60; (the AI writes each listing in the background: 202 with &#x60;status: generating&#x60;, poll GET /:id), &#x60;{ items: [{ listingId, field, after }] }&#x60; (fields: title, description, price, condition, brand, size, colors, tags) or &#x60;{ rows }&#x60; (a bulk-update rows body with \&quot;set\&quot; ops only). Values equal to the listing&#39;s are dropped; ones the store&#39;s automation guardrails stop are &#x60;blocked&#x60; with a &#x60;reason&#x60;. 400 &#x60;ai_key_required&#x60; without a usable AI key, &#x60;proposal_not_stageable&#x60; for an op that is not a \&quot;set\&quot;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingProposalRequest createListingProposalRequest = new CreateListingProposalRequest(); // CreateListingProposalRequest | 
    try {
      ListingProposalResponse result = apiInstance.createListingProposal()
            .createListingProposalRequest(createListingProposalRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingProposal");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingProposalRequest** | **CreateListingProposalRequest**|  | [optional]

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingProposalApply"></a>
# **createListingProposalApply**
> CreateListingProposalApplyResponse createListingProposalApply(id).createListingProposalApplyRequest(createListingProposalApplyRequest).execute();

Approve proposed changes.

Writes the chosen pending items (&#x60;itemIds&#x60;, or &#x60;all: true&#x60;) to the listings and pushes them to the marketplaces. An item whose listing changed since it was proposed, or that the guardrails stop, is &#x60;blocked&#x60; instead. Returns &#x60;proposal&#x60;, &#x60;applied&#x60;, &#x60;blocked&#x60;, &#x60;failed&#x60; and &#x60;changeSetId&#x60; (undo it with POST /v1/listings/change-sets/:id/revert). 409 &#x60;proposal_not_ready&#x60; while the AI is still writing it; 400 &#x60;proposal_nothing_pending&#x60; when none of the items sent is still pending.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    CreateListingProposalApplyRequest createListingProposalApplyRequest = new CreateListingProposalApplyRequest(); // CreateListingProposalApplyRequest | 
    try {
      CreateListingProposalApplyResponse result = apiInstance.createListingProposalApply(id)
            .createListingProposalApplyRequest(createListingProposalApplyRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingProposalApply");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **createListingProposalApplyRequest** | **CreateListingProposalApplyRequest**|  | [optional]

### Return type

**CreateListingProposalApplyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingProposalRegenerate"></a>
# **createListingProposalRegenerate**
> ListingProposalResponse createListingProposalRegenerate(id).createListingProposalRegenerateRequest(createListingProposalRegenerateRequest).execute();

Rewrite proposed changes with a new instruction.

The AI writes the chosen pending items (&#x60;itemIds&#x60;; none &#x3D; every pending one, at most 25 listings) again following &#x60;instructions&#x60;. Each counts as one AI enhancement. 409 &#x60;proposal_not_ready&#x60; while the AI is still writing it; 400 &#x60;proposal_nothing_pending&#x60; when none of the items sent is still pending.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    CreateListingProposalRegenerateRequest createListingProposalRegenerateRequest = new CreateListingProposalRegenerateRequest(); // CreateListingProposalRegenerateRequest | 
    try {
      ListingProposalResponse result = apiInstance.createListingProposalRegenerate(id)
            .createListingProposalRegenerateRequest(createListingProposalRegenerateRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingProposalRegenerate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **createListingProposalRegenerateRequest** | **CreateListingProposalRegenerateRequest**|  | [optional]

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingProposalReject"></a>
# **createListingProposalReject**
> ListingProposalResponse createListingProposalReject(id).createInventoryCsvExportRequest(createInventoryCsvExportRequest).execute();

Reject proposed changes.

Rejects the chosen pending items (&#x60;itemIds&#x60;; none &#x3D; every pending item). Nothing is written. 409 &#x60;proposal_not_ready&#x60; while the AI is still writing it; 400 &#x60;proposal_nothing_pending&#x60; when none of the items sent is still pending.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    CreateInventoryCsvExportRequest createInventoryCsvExportRequest = new CreateInventoryCsvExportRequest(); // CreateInventoryCsvExportRequest | 
    try {
      ListingProposalResponse result = apiInstance.createListingProposalReject(id)
            .createInventoryCsvExportRequest(createInventoryCsvExportRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingProposalReject");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **createInventoryCsvExportRequest** | **CreateInventoryCsvExportRequest**|  | [optional]

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingPublishTaskDiscard"></a>
# **createListingPublishTaskDiscard**
> CreateListingPublishTaskDiscardResponse createListingPublishTaskDiscard(id).execute();

Discard a failed publish task.

Moves a failed task to &#x60;done&#x60; as &#x60;discarded&#x60;; nothing is sent to the marketplace. 404 for a task that is not yours; 409 for one that is not failed or was already retried or discarded.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      CreateListingPublishTaskDiscardResponse result = apiInstance.createListingPublishTaskDiscard(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingPublishTaskDiscard");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**CreateListingPublishTaskDiscardResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingPublishTaskRetry"></a>
# **createListingPublishTaskRetry**
> CreateListingPublishTaskRetryResponse createListingPublishTaskRetry(createListingPublishTaskRetryRequest).execute();

Retry failed publish tasks.

Body &#x60;{ taskIds: uuid[] (1-200), confirmOverFreeQuota? }&#x60;. Returns &#x60;{ retried: [{ taskId, bulkJobId }], skipped: [{ taskId, reason }] }&#x60;: a task that is not failed, already live on the marketplace, or refused by a plan or marketplace limit is skipped with the reason, never an error for the whole call.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingPublishTaskRetryRequest createListingPublishTaskRetryRequest = new CreateListingPublishTaskRetryRequest(); // CreateListingPublishTaskRetryRequest | 
    try {
      CreateListingPublishTaskRetryResponse result = apiInstance.createListingPublishTaskRetry(createListingPublishTaskRetryRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingPublishTaskRetry");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingPublishTaskRetryRequest** | **CreateListingPublishTaskRetryRequest**|  |

### Return type

**CreateListingPublishTaskRetryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingRevisionRestore"></a>
# **createListingRevisionRestore**
> CreateListingChangeSetRevertResponse createListingRevisionRestore(id, revisionId).execute();

Restore a listing to an earlier version.

Puts the listing back to how it was before that revision: every field it or a later revision changed. 400 &#x60;revision_nothing_to_restore&#x60; when the listing already matches.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    String revisionId = "revisionId_example"; // String | 
    try {
      CreateListingChangeSetRevertResponse result = apiInstance.createListingRevisionRestore(id, revisionId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingRevisionRestore");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **revisionId** | **String**|  |

### Return type

**CreateListingChangeSetRevertResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingSchedule"></a>
# **createListingSchedule**
> CreateListingScheduleResponse createListingSchedule(createListingScheduleRequest).execute();

Schedule a publish, delist or relist of listings for a time, or on a drip over days.

&#x60;verb&#x60; publish (default), delist or relist. mode &#x60;at&#x60;: every listing at &#x60;at&#x60;. mode &#x60;drip&#x60;: &#x60;perDay&#x60; a day from &#x60;startAt&#x60;, or spread across &#x60;times&#x60; (\&quot;HH:MM\&quot; in &#x60;tz&#x60;) each day. publish: &#x60;platforms&#x60; &#x3D; where to publish (omitted &#x3D; keep the ones booked); new marketplaces pass the plan, the monthly crosspost cap and the fee check (&#x60;confirmOverFreeQuota&#x60;). delist / relist: &#x60;platforms&#x60; omitted &#x3D; every marketplace it is live on. Booking a listing again moves it. Returns { verb, scheduled, skipped[], firstAt, lastAt, days, message }.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingScheduleRequest createListingScheduleRequest = new CreateListingScheduleRequest(); // CreateListingScheduleRequest | 
    try {
      CreateListingScheduleResponse result = apiInstance.createListingSchedule(createListingScheduleRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingSchedule");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingScheduleRequest** | **CreateListingScheduleRequest**|  |

### Return type

**CreateListingScheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingSearchParse"></a>
# **createListingSearchParse**
> CreateListingSearchParseResponse createListingSearchParse(createListingSearchParseRequest).execute();

Turn a request in words (\&quot;sold Nike over $50 this month\&quot;) into listings filters, a summary and a suggested saved-view name, on your AI key. Invalid filter keys are dropped and named in &#x60;dropped&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingSearchParseRequest createListingSearchParseRequest = new CreateListingSearchParseRequest(); // CreateListingSearchParseRequest | 
    try {
      CreateListingSearchParseResponse result = apiInstance.createListingSearchParse(createListingSearchParseRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingSearchParse");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingSearchParseRequest** | **CreateListingSearchParseRequest**|  |

### Return type

**CreateListingSearchParseResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingTagBulk"></a>
# **createListingTagBulk**
> CreateListingTagBulkResponse createListingTagBulk(createListingTagBulkRequest).execute();

Add and/or remove tags on many listings (yours only; max 30 tags a listing, 40 chars a tag). &#x60;dryRun&#x60; reports what would change.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingTagBulkRequest createListingTagBulkRequest = new CreateListingTagBulkRequest(); // CreateListingTagBulkRequest | 
    try {
      CreateListingTagBulkResponse result = apiInstance.createListingTagBulk(createListingTagBulkRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingTagBulk");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingTagBulkRequest** | **CreateListingTagBulkRequest**|  |

### Return type

**CreateListingTagBulkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingTagRename"></a>
# **createListingTagRename**
> CreateListingTagRenameResponse createListingTagRename(createListingTagRenameRequest).execute();

Rename a tag on every listing; merges into &#x60;to&#x60; when it already exists.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateListingTagRenameRequest createListingTagRenameRequest = new CreateListingTagRenameRequest(); // CreateListingTagRenameRequest | 
    try {
      CreateListingTagRenameResponse result = apiInstance.createListingTagRename(createListingTagRenameRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingTagRename");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createListingTagRenameRequest** | **CreateListingTagRenameRequest**|  |

### Return type

**CreateListingTagRenameResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingUnschedule"></a>
# **createListingUnschedule**
> CreateListingUnscheduleResponse createListingUnschedule(id, createListingUnscheduleRequest).execute();

Take a listing off the scheduled queue.

Clears its scheduled publish (a draft stays a draft) and cancels its pending delist / relist. &#x60;verb&#x60; or &#x60;actionId&#x60; clears only that booking. Returns { listingId, cleared, message }.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    CreateListingUnscheduleRequest createListingUnscheduleRequest = new CreateListingUnscheduleRequest(); // CreateListingUnscheduleRequest | 
    try {
      CreateListingUnscheduleResponse result = apiInstance.createListingUnschedule(id, createListingUnscheduleRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingUnschedule");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **createListingUnscheduleRequest** | **CreateListingUnscheduleRequest**|  |

### Return type

**CreateListingUnscheduleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingWordCheck"></a>
# **createListingWordCheck**
> CreateListingWordCheckResponse createListingWordCheck().execute();

Check a listing&#39;s words against the store&#39;s word alerts.

Body: { title?, description?, tags?, brand?, platforms? (marketplace ids; omitted &#x3D; only the rules that apply everywhere, reported as \&quot;all\&quot;), overrides? ({ &lt;platform&gt;: { title?, description?, tags?, brand? } }, checked instead for that marketplace) }. Returns &#x60;blocked&#x60; (marketplaces a block hit stops) and &#x60;results&#x60; [{ platform, blocked, reason, hits: [{ ruleId, pattern, match, field, tagIndex?, start, end, severity, note }] }]. Nothing is saved.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      CreateListingWordCheckResponse result = apiInstance.createListingWordCheck()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingWordCheck");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateListingWordCheckResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createListingWordRule"></a>
# **createListingWordRule**
> CreateListingWordRuleResponse createListingWordRule().execute();

Add a word alert to the store.

Body: { platform? (a marketplace id or \&quot;all\&quot;, default all), pattern (≤ 200 characters), match? (word: the whole word or phrase, any case | regex: your own pattern, any case), fields? (title, description, tags, brand; [] &#x3D; all), severity? (warn | block: a block hit stops that marketplace&#39;s publish), note?, enabled? }. A regex that matches empty text or nests repeats is a 400. Returns the rule.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      CreateListingWordRuleResponse result = apiInstance.createListingWordRule()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createListingWordRule");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveDestination"></a>
# **createLiveDestination**
> LiveDestinationResponse createLiveDestination().createLiveDestinationRequest(createLiveDestinationRequest).execute();

Add a simulcast destination: platform (youtube | facebook | tiktok | instagram | custom), streamKey, optional label, rtmpUrl (rtmp:// or rtmps://; YouTube, Facebook and Instagram default to their standard server) and enabled (on for new shows, default true). The key is stored encrypted and never returned.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateLiveDestinationRequest createLiveDestinationRequest = new CreateLiveDestinationRequest(); // CreateLiveDestinationRequest | 
    try {
      LiveDestinationResponse result = apiInstance.createLiveDestination()
            .createLiveDestinationRequest(createLiveDestinationRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveDestination");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveDestinationRequest** | **CreateLiveDestinationRequest**|  | [optional]

### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveDestinationTest"></a>
# **createLiveDestinationTest**
> LiveDestinationResponse createLiveDestinationTest(id).execute();

Test a simulcast destination: connects to its server (TLS for rtmps) and saves the result as lastTestOk / lastTestError. Does not send the stream key or any video.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      LiveDestinationResponse result = apiInstance.createLiveDestinationTest(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveDestinationTest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveStream"></a>
# **createLiveStream**
> LiveStreamResponse createLiveStream(createLiveStreamRequest).execute();

Schedule a live show: title, start time, optional cover, category and the listings to feature (becomes the lineup, in order); &#x60;fromVault&#x60; names those that ship from your Crossly vault.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateLiveStreamRequest createLiveStreamRequest = new CreateLiveStreamRequest(); // CreateLiveStreamRequest | 
    try {
      LiveStreamResponse result = apiInstance.createLiveStream(createLiveStreamRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveStream");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveStreamRequest** | **CreateLiveStreamRequest**|  |

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveStreamClip"></a>
# **createLiveStreamClip**
> CreateLiveStreamClipResponse createLiveStreamClip(id).createLiveStreamClipRequest(createLiveStreamClipRequest).execute();

Cut a shoppable clip from an ended show’s replay: startSec / endSec (at most 180 s apart), optional title and up to 12 of your listing ids it sells. Needs a Cloudflare Stream replay; the clip shows in the store profile’s Clips block.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    CreateLiveStreamClipRequest createLiveStreamClipRequest = new CreateLiveStreamClipRequest(); // CreateLiveStreamClipRequest | 
    try {
      CreateLiveStreamClipResponse result = apiInstance.createLiveStreamClip(id)
            .createLiveStreamClipRequest(createLiveStreamClipRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveStreamClip");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **createLiveStreamClipRequest** | **CreateLiveStreamClipRequest**|  | [optional]

### Return type

**CreateLiveStreamClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveStreamConnection"></a>
# **createLiveStreamConnection**
> CreateLiveStreamConnectionResponse createLiveStreamConnection(id).execute();

The show’s video connection, minted on first call and identical after: RTMP(S) server + stream key, SRT URL, WHIP URL for browser publishing (null where the ingest has none) and the HLS playback URL. configured&#x3D;false (with a reason) when the deployment has no streaming provider.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      CreateLiveStreamConnectionResponse result = apiInstance.createLiveStreamConnection(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveStreamConnection");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**CreateLiveStreamConnectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveStreamConnectionRotate"></a>
# **createLiveStreamConnectionRotate**
> CreateLiveStreamConnectionResponse createLiveStreamConnectionRotate(id).execute();

Replace the show’s stream key (e.g. after it was shown on screen). Refused while the show is live.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      CreateLiveStreamConnectionResponse result = apiInstance.createLiveStreamConnectionRotate(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveStreamConnectionRotate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**CreateLiveStreamConnectionResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveStreamEnd"></a>
# **createLiveStreamEnd**
> LiveStreamResponse createLiveStreamEnd(id).execute();

End the show. Idempotent.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      LiveStreamResponse result = apiInstance.createLiveStreamEnd(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveStreamEnd");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveStreamNextLineup"></a>
# **createLiveStreamNextLineup**
> CreateLiveStreamNextLineupResponse createLiveStreamNextLineup(createLiveStreamNextLineupRequest).execute();

Put a vaulted unit on the block: its Crossly listing joins the end of your next scheduled show, shipping from the vault when it sells. The unit must be one you sent in, on the shelf, with its item live on Crossly.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateLiveStreamNextLineupRequest createLiveStreamNextLineupRequest = new CreateLiveStreamNextLineupRequest(); // CreateLiveStreamNextLineupRequest | 
    try {
      CreateLiveStreamNextLineupResponse result = apiInstance.createLiveStreamNextLineup(createLiveStreamNextLineupRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveStreamNextLineup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createLiveStreamNextLineupRequest** | **CreateLiveStreamNextLineupRequest**|  |

### Return type

**CreateLiveStreamNextLineupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveStreamPinLaunch"></a>
# **createLiveStreamPinLaunch**
> OkResponse createLiveStreamPinLaunch(id).execute();

Pin one of your live NFT launches on your live show; viewers mint it from the stream. Returns &#x60;{ ok }&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      OkResponse result = apiInstance.createLiveStreamPinLaunch(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveStreamPinLaunch");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createLiveStreamStart"></a>
# **createLiveStreamStart**
> LiveStreamResponse createLiveStreamStart(id).execute();

Go live: the show’s status becomes live and followers are notified once. Idempotent while live; refused once ended.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      LiveStreamResponse result = apiInstance.createLiveStreamStart(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createLiveStreamStart");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createPassport"></a>
# **createPassport**
> PassportResponse createPassport(createPassportRequest).execute();

Register a product passport for a Crossly listing or an inventory item you sell, optionally bound to an NFC tag UID (hex). Active at once. Returns the URL to write to the NFC tag or print as a QR; ownership then follows the item’s sales. For several items with photos and labels, use the drafts flow (POST /passports/drafts).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreatePassportRequest createPassportRequest = new CreatePassportRequest(); // CreatePassportRequest | 
    try {
      PassportResponse result = apiInstance.createPassport(createPassportRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createPassport");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportRequest** | **CreatePassportRequest**|  |

### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createPassportDraft"></a>
# **createPassportDraft**
> PassportDraftResponse createPassportDraft().createPassportDraftRequest(createPassportDraftRequest).execute();

Start a passport draft for up to 100 inventory items (or Crossly listings): one draft passport per item with its code reserved. Items whose every unit already has a passport come back in skipped.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreatePassportDraftRequest createPassportDraftRequest = new CreatePassportDraftRequest(); // CreatePassportDraftRequest | 
    try {
      PassportDraftResponse result = apiInstance.createPassportDraft()
            .createPassportDraftRequest(createPassportDraftRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createPassportDraft");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportDraftRequest** | **CreatePassportDraftRequest**|  | [optional]

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createPassportDraftActivate"></a>
# **createPassportDraftActivate**
> PassportDraftResponse createPassportDraftActivate(id).execute();

Activate every passport of a draft: their pages open for anyone who scans the tag or QR. Closes the draft’s capture link.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      PassportDraftResponse result = apiInstance.createPassportDraftActivate(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createPassportDraftActivate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createPassportDraftCaptureLink"></a>
# **createPassportDraftCaptureLink**
> CreatePassportDraftCaptureLinkResponse createPassportDraftCaptureLink(id).execute();

A link (and its QR as SVG) any phone opens with no sign-in to add photos, serials and NFC tags to this draft. Open 30 minutes after its last use, 4 hours at most; minting a new one closes the old.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      CreatePassportDraftCaptureLinkResponse result = apiInstance.createPassportDraftCaptureLink(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createPassportDraftCaptureLink");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**CreatePassportDraftCaptureLinkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createPassportPrint"></a>
# **createPassportPrint**
> CreatePassportPrintResponse createPassportPrint().createPassportPrintRequest(createPassportPrintRequest).execute();

Print passport labels: sent to your printer agent (the Crossly desktop app includes one) when it is online and prints the template, else a signed PDF link with the reason. Templates: sticker-2in, sticker-1in, label-4x6, hang-tag, sheet-letter, sheet-a4, transfer-card.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreatePassportPrintRequest createPassportPrintRequest = new CreatePassportPrintRequest(); // CreatePassportPrintRequest | 
    try {
      CreatePassportPrintResponse result = apiInstance.createPassportPrint()
            .createPassportPrintRequest(createPassportPrintRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createPassportPrint");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createPassportPrintRequest** | **CreatePassportPrintRequest**|  | [optional]

### Return type

**CreatePassportPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createPassportRevoke"></a>
# **createPassportRevoke**
> PassportResponse createPassportRevoke(id).execute();

Revoke a passport (a lost or misprinted tag). Refused once the item has sold — the passport is then part of its history.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      PassportResponse result = apiInstance.createPassportRevoke(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createPassportRevoke");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createPassportTag"></a>
# **createPassportTag**
> PassportResponse createPassportTag(id, createPassportTagRequest).execute();

Bind (or re-bind) a passport to the NFC tag you wrote its nfcUrl to: the tag UID (hex), and whether you locked the tag read-only. Refused once the item has sold, for a locked tag, or a tag already on another item.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    CreatePassportTagRequest createPassportTagRequest = new CreatePassportTagRequest(); // CreatePassportTagRequest | 
    try {
      PassportResponse result = apiInstance.createPassportTag(id, createPassportTagRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createPassportTag");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **createPassportTagRequest** | **CreatePassportTagRequest**|  |

### Return type

**PassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createRentalBulkRentable"></a>
# **createRentalBulkRentable**
> CreateRentalBulkRentableResponse createRentalBulkRentable(createRentalBulkRentableRequest).execute();

Make up to 200 Crossly listings rentable with the same options (a day rate, or a share of each price).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateRentalBulkRentableRequest createRentalBulkRentableRequest = new CreateRentalBulkRentableRequest(); // CreateRentalBulkRentableRequest | 
    try {
      CreateRentalBulkRentableResponse result = apiInstance.createRentalBulkRentable(createRentalBulkRentableRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createRentalBulkRentable");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createRentalBulkRentableRequest** | **CreateRentalBulkRentableRequest**|  |

### Return type

**CreateRentalBulkRentableResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createShopLimitRequest"></a>
# **createShopLimitRequest**
> CreateShopLimitRequestResponse createShopLimitRequest(createShopLimitRequestRequest).execute();

Ask for a higher Crossly Shop selling limit.

One pending request at a time (409 otherwise). Approved on the spot when your last 90 days are clean (no auto-cancelled orders, disputes lost or chargebacks lost) and every number asked is at most twice your current limit; otherwise Crossly staff review it. &#x60;valueCents&#x60; is US cents.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateShopLimitRequestRequest createShopLimitRequestRequest = new CreateShopLimitRequestRequest(); // CreateShopLimitRequestRequest | 
    try {
      CreateShopLimitRequestResponse result = apiInstance.createShopLimitRequest(createShopLimitRequestRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createShopLimitRequest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createShopLimitRequestRequest** | **CreateShopLimitRequestRequest**|  |

### Return type

**CreateShopLimitRequestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createStory"></a>
# **createStory**
> CreateStoryResponse createStory(createStoryRequest).execute();

Share a story: 1–10 slides played in order. Each slide is a photo or video plus optional overlays (positions are fractions of the 9:16 frame). Listing stickers must be your own Crossly listings and also tag the slide; @mentions must be real shops. audience: everyone | followers; expiresInHours: 6, 12, 24 or 48; publishAt (ISO, up to 30 days ahead) schedules it: buyers see it from then, and it expires its hours after.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateStoryRequest createStoryRequest = new CreateStoryRequest(); // CreateStoryRequest | 
    try {
      CreateStoryResponse result = apiInstance.createStory(createStoryRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createStory");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createStoryRequest** | **CreateStoryRequest**|  |

### Return type

**CreateStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createVariationGroup"></a>
# **createVariationGroup**
> CreateVariationGroupResponse createVariationGroup(createVariationGroupRequest).execute();

Group listings you already have: a variation (one product, an axis such as Size) or a purchase-rule group (\&quot;buy any 3\&quot;).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateVariationGroupRequest createVariationGroupRequest = new CreateVariationGroupRequest(); // CreateVariationGroupRequest | 
    try {
      CreateVariationGroupResponse result = apiInstance.createVariationGroup(createVariationGroupRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createVariationGroup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupRequest** | **CreateVariationGroupRequest**|  |

### Return type

**CreateVariationGroupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createVariationGroupGenerate"></a>
# **createVariationGroupGenerate**
> CreateVariationGroupGenerateResponse createVariationGroupGenerate(createVariationGroupGenerateRequest).execute();

Turn one listing into a variation group: each new value becomes its own listing (a copy, with its own price, quantity and SKU) and all of them one group.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateVariationGroupGenerateRequest createVariationGroupGenerateRequest = new CreateVariationGroupGenerateRequest(); // CreateVariationGroupGenerateRequest | 
    try {
      CreateVariationGroupGenerateResponse result = apiInstance.createVariationGroupGenerate(createVariationGroupGenerateRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createVariationGroupGenerate");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupGenerateRequest** | **CreateVariationGroupGenerateRequest**|  |

### Return type

**CreateVariationGroupGenerateResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createVariationGroupGenerateMatrix"></a>
# **createVariationGroupGenerateMatrix**
> CreateVariationGroupGenerateMatrixResponse createVariationGroupGenerateMatrix(createVariationGroupGenerateMatrixRequest).execute();

Turn one listing into a variation group over up to three axes (Size × Color): each other cell is a listing you already have (listingId) or a new copy of this one with its own price, quantity and SKU.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateVariationGroupGenerateMatrixRequest createVariationGroupGenerateMatrixRequest = new CreateVariationGroupGenerateMatrixRequest(); // CreateVariationGroupGenerateMatrixRequest | 
    try {
      CreateVariationGroupGenerateMatrixResponse result = apiInstance.createVariationGroupGenerateMatrix(createVariationGroupGenerateMatrixRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createVariationGroupGenerateMatrix");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVariationGroupGenerateMatrixRequest** | **CreateVariationGroupGenerateMatrixRequest**|  |

### Return type

**CreateVariationGroupGenerateMatrixResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createVariationGroupPublish"></a>
# **createVariationGroupPublish**
> CreateVariationGroupPublishResponse createVariationGroupPublish(id, createVariationGroupPublishRequest).execute();

Publish a variation group per platform: one listing with a variation picker where the platform supports it (eBay, Shopify, Etsy), one per option elsewhere. Each platform reports its own outcome.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    CreateVariationGroupPublishRequest createVariationGroupPublishRequest = new CreateVariationGroupPublishRequest(); // CreateVariationGroupPublishRequest | 
    try {
      CreateVariationGroupPublishResponse result = apiInstance.createVariationGroupPublish(id, createVariationGroupPublishRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createVariationGroupPublish");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **createVariationGroupPublishRequest** | **CreateVariationGroupPublishRequest**|  |

### Return type

**CreateVariationGroupPublishResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createVideoStudioFinalize"></a>
# **createVideoStudioFinalize**
> CreateVideoStudioFinalizeResponse createVideoStudioFinalize().createVideoStudioFinalizeRequest(createVideoStudioFinalizeRequest).execute();

Check an uploaded listing video (exists, MP4, size) and, with listingId, set it as that listing&#39;s video.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    CreateVideoStudioFinalizeRequest createVideoStudioFinalizeRequest = new CreateVideoStudioFinalizeRequest(); // CreateVideoStudioFinalizeRequest | 
    try {
      CreateVideoStudioFinalizeResponse result = apiInstance.createVideoStudioFinalize()
            .createVideoStudioFinalizeRequest(createVideoStudioFinalizeRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createVideoStudioFinalize");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **createVideoStudioFinalizeRequest** | **CreateVideoStudioFinalizeRequest**|  | [optional]

### Return type

**CreateVideoStudioFinalizeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="createVideoStudioUploadUrl"></a>
# **createVideoStudioUploadUrl**
> CreateVideoStudioUploadUrlResponse createVideoStudioUploadUrl().execute();

Presign an R2 PUT (video/mp4, 15 min) for a listing video; finalize it after the upload.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      CreateVideoStudioUploadUrlResponse result = apiInstance.createVideoStudioUploadUrl()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#createVideoStudioUploadUrl");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**CreateVideoStudioUploadUrlResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteEvent"></a>
# **deleteEvent**
> DeleteEventResponse deleteEvent(id).execute();

Delete a draft, or cancel a published event (its page then says it was called off).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      DeleteEventResponse result = apiInstance.deleteEvent(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteEvent");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**DeleteEventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteListing"></a>
# **deleteListing**
> DeleteListingResponse deleteListing(id).platforms(platforms).platformListingIds(platformListingIds).execute();

Delist a listing (optionally narrowed to specific platforms via ?platforms&#x3D;).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    String platforms = "platforms_example"; // String | Comma-separated platform slugs to limit the delist fan-out.
    String platformListingIds = "platformListingIds_example"; // String | Comma-separated platform listing ids — end only those copies (e.g. one eBay site's copy).
    try {
      DeleteListingResponse result = apiInstance.deleteListing(id)
            .platforms(platforms)
            .platformListingIds(platformListingIds)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteListing");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **platforms** | **String**| Comma-separated platform slugs to limit the delist fan-out. | [optional]
 **platformListingIds** | **String**| Comma-separated platform listing ids — end only those copies (e.g. one eBay site&#39;s copy). | [optional]

### Return type

**DeleteListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteListingTag"></a>
# **deleteListingTag**
> UpdatedResponse deleteListingTag(tag).execute();

Remove a tag (any case) from every listing.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String tag = "tag_example"; // String | 
    try {
      UpdatedResponse result = apiInstance.deleteListingTag(tag)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteListingTag");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tag** | **String**|  |

### Return type

**UpdatedResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteListingWordRule"></a>
# **deleteListingWordRule**
> DeleteListingWordRuleResponse deleteListingWordRule(id).execute();

Remove a word alert.

Removes the store&#39;s own rule (&#x60;deleted: true&#x60;). For a built-in it removes the store&#39;s changes, so Crossly&#39;s version applies again (&#x60;deleted: false&#x60;, &#x60;rule&#x60;).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      DeleteListingWordRuleResponse result = apiInstance.deleteListingWordRule(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteListingWordRule");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**DeleteListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteLiveClip"></a>
# **deleteLiveClip**
> DeleteLiveClipResponse deleteLiveClip(clipId).execute();

Take a clip down.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String clipId = "clipId_example"; // String | 
    try {
      DeleteLiveClipResponse result = apiInstance.deleteLiveClip(clipId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteLiveClip");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **clipId** | **String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteLiveDestination"></a>
# **deleteLiveDestination**
> DeleteStoryResponse deleteLiveDestination(id).execute();

Remove a simulcast destination. Refused while a live show is sending to it.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      DeleteStoryResponse result = apiInstance.deleteLiveDestination(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteLiveDestination");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteLiveStreamPinLaunch"></a>
# **deleteLiveStreamPinLaunch**
> OkResponse deleteLiveStreamPinLaunch(id).execute();

Unpin the launch from your live show. Returns &#x60;{ ok }&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      OkResponse result = apiInstance.deleteLiveStreamPinLaunch(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteLiveStreamPinLaunch");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**OkResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteRentalOffer"></a>
# **deleteRentalOffer**
> DeleteLiveClipResponse deleteRentalOffer(platformListingId).execute();

Stop offering a listing for rent (existing bookings stand).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String platformListingId = "platformListingId_example"; // String | 
    try {
      DeleteLiveClipResponse result = apiInstance.deleteRentalOffer(platformListingId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteRentalOffer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platformListingId** | **String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteStory"></a>
# **deleteStory**
> DeleteStoryResponse deleteStory(id).execute();

Take one story slide down before it expires.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      DeleteStoryResponse result = apiInstance.deleteStory(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteStory");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteVariationGroup"></a>
# **deleteVariationGroup**
> DeleteLiveClipResponse deleteVariationGroup(id).execute();

Dissolve a group. Its options stay as ordinary listings.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      DeleteLiveClipResponse result = apiInstance.deleteVariationGroup(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#deleteVariationGroup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getEvent"></a>
# **getEvent**
> EventResponse getEvent(id).execute();

One of your events.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      EventResponse result = apiInstance.getEvent(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getEvent");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getEventAnalytic"></a>
# **getEventAnalytic**
> GetEventAnalyticResponse getEventAnalytic(id).execute();

Views, RSVPs, and what the linked listings sold on Crossly during the event (orders, units, revenue in cents).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetEventAnalyticResponse result = apiInstance.getEventAnalytic(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getEventAnalytic");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**GetEventAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListing"></a>
# **getListing**
> GetListingResponse getListing(id).execute();

Get one listing with its platform rows.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      GetListingResponse result = apiInstance.getListing(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListing");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |

### Return type

**GetListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingChangeSet"></a>
# **getListingChangeSet**
> GetListingChangeSetResponse getListingChangeSet(id).execute();

Get a change set with its revisions.

The change set and up to 200 of its revisions, each with its field &#x60;diff&#x60; ({ field: { from, to } }).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetListingChangeSetResponse result = apiInstance.getListingChangeSet(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingChangeSet");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**GetListingChangeSetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingCsvColumn"></a>
# **getListingCsvColumn**
> GetListingCsvColumnResponse getListingCsvColumn().execute();

The columns a listings CSV export can carry (master fields + each connected marketplace) and the saved presets.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetListingCsvColumnResponse result = apiInstance.getListingCsvColumn()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingCsvColumn");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetListingCsvColumnResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingDefault"></a>
# **getListingDefault**
> GetListingDefaultResponse getListingDefault().execute();

Get the store&#39;s listing defaults.

&#x60;ai&#x60; ({ tone: neutral | friendly | professional | humorous, length: standard | concise, &#x60;fillOptionalFields&#x60;, &#x60;instructions&#x60; { title, description, condition }, &#x60;templates&#x60; [{ id, name, prompt }] }), &#x60;descriptionFooter&#x60; (appended to every published description), &#x60;marketplaceFooters&#x60; (a marketplace&#39;s own footer, instead of the store&#39;s), &#x60;defaultMarketplaces&#x60; (where a new listing starts; [] &#x3D; every listable one), &#x60;photoFit&#x60; (marketplace id → crop | pad_white | pad_black: how its photos are fitted to its frame on publish; absent &#x3D; as uploaded), &#x60;staleAfterDays&#x60;, &#x60;requireSku&#x60; and &#x60;version&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetListingDefaultResponse result = apiInstance.getListingDefault()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingDefault");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetListingDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingFacet"></a>
# **getListingFacet**
> GetListingFacetResponse getListingFacet().execute();

Distinct brands + categories across listings + inventory.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetListingFacetResponse result = apiInstance.getListingFacet()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingFacet");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetListingFacetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingPhotoCleanup"></a>
# **getListingPhotoCleanup**
> GetListingPhotoCleanupResponse getListingPhotoCleanup(jobId).execute();

A photo cleanup&#39;s progress and every photo it replaced (sourceUrl → url, with the variant id to revert).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID jobId = UUID.randomUUID(); // UUID | 
    try {
      GetListingPhotoCleanupResponse result = apiInstance.getListingPhotoCleanup(jobId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingPhotoCleanup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jobId** | **UUID**|  |

### Return type

**GetListingPhotoCleanupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingProposal"></a>
# **getListingProposal**
> ListingProposalResponse getListingProposal(id).execute();

Get a proposal with its items.

Every item: the listing, the &#x60;field&#x60;, &#x60;before&#x60; (its value when proposed) and &#x60;after&#x60; (the proposed value), &#x60;status&#x60; and, when blocked or failed, the &#x60;reason&#x60;. Poll it while &#x60;status&#x60; is &#x60;generating&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      ListingProposalResponse result = apiInstance.getListingProposal(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingProposal");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**ListingProposalResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingReadiness"></a>
# **getListingReadiness**
> GetListingReadinessResponse getListingReadiness(id).platforms(platforms).execute();

Check whether a listing has everything each marketplace requires before publishing.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    try {
      GetListingReadinessResponse result = apiInstance.getListingReadiness(id)
            .platforms(platforms)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingReadiness");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **platforms** | **String**| Comma-separated platform ids. | [optional]

### Return type

**GetListingReadinessResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingSkuExist"></a>
# **getListingSkuExist**
> GetListingSkuExistResponse getListingSkuExist(sku).execute();

Check whether a SKU is already used by one of this user&#39;s items.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String sku = "sku_example"; // String | 
    try {
      GetListingSkuExistResponse result = apiInstance.getListingSkuExist(sku)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingSkuExist");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **sku** | **String**|  |

### Return type

**GetListingSkuExistResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getListingWordRule"></a>
# **getListingWordRule**
> GetListingWordRuleResponse getListingWordRule().execute();

List the store&#39;s word alerts.

&#x60;rules&#x60;: [{ id, platform (a marketplace id or \&quot;all\&quot;), pattern, match (word | regex), fields ([] &#x3D; title, description, tags and brand), severity (warn | block), note, enabled, builtIn }]. Crossly&#39;s built-ins come first with id &#x60;default:&lt;key&gt;&#x60;; a block-severity hit stops that marketplace&#39;s publish.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetListingWordRuleResponse result = apiInstance.getListingWordRule()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getListingWordRule");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getLiveDestination"></a>
# **getLiveDestination**
> GetLiveDestinationResponse getLiveDestination().execute();

The store&#39;s simulcast destinations: your YouTube, Facebook, TikTok, Instagram or other RTMP channels a live show is re-broadcast to. Each has its server URL, the last four characters of its stream key, whether new shows use it, and its last test. supported&#x3D;false when this deployment&#39;s video provider cannot re-broadcast.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetLiveDestinationResponse result = apiInstance.getLiveDestination()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getLiveDestination");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetLiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getLiveSetting"></a>
# **getLiveSetting**
> GetLiveSettingResponse getLiveSetting().execute();

The store&#39;s live-show defaults: the control room&#39;s preselected auction length (seconds), the blocked chat words every new show starts with, and the giveaway tool&#39;s starting entry rule (follow | comment + keyword | tip) and winner count.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetLiveSettingResponse result = apiInstance.getLiveSetting()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getLiveSetting");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetLiveSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getLiveShowUpcoming"></a>
# **getLiveShowUpcoming**
> GetLiveShowUpcomingResponse getLiveShowUpcoming().include(include).execute();

Your shows that can still take listings (scheduled or live), soonest first. include&#x3D;whatnot also says whether Whatnot shows can be listed (not yet: Whatnot has no show list wire).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String include = "include_example"; // String | 
    try {
      GetLiveShowUpcomingResponse result = apiInstance.getLiveShowUpcoming()
            .include(include)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getLiveShowUpcoming");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **include** | **String**|  | [optional]

### Return type

**GetLiveShowUpcomingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getLiveStreamAnalytic"></a>
# **getLiveStreamAnalytic**
> GetLiveStreamAnalyticResponse getLiveStreamAnalytic(id).execute();

A show’s analytics: viewers and sales per minute (points), peak and average viewers, watch minutes, gross and net sales (cents), items sold, tips, new followers, chat messages, giveaway entries, a row per pinned / auctioned / sold item (pinned time, auctions, sold, gross, viewers while shown, conversion 0-1) and a timeline of pins, auctions and sales.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetLiveStreamAnalyticResponse result = apiInstance.getLiveStreamAnalytic(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getLiveStreamAnalytic");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**GetLiveStreamAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getLiveStreamDestination"></a>
# **getLiveStreamDestination**
> GetLiveStreamDestinationResponse getLiveStreamDestination(id).execute();

Where the show is re-broadcast: every destination of its store with on (sent there), status (off | pending | live | waiting | error | ended | unsupported) and error, plus the show page URL and the overlay line pointing viewers elsewhere back to Crossly&#39;s chat and checkout.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetLiveStreamDestinationResponse result = apiInstance.getLiveStreamDestination(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getLiveStreamDestination");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**GetLiveStreamDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getLiveStreamPromote"></a>
# **getLiveStreamPromote**
> GetLiveStreamPromoteResponse getLiveStreamPromote(id).execute();

A show’s promo state: its own toggles (overrides), the store defaults, the effective toggles, when the 15-minute reminder is due and what was already sent (stories, pushes, email).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetLiveStreamPromoteResponse result = apiInstance.getLiveStreamPromote(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getLiveStreamPromote");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**GetLiveStreamPromoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getLiveStreamPromoteSetting"></a>
# **getLiveStreamPromoteSetting**
> GetLiveStreamPromoteSettingResponse getLiveStreamPromoteSetting().execute();

Your store’s live show promo defaults: story, push, email and shareCard toggles, the lookbook the subscriber email features and its postal footer (emailReady says whether email can send).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetLiveStreamPromoteSettingResponse result = apiInstance.getLiveStreamPromoteSetting()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getLiveStreamPromoteSetting");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetLiveStreamPromoteSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getLiveStreamRecap"></a>
# **getLiveStreamRecap**
> GetLiveStreamRecapResponse getLiveStreamRecap(id).execute();

The show’s numbers: duration, peak viewers, items sold and gross, tips, chat messages, auctions run, lineup size and the replay URL.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetLiveStreamRecapResponse result = apiInstance.getLiveStreamRecap(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getLiveStreamRecap");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**GetLiveStreamRecapResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getPassport"></a>
# **getPassport**
> GetPassportResponse getPassport(id).execute();

One passport: its item and every listing of it, the event history (created, printed, tag bound, transferred, claimed…), scans per day for 30 days, custody, grading.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetPassportResponse result = apiInstance.getPassport(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getPassport");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**GetPassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getPassportDraft"></a>
# **getPassportDraft**
> PassportDraftResponse getPassportDraft(id).execute();

A passport draft and its passports (photos, serial, tag and label state of each).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      PassportDraftResponse result = apiInstance.getPassportDraft(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getPassportDraft");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getPassportPrint"></a>
# **getPassportPrint**
> GetPassportPrintResponse getPassportPrint(jobId).execute();

Where a passport print job sent to your agent is: queued, sent, done, failed, expired or duplicate.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String jobId = "jobId_example"; // String | 
    try {
      GetPassportPrintResponse result = apiInstance.getPassportPrint(jobId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getPassportPrint");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jobId** | **String**|  |

### Return type

**GetPassportPrintResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getPricingSetting"></a>
# **getPricingSetting**
> GetPricingSettingResponse getPricingSetting().execute();

Selling options: own-price match (Crossly sells your items at your own lower price for the same item on another marketplace; dollar-priced copies only) and layaway (buyers may put items on layaway). Both on by default.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetPricingSettingResponse result = apiInstance.getPricingSetting()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getPricingSetting");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetPricingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getPricingSoldComp"></a>
# **getPricingSoldComp**
> GetPricingSoldCompResponse getPricingSoldComp().marketSkuId(marketSkuId).condition(condition).listingId(listingId).execute();

What one catalog product (market_sku_id, in one condition) actually sold for across Crossly in the last 180 days: median, p25/p75, p10/p90 (null under 10 sales), sale count, last sold, and days from listing to sale (median, p25, p75). Pass marketSkuId (+ optional condition) or one of your listingIds. comps is null until there are 3+ sales from 2+ sellers; holdCode says why there is nothing (no_market_sku, mixed_inventory, below_privacy_floor) — the same reasons a sold_median reprice rule holds.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String marketSkuId = "marketSkuId_example"; // String | 
    String condition = "condition_example"; // String | 
    String listingId = "listingId_example"; // String | 
    try {
      GetPricingSoldCompResponse result = apiInstance.getPricingSoldComp()
            .marketSkuId(marketSkuId)
            .condition(condition)
            .listingId(listingId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getPricingSoldComp");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketSkuId** | **String**|  | [optional]
 **condition** | **String**|  | [optional]
 **listingId** | **String**|  | [optional]

### Return type

**GetPricingSoldCompResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getRentalPolicy"></a>
# **getRentalPolicy**
> GetRentalPolicyResponse getRentalPolicy().listingId(listingId).execute();

The return and payment policies a rental inherits from Settings › Policies, resolved for the store (or for one listing with ?listingId): preset ids and names, the level each came from, the return line, protections, arrival photos, the deposit claim window in days, a required deposit in basis points, accepted methods, and editPath.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String listingId = "listingId_example"; // String | 
    try {
      GetRentalPolicyResponse result = apiInstance.getRentalPolicy()
            .listingId(listingId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getRentalPolicy");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listingId** | **String**|  | [optional]

### Return type

**GetRentalPolicyResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getRentalSetting"></a>
# **getRentalSetting**
> GetRentalSettingResponse getRentalSetting().execute();

The store’s rental defaults (every item inherits them) and its payout timing.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetRentalSettingResponse result = apiInstance.getRentalSetting()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getRentalSetting");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetRentalSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getShopLimit"></a>
# **getShopLimit**
> GetShopLimitResponse getShopLimit().execute();

Your Crossly Shop selling limit: live listings and listed value, used of limit, per store, and the next step.

Per seller account, shared by all your stores. Counts live + scheduled Crossly Shop listings once each; value is the US-dollar shop price x quantity (an auction at max(start, reserve, buy-now)). Drafts, sold/ended listings and Trade Block posts are not counted, and selling frees space at once. &#x60;unlimited&#x60; is true for sandbox sellers.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      GetShopLimitResponse result = apiInstance.getShopLimit()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getShopLimit");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**GetShopLimitResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getStockxCatalog"></a>
# **getStockxCatalog**
> GetStockxCatalogResponse getStockxCatalog(q).page(page).pageSize(pageSize).execute();

Search the StockX catalog (style code, SKU or words) to pick the product a StockX ask is on.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String q = "q_example"; // String | 
    Integer page = 56; // Integer | 
    Integer pageSize = 56; // Integer | 
    try {
      GetStockxCatalogResponse result = apiInstance.getStockxCatalog(q)
            .page(page)
            .pageSize(pageSize)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getStockxCatalog");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **String**|  |
 **page** | **Integer**|  | [optional]
 **pageSize** | **Integer**|  | [optional]

### Return type

**GetStockxCatalogResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getStockxCatalogVariantMarketData"></a>
# **getStockxCatalogVariantMarketData**
> GetStockxCatalogVariantMarketDataResponse getStockxCatalogVariantMarketData(productId, variantId).currency(currency).execute();

Lowest ask, highest bid and suggested prices for one StockX size.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String productId = "productId_example"; // String | 
    String variantId = "variantId_example"; // String | 
    String currency = "currency_example"; // String | 
    try {
      GetStockxCatalogVariantMarketDataResponse result = apiInstance.getStockxCatalogVariantMarketData(productId, variantId)
            .currency(currency)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getStockxCatalogVariantMarketData");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | **String**|  |
 **variantId** | **String**|  |
 **currency** | **String**|  | [optional]

### Return type

**GetStockxCatalogVariantMarketDataResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getStoryAnalytic"></a>
# **getStoryAnalytic**
> GetStoryAnalyticResponse getStoryAnalytic(id).execute();

One story run’s numbers (the run the slide id belongs to, live or expired): views (distinct buyers on the first slide), completionPct (reached the last slide), stickerClicks / stickerClickers, addToCarts, attributedSales (Crossly purchases from you by a sticker tapper within 24 h of the tap: count, grossCents) and per slide viewers, reachedPct and dropOffPct. status: scheduled | live | expired.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetStoryAnalyticResponse result = apiInstance.getStoryAnalytic(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#getStoryAnalytic");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**GetStoryAnalyticResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listCalendar"></a>
# **listCalendar**
> ListCalendarResponse listCalendar().from(from).to(to).kinds(kinds).execute();

Your store calendar: scheduled listings, drops, live shows, sales, events, rentals, workflow runs, vacation, tax deadlines and goal period ends.

Soonest first. Each entry: &#x60;kind&#x60;, &#x60;source&#x60; (the exact feature, e.g. brand_drop or auction), &#x60;title&#x60;, &#x60;startsAt&#x60; / &#x60;endsAt&#x60; (ISO 8601; an all-day entry runs 00:00Z to 00:00Z the day after its last), &#x60;href&#x60; (the dashboard page that manages it) and &#x60;conflict&#x60; with &#x60;conflicts[]&#x60; ({ id, reason }) when it clashes with another entry: a drop during a live show, a timed sale while you are on vacation. Default window: a week back to 60 days ahead; at most 186 days. &#x60;meta.partial&#x60; is true when a source could not be read.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String from = "from_example"; // String | Start: YYYY-MM-DD or an ISO 8601 date-time.
    String to = "to_example"; // String | End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time.
    String kinds = "kinds_example"; // String | Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end. Default: every kind.
    try {
      ListCalendarResponse result = apiInstance.listCalendar()
            .from(from)
            .to(to)
            .kinds(kinds)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listCalendar");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **String**| Start: YYYY-MM-DD or an ISO 8601 date-time. | [optional]
 **to** | **String**| End: YYYY-MM-DD (that whole day) or an ISO 8601 date-time. | [optional]
 **kinds** | **String**| Comma list of kinds: scheduled_publish, drop, live_show, sale, event, rental, workflow_run, vacation, tax_deadline, goal_period_end. Default: every kind. | [optional]

### Return type

**ListCalendarResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listEventAttendees"></a>
# **listEventAttendees**
> ListEventAttendeesResponse listEventAttendees(id).execute();

Who RSVPd: display name, avatar, going or interested, and when. No contact details.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      ListEventAttendeesResponse result = apiInstance.listEventAttendees(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listEventAttendees");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**ListEventAttendeesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listEvents"></a>
# **listEvents**
> ListEventsResponse listEvents().execute();

Your events (launches, sales, live shows, drops, meetups, pop-ups, workshops, parties): schedule, status, phase, and going/interested counts.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      ListEventsResponse result = apiInstance.listEvents()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listEvents");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingAiDetections"></a>
# **listListingAiDetections**
> ListListingAiDetectionsResponse listListingAiDetections(id).execute();

Crossly&#39;s AI-image detections for a listing&#39;s photos.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      ListListingAiDetectionsResponse result = apiInstance.listListingAiDetections(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingAiDetections");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**ListListingAiDetectionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingChangeSets"></a>
# **listListingChangeSets**
> ListListingChangeSetsResponse listListingChangeSets().limit(limit).before(before).source(source).execute();

List change sets (edits that can be undone).

Every action that changed listings: &#x60;source&#x60; (editor, bulk_edit, grid, ai_improve, repricer, workflow, api, mcp, restore, revert), &#x60;rowCount&#x60; listings, the &#x60;fields&#x60; it touched, who made it (&#x60;actor.kind&#x60;: user, member, workflow, ai, api, mcp, system), &#x60;revertedAt&#x60; once undone and a &#x60;sample&#x60; of its listings. Filter with &#x60;source&#x60;. Kept 90 days. Newest first, keyset-paged: pass &#x60;meta.nextBefore&#x60; as &#x60;before&#x60; for the next page; absent on the last page.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    BigDecimal limit = new BigDecimal(78); // BigDecimal | 
    String before = "before_example"; // String | 
    String source = "api"; // String | 
    try {
      ListListingChangeSetsResponse result = apiInstance.listListingChangeSets()
            .limit(limit)
            .before(before)
            .source(source)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingChangeSets");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **BigDecimal**|  | [optional]
 **before** | **String**|  | [optional]
 **source** | **String**|  | [optional] [enum: api, workflow, mcp, grid, editor, bulk_edit, ai_improve, repricer, restore, revert]

### Return type

**ListListingChangeSetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingDelistOutcomes"></a>
# **listListingDelistOutcomes**
> ListListingDelistOutcomesResponse listListingDelistOutcomes().from(from).status(status).listingId(listingId).page(page).limit(limit).execute();

List delist outcomes: per sale, what happened on every other marketplace.

Sales newest first, the last 60 days by default (&#x60;from&#x60; reaches further, up to 90). Each row: &#x60;saleId&#x60;, &#x60;listingId&#x60;, &#x60;listingTitle&#x60;, &#x60;soldOn&#x60;, &#x60;detectedAt&#x60;, &#x60;qtySold&#x60;, &#x60;qtyRemaining&#x60; and &#x60;outcomes[]&#x60; ({ platform, accountSlot, code, at, error, attempt }), code one of delisted, delisted_after_offer_cancel, qty_decremented, not_listed, already_delisted, disabled_by_policy, failed_connection, failed_unexpected, pending. &#x60;status&#x60; narrows to sales with a failed outcome, one still pending, or all settled (done). Retry a failed one with POST /api/v1/listings/delist-outcomes/:saleId/retry.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String from = "from_example"; // String | Only sales from this time on (ISO date or date-time).
    String status = "all"; // String | 
    UUID listingId = UUID.randomUUID(); // UUID | Only this listing's sales.
    Integer page = 56; // Integer | 
    Integer limit = 56; // Integer | 
    try {
      ListListingDelistOutcomesResponse result = apiInstance.listListingDelistOutcomes()
            .from(from)
            .status(status)
            .listingId(listingId)
            .page(page)
            .limit(limit)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingDelistOutcomes");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **String**| Only sales from this time on (ISO date or date-time). | [optional]
 **status** | **String**|  | [optional] [enum: all, failed, pending, done]
 **listingId** | **UUID**| Only this listing&#39;s sales. | [optional]
 **page** | **Integer**|  | [optional]
 **limit** | **Integer**|  | [optional]

### Return type

**ListListingDelistOutcomesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingDiscrepancies"></a>
# **listListingDiscrepancies**
> ListListingDiscrepanciesResponse listListingDiscrepancies(id).execute();

List detected marketplace-drift discrepancies for a listing.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      ListListingDiscrepanciesResponse result = apiInstance.listListingDiscrepancies(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingDiscrepancies");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |

### Return type

**ListListingDiscrepanciesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingIds"></a>
# **listListingIds**
> ListListingIdsResponse listListingIds().execute();

Filter listings → return matching id list (no pagination).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      ListListingIdsResponse result = apiInstance.listListingIds()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingIds");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListListingIdsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingIssues"></a>
# **listListingIssues**
> ListListingIssuesResponse listListingIssues().type(type).listingId(listingId).page(page).limit(limit).execute();

List listing issues: what needs attention across the inventory, each with a one-click fix.

Open (not dismissed) issues, most severe first. Each: &#x60;key&#x60;, &#x60;type&#x60; (one of sold_but_live, partially_delisted, qty_mismatch, price_drift, missing_sku, publish_failed, stale_sync, unlinked_live), &#x60;severity&#x60;, &#x60;listingId&#x60;, &#x60;listingTitle&#x60;, &#x60;platform&#x60;, &#x60;accountSlot&#x60;, &#x60;reason&#x60;, &#x60;fix&#x60; ({ verb, label }), and for qty_mismatch &#x60;listedQuantity&#x60; / &#x60;expectedQuantity&#x60;, for price_drift &#x60;listedPrice&#x60; / &#x60;suggestedPrice&#x60; / &#x60;currency&#x60;. &#x60;meta.counts&#x60; holds the open issues per type whatever &#x60;type&#x60; filter is on. Fix one with POST /api/v1/listings/issues/:key/fix, set one aside with POST /api/v1/listings/issues/:key/dismiss.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String type = "all"; // String | 
    UUID listingId = UUID.randomUUID(); // UUID | Only this listing's issues.
    Integer page = 56; // Integer | 
    Integer limit = 56; // Integer | 
    try {
      ListListingIssuesResponse result = apiInstance.listListingIssues()
            .type(type)
            .listingId(listingId)
            .page(page)
            .limit(limit)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingIssues");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type** | **String**|  | [optional] [enum: all, sold_but_live, partially_delisted, qty_mismatch, price_drift, missing_sku, publish_failed, stale_sync, unlinked_live]
 **listingId** | **UUID**| Only this listing&#39;s issues. | [optional]
 **page** | **Integer**|  | [optional]
 **limit** | **Integer**|  | [optional]

### Return type

**ListListingIssuesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingProposals"></a>
# **listListingProposals**
> ListListingProposalsResponse listListingProposals().status(status).source(source).limit(limit).before(before).execute();

List proposed listing changes.

Proposals waiting for review or already reviewed: &#x60;source&#x60; (ai_bulk, mcp, workflow, manual, api), &#x60;status&#x60; (generating, open, closed, failed), item &#x60;counts&#x60; by status (pending, applied, rejected, blocked, failed) and &#x60;listingCount&#x60;. Filter with &#x60;status&#x60; (open, closed, all) and &#x60;source&#x60;. Newest first, keyset-paged: pass &#x60;meta.nextBefore&#x60; as &#x60;before&#x60; for the next page.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String status = "all"; // String | 
    String source = "api"; // String | 
    BigDecimal limit = new BigDecimal(78); // BigDecimal | 
    String before = "before_example"; // String | 
    try {
      ListListingProposalsResponse result = apiInstance.listListingProposals()
            .status(status)
            .source(source)
            .limit(limit)
            .before(before)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingProposals");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **String**|  | [optional] [enum: all, open, closed]
 **source** | **String**|  | [optional] [enum: api, manual, workflow, mcp, ai_bulk]
 **limit** | **BigDecimal**|  | [optional]
 **before** | **String**|  | [optional]

### Return type

**ListListingProposalsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingPublishTasks"></a>
# **listListingPublishTasks**
> ListListingPublishTasksResponse listListingPublishTasks().state(state).limit(limit).cursor(cursor).platform(platform).listingId(listingId).execute();

List publish tasks (the Publishing queue).

One row per listing × marketplace of a crosspost, update, delist or relist job in the last 30 days, newest first. &#x60;state&#x60;: &#x60;active&#x60; (default), &#x60;failed&#x60; or &#x60;done&#x60;. Optional &#x60;platform&#x60;, &#x60;listingId&#x60;. Keyset paging: pass &#x60;meta.nextCursor&#x60; back as &#x60;cursor&#x60;. &#x60;meta.counts&#x60; holds the total per state. Retry failed tasks with POST /v1/listings/publish-tasks/retry.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String state = "active"; // String | 
    BigDecimal limit = new BigDecimal(78); // BigDecimal | 
    String cursor = "cursor_example"; // String | 
    String platform = "platform_example"; // String | 
    String listingId = "listingId_example"; // String | 
    try {
      ListListingPublishTasksResponse result = apiInstance.listListingPublishTasks()
            .state(state)
            .limit(limit)
            .cursor(cursor)
            .platform(platform)
            .listingId(listingId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingPublishTasks");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **state** | **String**|  | [optional] [enum: active, failed, done]
 **limit** | **BigDecimal**|  | [optional]
 **cursor** | **String**|  | [optional]
 **platform** | **String**|  | [optional]
 **listingId** | **String**|  | [optional]

### Return type

**ListListingPublishTasksResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingRevisions"></a>
# **listListingRevisions**
> ListListingRevisionsResponse listListingRevisions(id).limit(limit).before(before).execute();

List a listing&#39;s revisions.

Each revision: &#x60;diff&#x60; ({ field: { from, to } } over title, description, price, quantity, condition, brand, size, color, tags, sku, images, category), the change set it belongs to (&#x60;changeSetId&#x60;, &#x60;source&#x60;, &#x60;label&#x60;), who made it (&#x60;actor&#x60;) and &#x60;revertedAt&#x60; when that change set was undone. Newest first, keyset-paged: pass &#x60;meta.nextBefore&#x60; as &#x60;before&#x60; for the next page; absent on the last page.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    BigDecimal limit = new BigDecimal(78); // BigDecimal | 
    String before = "before_example"; // String | 
    try {
      ListListingRevisionsResponse result = apiInstance.listListingRevisions(id)
            .limit(limit)
            .before(before)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingRevisions");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **limit** | **BigDecimal**|  | [optional]
 **before** | **String**|  | [optional]

### Return type

**ListListingRevisionsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingScheduled"></a>
# **listListingScheduled**
> ListListingScheduledResponse listListingScheduled().from(from).to(to).verb(verb).execute();

List the scheduled queue: every publish, delist and relist booked in a window, soonest first.

Each entry: &#x60;key&#x60;, &#x60;listingId&#x60;, &#x60;title&#x60;, &#x60;imageUrl&#x60;, &#x60;listingStatus&#x60;, &#x60;verb&#x60; (publish, delist or relist), &#x60;platforms&#x60; (null &#x3D; every marketplace the listing is live on when it fires), &#x60;runAt&#x60; and &#x60;actionId&#x60; (the delist / relist booking; null for a publish). Default window: now to 31 days on, at most 62 days. &#x60;meta&#x60; holds the window. Book or move with POST /api/v1/listings/schedule, clear with POST /api/v1/listings/:id/unschedule.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    OffsetDateTime from = OffsetDateTime.now(); // OffsetDateTime | 
    OffsetDateTime to = OffsetDateTime.now(); // OffsetDateTime | 
    String verb = "publish"; // String | 
    try {
      ListListingScheduledResponse result = apiInstance.listListingScheduled()
            .from(from)
            .to(to)
            .verb(verb)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingScheduled");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **OffsetDateTime**|  | [optional]
 **to** | **OffsetDateTime**|  | [optional]
 **verb** | **String**|  | [optional] [enum: publish, delist, relist]

### Return type

**ListListingScheduledResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingTagSuggest"></a>
# **listListingTagSuggest**
> ListListingTagSuggestResponse listListingTagSuggest(listingId).execute();

Deterministic tag suggestions for one listing (brand, category, size, condition, colors, style tags, era words in the title); &#x60;known&#x60; &#x3D; you already use the tag.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID listingId = UUID.randomUUID(); // UUID | 
    try {
      ListListingTagSuggestResponse result = apiInstance.listListingTagSuggest(listingId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingTagSuggest");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **listingId** | **UUID**|  |

### Return type

**ListListingTagSuggestResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListingTags"></a>
# **listListingTags**
> ListListingTagsResponse listListingTags().q(q).limit(limit).execute();

Your listing tags with how many listings carry each, most used first (case-insensitive; &#x60;q&#x60; filters).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String q = "q_example"; // String | 
    Integer limit = 56; // Integer | 
    try {
      ListListingTagsResponse result = apiInstance.listListingTags()
            .q(q)
            .limit(limit)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListingTags");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **String**|  | [optional]
 **limit** | **Integer**|  | [optional]

### Return type

**ListListingTagsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listListings"></a>
# **listListings**
> ListListingsResponse listListings().page(page).limit(limit).platform(platform).status(status).sku(sku).updatedSince(updatedSince).kind(kind).tag(tag).stillLive(stillLive).assignee(assignee).sortBy(sortBy).sortOrder(sortOrder).listedDaysMin(listedDaysMin).listedDaysMax(listedDaysMax).noPriceChangeDays(noPriceChangeDays).engagementMin(engagementMin).execute();

List active platform listings.

Each row carries &#x60;pricing&#x60;: &#x60;avgAsking&#x60; (average price across its active marketplace rows, per-platform overrides and price rules applied) and &#x60;avgSale&#x60; (average price per unit sold, refunds netted), each &#x60;{ amount, currency, count }&#x60; or null. Never averaged across currencies.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    Integer page = 1; // Integer | 
    Integer limit = 25; // Integer | 
    String platform = "platform_example"; // String | 
    String status = "status_example"; // String | 
    String sku = "sku_example"; // String | Exact SKU match: look up the row a supplier product maps to.
    OffsetDateTime updatedSince = OffsetDateTime.now(); // OffsetDateTime | Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw.
    String kind = "physical"; // String | Physical goods or Web3 assets (NFT listings). Omit for both.
    List<String> tag = Arrays.asList(); // List<String> | Only listings carrying ANY of these tags (case-insensitive): repeat `tag` or comma-separate.
    Boolean stillLive = true; // Boolean | Only listings still active on at least one marketplace. With status=sold: sold items still buyable somewhere (a delist failed, is pending or never ran).
    String assignee = "assignee_example"; // String | Work assignment: 'me' (your own seat), 'none' (unassigned), 'any' (assigned to someone) or a team member id.
    String sortBy = "created_at"; // String | Order (default created_at). health = quality score (asc = worst first); days_listed = days since first listed (desc = stalest first); last_price_change = when the price last changed (asc = longest unchanged); likes / watchers / views = current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first).
    String sortOrder = "asc"; // String | Default desc.
    Integer listedDaysMin = 56; // Integer | Listed at least this many days.
    Integer listedDaysMax = 56; // Integer | Listed at most this many days.
    Integer noPriceChangeDays = 56; // Integer | The price has not changed for at least this many days.
    Integer engagementMin = 56; // Integer | At least this many likes + watchers across the listing's marketplaces.
    try {
      ListListingsResponse result = apiInstance.listListings()
            .page(page)
            .limit(limit)
            .platform(platform)
            .status(status)
            .sku(sku)
            .updatedSince(updatedSince)
            .kind(kind)
            .tag(tag)
            .stillLive(stillLive)
            .assignee(assignee)
            .sortBy(sortBy)
            .sortOrder(sortOrder)
            .listedDaysMin(listedDaysMin)
            .listedDaysMax(listedDaysMax)
            .noPriceChangeDays(noPriceChangeDays)
            .engagementMin(engagementMin)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listListings");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **Integer**|  | [optional] [default to 1]
 **limit** | **Integer**|  | [optional] [default to 25]
 **platform** | **String**|  | [optional]
 **status** | **String**|  | [optional]
 **sku** | **String**| Exact SKU match: look up the row a supplier product maps to. | [optional]
 **updatedSince** | **OffsetDateTime**| Only rows created or changed at or after this time (ISO 8601), oldest change first. Poll with the updatedAt of the last row you saw. | [optional]
 **kind** | **String**| Physical goods or Web3 assets (NFT listings). Omit for both. | [optional] [enum: physical, web3]
 **tag** | **List&lt;String&gt;**| Only listings carrying ANY of these tags (case-insensitive): repeat &#x60;tag&#x60; or comma-separate. | [optional]
 **stillLive** | **Boolean**| Only listings still active on at least one marketplace. With status&#x3D;sold: sold items still buyable somewhere (a delist failed, is pending or never ran). | [optional]
 **assignee** | **String**| Work assignment: &#39;me&#39; (your own seat), &#39;none&#39; (unassigned), &#39;any&#39; (assigned to someone) or a team member id. | [optional]
 **sortBy** | **String**| Order (default created_at). health &#x3D; quality score (asc &#x3D; worst first); days_listed &#x3D; days since first listed (desc &#x3D; stalest first); last_price_change &#x3D; when the price last changed (asc &#x3D; longest unchanged); likes / watchers / views &#x3D; current marketplace engagement summed across channels. Ignored with updatedSince (a cursor walks oldest change first). | [optional] [enum: created_at, updated_at, price, health, days_listed, last_price_change, likes, watchers, views]
 **sortOrder** | **String**| Default desc. | [optional] [enum: asc, desc]
 **listedDaysMin** | **Integer**| Listed at least this many days. | [optional]
 **listedDaysMax** | **Integer**| Listed at most this many days. | [optional]
 **noPriceChangeDays** | **Integer**| The price has not changed for at least this many days. | [optional]
 **engagementMin** | **Integer**| At least this many likes + watchers across the listing&#39;s marketplaces. | [optional]

### Return type

**ListListingsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listLiveStreamClips"></a>
# **listLiveStreamClips**
> ListLiveStreamClipsResponse listLiveStreamClips(id).execute();

The show’s shoppable clips, newest first: title, playback + thumbnail URLs, the range of the replay it was cut from and the listings it sells.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      ListLiveStreamClipsResponse result = apiInstance.listLiveStreamClips(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listLiveStreamClips");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**ListLiveStreamClipsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listLiveStreams"></a>
# **listLiveStreams**
> ListLiveStreamsResponse listLiveStreams().execute();

Your live shows, newest scheduled first: status, cover, category, connection method and peak viewers.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      ListLiveStreamsResponse result = apiInstance.listLiveStreams()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listLiveStreams");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListLiveStreamsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listPassportEvents"></a>
# **listPassportEvents**
> ListPassportEventsResponse listPassportEvents(id).execute();

A passport’s event history, newest first (never a buyer or a price).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      ListPassportEventsResponse result = apiInstance.listPassportEvents(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listPassportEvents");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**ListPassportEventsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listPassportPrintTargets"></a>
# **listPassportPrintTargets**
> ListPassportPrintTargetsResponse listPassportPrintTargets().execute();

Your printer agents (online, printers, default) and the passport label templates each can print.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      ListPassportPrintTargetsResponse result = apiInstance.listPassportPrintTargets()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listPassportPrintTargets");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListPassportPrintTargetsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listPassports"></a>
# **listPassports**
> ListPassportsResponse listPassports().q(q).status(status).custody(custody).tag(tag).printed(printed).itemId(itemId).platformListingId(platformListingId).cursor(cursor).limit(limit).execute();

Product passports you registered (optionally for one Crossly listing): the code and URL each tag carries.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String q = "q_example"; // String | 
    String status = "active"; // String | 
    String custody = "in_vault"; // String | 
    String tag = "none"; // String | 
    String printed = "no"; // String | 
    String itemId = "itemId_example"; // String | 
    String platformListingId = "platformListingId_example"; // String | 
    String cursor = "cursor_example"; // String | 
    BigDecimal limit = new BigDecimal(78); // BigDecimal | 
    try {
      ListPassportsResponse result = apiInstance.listPassports()
            .q(q)
            .status(status)
            .custody(custody)
            .tag(tag)
            .printed(printed)
            .itemId(itemId)
            .platformListingId(platformListingId)
            .cursor(cursor)
            .limit(limit)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listPassports");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **String**|  | [optional]
 **status** | **String**|  | [optional] [enum: active, draft, revoked]
 **custody** | **String**|  | [optional] [enum: in_vault, with_seller, to_vault, with_owner]
 **tag** | **String**|  | [optional] [enum: none, bound]
 **printed** | **String**|  | [optional] [enum: no, yes]
 **itemId** | **String**|  | [optional]
 **platformListingId** | **String**|  | [optional]
 **cursor** | **String**|  | [optional]
 **limit** | **BigDecimal**|  | [optional]

### Return type

**ListPassportsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listRentalOffers"></a>
# **listRentalOffers**
> ListRentalOffersResponse listRentalOffers().execute();

What you offer for rent. Each offer carries &#x60;policy&#x60;: the return and payment policies it inherits from Settings › Policies, resolved (preset ids and names, the level they came from, protections, claim window, deposit, accepted methods, and editPath), with &#x60;returnPolicyOverride&#x60; when the offer writes its own return text.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      ListRentalOffersResponse result = apiInstance.listRentalOffers()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listRentalOffers");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListRentalOffersResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listStockxCatalogVariants"></a>
# **listStockxCatalogVariants**
> ListStockxCatalogVariantsResponse listStockxCatalogVariants(productId).execute();

List the sizes (variants) of a StockX catalog product.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String productId = "productId_example"; // String | 
    try {
      ListStockxCatalogVariantsResponse result = apiInstance.listStockxCatalogVariants(productId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listStockxCatalogVariants");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **productId** | **String**|  |

### Return type

**ListStockxCatalogVariantsResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listStories"></a>
# **listStories**
> ListStoriesResponse listStories().execute();

Your active story slides (newest run first, each run in play order), with their overlays: text, listing stickers, @mentions, links, emoji and drawing.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      ListStoriesResponse result = apiInstance.listStories()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listStories");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListStoriesResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="listStoryAuto"></a>
# **listStoryAuto**
> ListStoryAutoResponse listStoryAuto().execute();

Auto-stories: stories Crossly posts for you (new_listings: the day’s new listings each evening; drop_starting: a drop in its last hour; price_drops: 3+ markdowns in a day; going_live: a live show starting). Each kind with enabled and the workflow behind it.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      ListStoryAutoResponse result = apiInstance.listStoryAuto()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#listStoryAuto");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**ListStoryAutoResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateEvent"></a>
# **updateEvent**
> EventResponse updateEvent(id, updateEventRequest).execute();

Edit an event. Omitted fields are unchanged; null clears.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateEventRequest updateEventRequest = new UpdateEventRequest(); // UpdateEventRequest | 
    try {
      EventResponse result = apiInstance.updateEvent(id, updateEventRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateEvent");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updateEventRequest** | **UpdateEventRequest**|  |

### Return type

**EventResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateHotspot"></a>
# **updateHotspot**
> UpdateHotspotResponse updateHotspot(updateHotspotRequest).execute();

Tag your listings at points on a story or lookbook photo (shop the look). Replaces that photo’s tags; at most 12.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UpdateHotspotRequest updateHotspotRequest = new UpdateHotspotRequest(); // UpdateHotspotRequest | 
    try {
      UpdateHotspotResponse result = apiInstance.updateHotspot(updateHotspotRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateHotspot");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateHotspotRequest** | **UpdateHotspotRequest**|  |

### Return type

**UpdateHotspotResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateListing"></a>
# **updateListing**
> UpdateListingResponse updateListing(id, updateListingRequest).execute();

Edit a listing and fan out update jobs to existing platform listings.

The fields to change go in &#x60;changes&#x60; (a sparse object, e.g. &#x60;{ \&quot;changes\&quot;: { \&quot;price\&quot;: 24.99 } }&#x60;). &#x60;data&#x60; is accepted as an alias of &#x60;changes&#x60; (the name create and bulk create use); sending both is a 400. Omit &#x60;platforms&#x60; to push the edit everywhere the listing is live.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    UpdateListingRequest updateListingRequest = new UpdateListingRequest(); // UpdateListingRequest | 
    try {
      UpdateListingResponse result = apiInstance.updateListing(id, updateListingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateListing");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **updateListingRequest** | **UpdateListingRequest**|  |

### Return type

**UpdateListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateListingAssignee"></a>
# **updateListingAssignee**
> UpdateOrderAssigneeResponse updateListingAssignee().execute();

Assign many listings to a teammate, round robin across several, or unassign them (null).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      UpdateOrderAssigneeResponse result = apiInstance.updateListingAssignee()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateListingAssignee");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateOrderAssigneeResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateListingAssigneeById"></a>
# **updateListingAssigneeById**
> UpdateOrderAssigneeByIdResponse updateListingAssigneeById(id).execute();

Assign one listing to a teammate, or unassign it (null).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      UpdateOrderAssigneeByIdResponse result = apiInstance.updateListingAssigneeById(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateListingAssigneeById");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**UpdateOrderAssigneeByIdResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateListingCsvPreset"></a>
# **updateListingCsvPreset**
> UpdateListingCsvPresetResponse updateListingCsvPreset().execute();

Replace the store&#39;s saved listings CSV column presets ({ presets: [{ id?, name, columns: [{ key, header }] }] }).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      UpdateListingCsvPresetResponse result = apiInstance.updateListingCsvPreset()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateListingCsvPreset");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateListingCsvPresetResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateListingCustom"></a>
# **updateListingCustom**
> UpdateListingCustomResponse updateListingCustom(id, updateListingCustomRequest).execute();

Set a listing’s customs: HS code (6–10 digits), country of origin, and countries this item must not ship to on Crossly. Omitted fields are left alone; null (or [] for restrictedCountries) clears.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    UpdateListingCustomRequest updateListingCustomRequest = new UpdateListingCustomRequest(); // UpdateListingCustomRequest | 
    try {
      UpdateListingCustomResponse result = apiInstance.updateListingCustom(id, updateListingCustomRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateListingCustom");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **updateListingCustomRequest** | **UpdateListingCustomRequest**|  |

### Return type

**UpdateListingCustomResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateListingDefault"></a>
# **updateListingDefault**
> UpdateListingDefaultResponse updateListingDefault().execute();

Update the store&#39;s listing defaults.

Only the fields sent change. &#x60;ai&#x60; merges one level deep (&#x60;{ ai: { tone: \&quot;friendly\&quot; } }&#x60; keeps the rest); &#x60;ai.templates&#x60; (at most 10, each { id?, name, prompt }; a template without an id gets one), &#x60;marketplaceFooters&#x60;, &#x60;defaultMarketplaces&#x60; and &#x60;photoFit&#x60; (marketplace id → none | crop | pad_white | pad_black) replace the whole list or map. Unknown keys are a 400. Send &#x60;expectedVersion&#x60; to refuse a save over a newer one (409). Returns the listing defaults.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    try {
      UpdateListingDefaultResponse result = apiInstance.updateListingDefault()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateListingDefault");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

**UpdateListingDefaultResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateListingPlatformListing"></a>
# **updateListingPlatformListing**
> UpdateListingPlatformListingResponse updateListingPlatformListing(id, plId, updateListingPlatformListingRequest).execute();

Set one marketplace copy&#39;s price (e.g. the ebay.com copy of a listing also live on ebay.co.uk), in that copy&#39;s own currency.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    UUID plId = UUID.randomUUID(); // UUID | 
    UpdateListingPlatformListingRequest updateListingPlatformListingRequest = new UpdateListingPlatformListingRequest(); // UpdateListingPlatformListingRequest | 
    try {
      UpdateListingPlatformListingResponse result = apiInstance.updateListingPlatformListing(id, plId, updateListingPlatformListingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateListingPlatformListing");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **UUID**|  |
 **plId** | **UUID**|  |
 **updateListingPlatformListingRequest** | **UpdateListingPlatformListingRequest**|  |

### Return type

**UpdateListingPlatformListingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateListingWordRule"></a>
# **updateListingWordRule**
> CreateListingWordRuleResponse updateListingWordRule(id).execute();

Change a word alert.

Only the fields sent change ({ platform? (a marketplace id or \&quot;all\&quot;, default all), pattern (≤ 200 characters), match? (word: the whole word or phrase, any case | regex: your own pattern, any case), fields? (title, description, tags, brand; [] &#x3D; all), severity? (warn | block: a block hit stops that marketplace&#39;s publish), note?, enabled? }). A built-in (&#x60;default:&lt;key&gt;&#x60;) takes only &#x60;enabled&#x60; and &#x60;severity&#x60;. Returns the rule.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      CreateListingWordRuleResponse result = apiInstance.updateListingWordRule(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateListingWordRule");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |

### Return type

**CreateListingWordRuleResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateLiveDestination"></a>
# **updateLiveDestination**
> LiveDestinationResponse updateLiveDestination(id).updateLiveDestinationRequest(updateLiveDestinationRequest).execute();

Change a simulcast destination: label, rtmpUrl, streamKey (replaces the saved key) or enabled (on for new shows).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateLiveDestinationRequest updateLiveDestinationRequest = new UpdateLiveDestinationRequest(); // UpdateLiveDestinationRequest | 
    try {
      LiveDestinationResponse result = apiInstance.updateLiveDestination(id)
            .updateLiveDestinationRequest(updateLiveDestinationRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateLiveDestination");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updateLiveDestinationRequest** | **UpdateLiveDestinationRequest**|  | [optional]

### Return type

**LiveDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateLiveSetting"></a>
# **updateLiveSetting**
> GetLiveSettingResponse updateLiveSetting().updateLiveSettingRequest(updateLiveSettingRequest).execute();

Change the store’s live-show defaults (any subset): auctionSeconds (15, 30, 60, 120 or 300), chatBannedKeywords (replaces the list; copied onto shows scheduled after this), giveaway { entryMethod, entryKeyword (comment only), winnersCount 1–50 }.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UpdateLiveSettingRequest updateLiveSettingRequest = new UpdateLiveSettingRequest(); // UpdateLiveSettingRequest | 
    try {
      GetLiveSettingResponse result = apiInstance.updateLiveSetting()
            .updateLiveSettingRequest(updateLiveSettingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateLiveSetting");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLiveSettingRequest** | **UpdateLiveSettingRequest**|  | [optional]

### Return type

**GetLiveSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateLiveStream"></a>
# **updateLiveStream**
> LiveStreamResponse updateLiveStream(id).updateLiveStreamRequest(updateLiveStreamRequest).execute();

Edit a show that has not ended: title, description, cover, category, start time (not once live) or connection method (browser | phone | encoder).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateLiveStreamRequest updateLiveStreamRequest = new UpdateLiveStreamRequest(); // UpdateLiveStreamRequest | 
    try {
      LiveStreamResponse result = apiInstance.updateLiveStream(id)
            .updateLiveStreamRequest(updateLiveStreamRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateLiveStream");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updateLiveStreamRequest** | **UpdateLiveStreamRequest**|  | [optional]

### Return type

**LiveStreamResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateLiveStreamDestination"></a>
# **updateLiveStreamDestination**
> GetLiveStreamDestinationResponse updateLiveStreamDestination(id).updateLiveStreamDestinationRequest(updateLiveStreamDestinationRequest).execute();

Choose where the show is re-broadcast: destinationIds replaces the set. On a live show a newly chosen destination starts at once and a dropped one stops; refused once the show has ended.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateLiveStreamDestinationRequest updateLiveStreamDestinationRequest = new UpdateLiveStreamDestinationRequest(); // UpdateLiveStreamDestinationRequest | 
    try {
      GetLiveStreamDestinationResponse result = apiInstance.updateLiveStreamDestination(id)
            .updateLiveStreamDestinationRequest(updateLiveStreamDestinationRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateLiveStreamDestination");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updateLiveStreamDestinationRequest** | **UpdateLiveStreamDestinationRequest**|  | [optional]

### Return type

**GetLiveStreamDestinationResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateLiveStreamLineup"></a>
# **updateLiveStreamLineup**
> UpdateLiveStreamLineupResponse updateLiveStreamLineup(id, updateLiveStreamLineupRequest).execute();

Set a live show’s lineup: your Crossly listings, in the order you will sell them. Buyers see it before they join; a sale of a lineup item while the show is live is recorded at its replay moment. &#x60;fromVault&#x60; names the items that ship from your Crossly vault (each listing’s inventory item needs a unit you sent in; omitted &#x3D; every item keeps its source): when one sells the vault ships it, you never pack it.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateLiveStreamLineupRequest updateLiveStreamLineupRequest = new UpdateLiveStreamLineupRequest(); // UpdateLiveStreamLineupRequest | 
    try {
      UpdateLiveStreamLineupResponse result = apiInstance.updateLiveStreamLineup(id, updateLiveStreamLineupRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateLiveStreamLineup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updateLiveStreamLineupRequest** | **UpdateLiveStreamLineupRequest**|  |

### Return type

**UpdateLiveStreamLineupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateLiveStreamPromote"></a>
# **updateLiveStreamPromote**
> GetLiveStreamPromoteResponse updateLiveStreamPromote(id).updateLiveStreamPromoteRequest(updateLiveStreamPromoteRequest).execute();

Set a show’s own promo toggles (story, push, email, shareCard); null for a key goes back to the store default. Refused once the show has ended.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateLiveStreamPromoteRequest updateLiveStreamPromoteRequest = new UpdateLiveStreamPromoteRequest(); // UpdateLiveStreamPromoteRequest | 
    try {
      GetLiveStreamPromoteResponse result = apiInstance.updateLiveStreamPromote(id)
            .updateLiveStreamPromoteRequest(updateLiveStreamPromoteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateLiveStreamPromote");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updateLiveStreamPromoteRequest** | **UpdateLiveStreamPromoteRequest**|  | [optional]

### Return type

**GetLiveStreamPromoteResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateLiveStreamPromoteSetting"></a>
# **updateLiveStreamPromoteSetting**
> GetLiveStreamPromoteSettingResponse updateLiveStreamPromoteSetting().updateLiveStreamPromoteSettingRequest(updateLiveStreamPromoteSettingRequest).execute();

Change your store’s live show promo defaults. Keys left out keep their value; email needs emailLookbookId (one of your lookbooks) and emailFooterAddress.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UpdateLiveStreamPromoteSettingRequest updateLiveStreamPromoteSettingRequest = new UpdateLiveStreamPromoteSettingRequest(); // UpdateLiveStreamPromoteSettingRequest | 
    try {
      GetLiveStreamPromoteSettingResponse result = apiInstance.updateLiveStreamPromoteSetting()
            .updateLiveStreamPromoteSettingRequest(updateLiveStreamPromoteSettingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateLiveStreamPromoteSetting");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateLiveStreamPromoteSettingRequest** | **UpdateLiveStreamPromoteSettingRequest**|  | [optional]

### Return type

**GetLiveStreamPromoteSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updatePassport"></a>
# **updatePassport**
> UpdatePassportResponse updatePassport(id).updatePassportRequest(updatePassportRequest).execute();

Change what a passport says (title, condition, maker, year, materials, notes) or add photo URLs (photos append: a passport keeps the ones it was registered with).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdatePassportRequest updatePassportRequest = new UpdatePassportRequest(); // UpdatePassportRequest | 
    try {
      UpdatePassportResponse result = apiInstance.updatePassport(id)
            .updatePassportRequest(updatePassportRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updatePassport");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updatePassportRequest** | **UpdatePassportRequest**|  | [optional]

### Return type

**UpdatePassportResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updatePassportDraft"></a>
# **updatePassportDraft**
> PassportDraftResponse updatePassportDraft(id).updatePassportDraftRequest(updatePassportDraftRequest).execute();

Move a draft to a step, pick its label template, add items or remove draft passports.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdatePassportDraftRequest updatePassportDraftRequest = new UpdatePassportDraftRequest(); // UpdatePassportDraftRequest | 
    try {
      PassportDraftResponse result = apiInstance.updatePassportDraft(id)
            .updatePassportDraftRequest(updatePassportDraftRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updatePassportDraft");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updatePassportDraftRequest** | **UpdatePassportDraftRequest**|  | [optional]

### Return type

**PassportDraftResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updatePricingSetting"></a>
# **updatePricingSetting**
> GetPricingSettingResponse updatePricingSetting(updatePricingSettingRequest).execute();

Turn own-price match and/or layaway on or off for every one of your stores. One store: PUT /v1/storefronts/{id}/settings.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UpdatePricingSettingRequest updatePricingSettingRequest = new UpdatePricingSettingRequest(); // UpdatePricingSettingRequest | 
    try {
      GetPricingSettingResponse result = apiInstance.updatePricingSetting(updatePricingSettingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updatePricingSetting");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updatePricingSettingRequest** | **UpdatePricingSettingRequest**|  |

### Return type

**GetPricingSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateRentalOffer"></a>
# **updateRentalOffer**
> UpdateRentalOfferResponse updateRentalOffer(platformListingId, updateRentalOfferRequest).execute();

Offer a Crossly listing for rent: day rate, optional week rate, deposit, min/max days, turnaround buffer, rent-only (off sale while offered), seller approval, unavailable date ranges (blackoutRanges, inclusive YYYY-MM-DD) and a return policy. Keeps the listing’s own rental terms in step. Needs a ship-from address.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String platformListingId = "platformListingId_example"; // String | 
    UpdateRentalOfferRequest updateRentalOfferRequest = new UpdateRentalOfferRequest(); // UpdateRentalOfferRequest | 
    try {
      UpdateRentalOfferResponse result = apiInstance.updateRentalOffer(platformListingId, updateRentalOfferRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateRentalOffer");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platformListingId** | **String**|  |
 **updateRentalOfferRequest** | **UpdateRentalOfferRequest**|  |

### Return type

**UpdateRentalOfferResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateRentalSetting"></a>
# **updateRentalSetting**
> GetRentalSettingResponse updateRentalSetting().updateRentalSettingRequest(updateRentalSettingRequest).execute();

Set the store’s rental defaults and payout timing (on_start needs 3 rentals that came back).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    UpdateRentalSettingRequest updateRentalSettingRequest = new UpdateRentalSettingRequest(); // UpdateRentalSettingRequest | 
    try {
      GetRentalSettingResponse result = apiInstance.updateRentalSetting()
            .updateRentalSettingRequest(updateRentalSettingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateRentalSetting");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **updateRentalSettingRequest** | **UpdateRentalSettingRequest**|  | [optional]

### Return type

**GetRentalSettingResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateStoryAuto"></a>
# **updateStoryAuto**
> UpdateStoryAutoResponse updateStoryAuto(kind, enabledRequest).execute();

Turn one auto-story kind on or off: { enabled }. The first switch-on creates its workflow from the template (active); later switches flip it, keeping your edits.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String kind = "kind_example"; // String | 
    EnabledRequest enabledRequest = new EnabledRequest(); // EnabledRequest | 
    try {
      UpdateStoryAutoResponse result = apiInstance.updateStoryAuto(kind, enabledRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateStoryAuto");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | **String**|  |
 **enabledRequest** | **EnabledRequest**|  |

### Return type

**UpdateStoryAutoResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="updateVariationGroup"></a>
# **updateVariationGroup**
> CreateVariationGroupResponse updateVariationGroup(id).updateVariationGroupRequest(updateVariationGroupRequest).execute();

Retitle a group, rename its axis, or change a group&#39;s purchase rule (written into every member&#39;s description).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.ListingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    ListingsApi apiInstance = new ListingsApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateVariationGroupRequest updateVariationGroupRequest = new UpdateVariationGroupRequest(); // UpdateVariationGroupRequest | 
    try {
      CreateVariationGroupResponse result = apiInstance.updateVariationGroup(id)
            .updateVariationGroupRequest(updateVariationGroupRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling ListingsApi#updateVariationGroup");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **String**|  |
 **updateVariationGroupRequest** | **UpdateVariationGroupRequest**|  | [optional]

### Return type

**CreateVariationGroupResponse**

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

