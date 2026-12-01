# StorefrontApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createStorefrontConsignmentConsignor**](StorefrontApi.md#createStorefrontConsignmentConsignor) | **POST** /v1/storefront/consignment/consignors | Add a consignor and their first agreement (the store’s default terms unless &#x60;agreement&#x60; is sent). A Stripe Connect payout method needs their &#x60;stripeAccountId&#x60;.
[**createStorefrontConsignmentConsignorAgreement**](StorefrontApi.md#createStorefrontConsignmentConsignorAgreement) | **POST** /v1/storefront/consignment/consignors/{id}/agreements | A new agreement for a consignor (new terms, or their signature: &#x60;signed&#x60; + &#x60;signatureName&#x60;). Items taken in from now on use it; items already in keep the split they came in on.
[**createStorefrontConsignmentConsignorItem**](StorefrontApi.md#createStorefrontConsignmentConsignorItem) | **POST** /v1/storefront/consignment/consignors/{id}/items | Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
[**createStorefrontConsignmentConsignorPayout**](StorefrontApi.md#createStorefrontConsignmentConsignorPayout) | **POST** /v1/storefront/consignment/consignors/{id}/payouts | Mark money paid to a consignor (&#x60;amountCents&#x60;, at most what is owed). &#x60;method&#x60; manual (default) or stripe_connect_transfer with the &#x60;stripeTransferId&#x60; you made.
[**createStorefrontConsignmentIntakeAccept**](StorefrontApi.md#createStorefrontConsignmentIntakeAccept) | **POST** /v1/storefront/consignment/intakes/{id}/accept | Accept a lot into inventory: one item per &#x60;items&#x60; entry (else &#x60;itemCount&#x60; items from the description), for &#x60;consignorId&#x60; or a new consignor from the sender. Items with photos get a Magic List AI draft (&#x60;magicDraft&#x60;, default true); nothing is published.
[**createStorefrontConsignmentIntakeDecline**](StorefrontApi.md#createStorefrontConsignmentIntakeDecline) | **POST** /v1/storefront/consignment/intakes/{id}/decline | Decline a lot, with an optional &#x60;reason&#x60;.
[**createStorefrontConsignmentItemResolve**](StorefrontApi.md#createStorefrontConsignmentItemResolve) | **POST** /v1/storefront/consignment/items/{id}/resolve | Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
[**createStorefrontHighlight**](StorefrontApi.md#createStorefrontHighlight) | **POST** /v1/storefront/highlights | Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
[**createStorefrontHighlightItem**](StorefrontApi.md#createStorefrontHighlightItem) | **POST** /v1/storefront/highlights/{id}/items | Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
[**createStorefrontProfileSuggestShelve**](StorefrontApi.md#createStorefrontProfileSuggestShelve) | **POST** /v1/storefront/profile/suggest-shelves | Profile shelves proposed from your top tags and categories (not saved).
[**createStorefrontReviewImport**](StorefrontApi.md#createStorefrontReviewImport) | **POST** /v1/storefront/reviews/import | Copy new feedback from eBay and Etsy now (or just &#x60;platform&#x60;). Each result says how many were added and updated, or why it did not run (not connected, already running).
[**createStorefrontReviewReply**](StorefrontApi.md#createStorefrontReviewReply) | **POST** /v1/storefront/reviews/{id}/reply | Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
[**createStorefrontReviewSuggestReply**](StorefrontApi.md#createStorefrontReviewSuggestReply) | **POST** /v1/storefront/reviews/{id}/suggest-reply | Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
[**createStorefrontSection**](StorefrontApi.md#createStorefrontSection) | **POST** /v1/storefront/sections | Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
[**createStorefrontSitePost**](StorefrontApi.md#createStorefrontSitePost) | **POST** /v1/storefront/site/posts | Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
[**createStorefrontSitePostPublish**](StorefrontApi.md#createStorefrontSitePostPublish) | **POST** /v1/storefront/site/posts/{id}/publish | Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
[**createStorefrontSitePostUnpublish**](StorefrontApi.md#createStorefrontSitePostUnpublish) | **POST** /v1/storefront/site/posts/{id}/unpublish | Take a Journal post down (its draft is kept).
[**createStorefrontSitePreview**](StorefrontApi.md#createStorefrontSitePreview) | **POST** /v1/storefront/site/preview | Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
[**createStorefrontSitePublish**](StorefrontApi.md#createStorefrontSitePublish) | **POST** /v1/storefront/site/publish | Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
[**createStorefrontSiteResolve**](StorefrontApi.md#createStorefrontSiteResolve) | **POST** /v1/storefront/site/resolve | The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
[**createStorefrontSiteStarter**](StorefrontApi.md#createStorefrontSiteStarter) | **POST** /v1/storefront/site/starter | Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
[**createStorefrontSiteSuggest**](StorefrontApi.md#createStorefrontSiteSuggest) | **POST** /v1/storefront/site/suggest | Auto-build: website sections proposed from your top tags and categories (not saved).
[**createStorefrontSiteVersionRestore**](StorefrontApi.md#createStorefrontSiteVersionRestore) | **POST** /v1/storefront/site/versions/{id}/restore | Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
[**createStorefrontTradeSitePublish**](StorefrontApi.md#createStorefrontTradeSitePublish) | **POST** /v1/storefront/trade-site/publish | Publish the trade site draft (a version is kept).
[**createStorefrontTradeSiteResolve**](StorefrontApi.md#createStorefrontTradeSiteResolve) | **POST** /v1/storefront/trade-site/resolve | The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
[**createStorefrontTradeSiteStarter**](StorefrontApi.md#createStorefrontTradeSiteStarter) | **POST** /v1/storefront/trade-site/starter | Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
[**createStorefrontTradeSiteSuggest**](StorefrontApi.md#createStorefrontTradeSiteSuggest) | **POST** /v1/storefront/trade-site/suggest | Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
[**deleteStorefrontHighlight**](StorefrontApi.md#deleteStorefrontHighlight) | **DELETE** /v1/storefront/highlights/{id} | Delete a highlight and its saved stories. The original stories are unaffected.
[**deleteStorefrontHighlightItem**](StorefrontApi.md#deleteStorefrontHighlightItem) | **DELETE** /v1/storefront/highlights/{id}/items/{itemId} | Remove one saved story from a highlight.
[**deleteStorefrontSection**](StorefrontApi.md#deleteStorefrontSection) | **DELETE** /v1/storefront/sections/{id} | Remove a section. Listings on a removed shelf stay live.
[**deleteStorefrontSitePost**](StorefrontApi.md#deleteStorefrontSitePost) | **DELETE** /v1/storefront/site/posts/{id} | Delete a Journal post.
[**getStorefront**](StorefrontApi.md#getStorefront) | **GET** /v1/storefront | Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
[**getStorefrontConsignmentConsignor**](StorefrontApi.md#getStorefrontConsignmentConsignor) | **GET** /v1/storefront/consignment/consignors/{id} | One consignor: their agreements (newest &#x3D; current), items (active, sold, ended, with share and due date) and payouts.
[**getStorefrontConsignmentConsignorStatement**](StorefrontApi.md#getStorefrontConsignmentConsignorStatement) | **GET** /v1/storefront/consignment/consignors/{id}/statement | A consignor’s statement for &#x60;month&#x60; (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
[**getStorefrontConsignmentNeedsYou**](StorefrontApi.md#getStorefrontConsignmentNeedsYou) | **GET** /v1/storefront/consignment/needs-you | What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
[**getStorefrontConsignmentSetting**](StorefrontApi.md#getStorefrontConsignmentSetting) | **GET** /v1/storefront/consignment/settings | Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
[**getStorefrontMerch**](StorefrontApi.md#getStorefrontMerch) | **GET** /v1/storefront/merch | Your store&#39;s live listings by tag, category, condition and brand, with the price range: what product sources can select.
[**getStorefrontProfile**](StorefrontApi.md#getStorefrontProfile) | **GET** /v1/storefront/profile | Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
[**getStorefrontReviewSummary**](StorefrontApi.md#getStorefrontReviewSummary) | **GET** /v1/storefront/reviews/summary | The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
[**getStorefrontShipping**](StorefrontApi.md#getStorefrontShipping) | **GET** /v1/storefront/shipping | Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
[**getStorefrontSite**](StorefrontApi.md#getStorefrontSite) | **GET** /v1/storefront/site | Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
[**getStorefrontSitePost**](StorefrontApi.md#getStorefrontSitePost) | **GET** /v1/storefront/site/posts/{id} | One Journal post: its draft, what is live, status and dates.
[**getStorefrontTradeSite**](StorefrontApi.md#getStorefrontTradeSite) | **GET** /v1/storefront/trade-site | Your store&#39;s trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
[**listStorefrontConsignmentConsignors**](StorefrontApi.md#listStorefrontConsignmentConsignors) | **GET** /v1/storefront/consignment/consignors | Your consignors with items, sold and owed (cents). Filters: &#x60;q&#x60; (name, email, phone), &#x60;status&#x60; (active | archived | all), &#x60;owed&#x60; (owed | all), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**listStorefrontConsignmentIntakes**](StorefrontApi.md#listStorefrontConsignmentIntakes) | **GET** /v1/storefront/consignment/intakes | Lots sent through your public Consign with us page. &#x60;status&#x60; pending (default) | accepted | declined | all, &#x60;page&#x60;, &#x60;pageSize&#x60;.
[**listStorefrontHighlights**](StorefrontApi.md#listStorefrontHighlights) | **GET** /v1/storefront/highlights | Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
[**listStorefrontReviews**](StorefrontApi.md#listStorefrontReviews) | **GET** /v1/storefront/reviews | Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: &#x60;q&#x60; (text or item), &#x60;source&#x60; (crossly | ebay | etsy | all), &#x60;rating&#x60; (1-5 | all), &#x60;reply&#x60; (needs | replied | all), &#x60;visibility&#x60; (shown | hidden | featured | all), &#x60;sort&#x60; (newest | oldest | lowest | highest), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**listStorefrontSections**](StorefrontApi.md#listStorefrontSections) | **GET** /v1/storefront/sections | Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
[**listStorefrontSitePosts**](StorefrontApi.md#listStorefrontSitePosts) | **GET** /v1/storefront/site/posts | Your website&#39;s Journal posts (drafts and published), newest change first.
[**listStorefrontSiteVersions**](StorefrontApi.md#listStorefrontSiteVersions) | **GET** /v1/storefront/site/versions | Saved versions of the website, newest first (publish, restore and template points; up to 30).
[**listStorefrontStoryArchive**](StorefrontApi.md#listStorefrontStoryArchive) | **GET** /v1/storefront/stories/archive | Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before &#x3D; meta.nextCursor of the previous page.
[**updateStorefront**](StorefrontApi.md#updateStorefront) | **PUT** /v1/storefront | Update your storefront design. Omitted fields are unchanged, null clears. published&#x3D;false keeps the design as a draft and buyers see the standard storefront.
[**updateStorefrontConsignmentConsignor**](StorefrontApi.md#updateStorefrontConsignmentConsignor) | **PATCH** /v1/storefront/consignment/consignors/{id} | Change a consignor’s contact, payout method, notes or default split, or archive them (&#x60;archived: true&#x60;).
[**updateStorefrontConsignmentSetting**](StorefrontApi.md#updateStorefrontConsignmentSetting) | **PATCH** /v1/storefront/consignment/settings | Change the consignment settings: &#x60;accepting&#x60;, &#x60;showOnProfile&#x60;, &#x60;intro&#x60;, &#x60;terms&#x60; { splitBps, minPriceCents, durationDays, unsoldAction }.
[**updateStorefrontHighlight**](StorefrontApi.md#updateStorefrontHighlight) | **PATCH** /v1/storefront/highlights/{id} | Rename a highlight or change its cover (coverUrl null &#x3D; use the first story).
[**updateStorefrontHighlightItemOrder**](StorefrontApi.md#updateStorefrontHighlightItemOrder) | **PUT** /v1/storefront/highlights/{id}/items/order | Set the order of a highlight’s saved stories: every item id, first to last.
[**updateStorefrontHighlightOrder**](StorefrontApi.md#updateStorefrontHighlightOrder) | **PUT** /v1/storefront/highlights/order | Set the highlight order in one call: every highlight id, first to last.
[**updateStorefrontProfile**](StorefrontApi.md#updateStorefrontProfile) | **PUT** /v1/storefront/profile | Replace your shop profile (a complete ShopProfile). Saved straight away.
[**updateStorefrontReview**](StorefrontApi.md#updateStorefrontReview) | **PATCH** /v1/storefront/reviews/{id} | Take a review off your showcase (&#x60;hidden&#x60;) or pin it to its front (&#x60;featured&#x60;). Hiding never removes a review from your public list or your rating.
[**updateStorefrontSection**](StorefrontApi.md#updateStorefrontSection) | **PATCH** /v1/storefront/sections/{id} | Rename, show/hide, refill (listings shelves) or reconfigure a section.
[**updateStorefrontSectionReorder**](StorefrontApi.md#updateStorefrontSectionReorder) | **PUT** /v1/storefront/sections/reorder | Set the section order in one atomic call: every section id, top to bottom.
[**updateStorefrontShipping**](StorefrontApi.md#updateStorefrontShipping) | **PUT** /v1/storefront/shipping | Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
[**updateStorefrontSiteDraft**](StorefrontApi.md#updateStorefrontSiteDraft) | **PUT** /v1/storefront/site/draft | Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
[**updateStorefrontSiteEnabled**](StorefrontApi.md#updateStorefrontSiteEnabled) | **PUT** /v1/storefront/site/enabled | Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
[**updateStorefrontSitePost**](StorefrontApi.md#updateStorefrontSitePost) | **PUT** /v1/storefront/site/posts/{id} | Save a Journal post&#39;s draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
[**updateStorefrontTradeSiteDraft**](StorefrontApi.md#updateStorefrontTradeSiteDraft) | **PUT** /v1/storefront/trade-site/draft | Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
[**updateStorefrontTradeSiteEnabled**](StorefrontApi.md#updateStorefrontTradeSiteEnabled) | **PUT** /v1/storefront/trade-site/enabled | Switch the trade site on (needs a publish first) or off.
[**updateStorefrontTradeSiteGating**](StorefrontApi.md#updateStorefrontTradeSiteGating) | **PUT** /v1/storefront/trade-site/gating | Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).


<a name="createStorefrontConsignmentConsignor"></a>
# **createStorefrontConsignmentConsignor**
> CreateStorefrontConsignmentConsignorResponse createStorefrontConsignmentConsignor().createStorefrontConsignmentConsignorRequest(createStorefrontConsignmentConsignorRequest).execute();

Add a consignor and their first agreement (the store’s default terms unless &#x60;agreement&#x60; is sent). A Stripe Connect payout method needs their &#x60;stripeAccountId&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateStorefrontConsignmentConsignorRequest createStorefrontConsignmentConsignorRequest = new CreateStorefrontConsignmentConsignorRequest(); // CreateStorefrontConsignmentConsignorRequest | 
    try {
      CreateStorefrontConsignmentConsignorResponse result = apiInstance.createStorefrontConsignmentConsignor()
            .createStorefrontConsignmentConsignorRequest(createStorefrontConsignmentConsignorRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontConsignmentConsignor");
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
 **createStorefrontConsignmentConsignorRequest** | **CreateStorefrontConsignmentConsignorRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentConsignorResponse**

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

<a name="createStorefrontConsignmentConsignorAgreement"></a>
# **createStorefrontConsignmentConsignorAgreement**
> CreateStorefrontConsignmentConsignorAgreementResponse createStorefrontConsignmentConsignorAgreement(id).createStorefrontConsignmentConsignorAgreementRequest(createStorefrontConsignmentConsignorAgreementRequest).execute();

A new agreement for a consignor (new terms, or their signature: &#x60;signed&#x60; + &#x60;signatureName&#x60;). Items taken in from now on use it; items already in keep the split they came in on.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateStorefrontConsignmentConsignorAgreementRequest createStorefrontConsignmentConsignorAgreementRequest = new CreateStorefrontConsignmentConsignorAgreementRequest(); // CreateStorefrontConsignmentConsignorAgreementRequest | 
    try {
      CreateStorefrontConsignmentConsignorAgreementResponse result = apiInstance.createStorefrontConsignmentConsignorAgreement(id)
            .createStorefrontConsignmentConsignorAgreementRequest(createStorefrontConsignmentConsignorAgreementRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontConsignmentConsignorAgreement");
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
 **createStorefrontConsignmentConsignorAgreementRequest** | **CreateStorefrontConsignmentConsignorAgreementRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentConsignorAgreementResponse**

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

<a name="createStorefrontConsignmentConsignorItem"></a>
# **createStorefrontConsignmentConsignorItem**
> DeleteLiveClipResponse createStorefrontConsignmentConsignorItem(id).listVaultMarketSupplyDeclaredValuesItem(listVaultMarketSupplyDeclaredValuesItem).execute();

Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    ListVaultMarketSupplyDeclaredValuesItem listVaultMarketSupplyDeclaredValuesItem = new ListVaultMarketSupplyDeclaredValuesItem(); // ListVaultMarketSupplyDeclaredValuesItem | 
    try {
      DeleteLiveClipResponse result = apiInstance.createStorefrontConsignmentConsignorItem(id)
            .listVaultMarketSupplyDeclaredValuesItem(listVaultMarketSupplyDeclaredValuesItem)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontConsignmentConsignorItem");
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
 **listVaultMarketSupplyDeclaredValuesItem** | **ListVaultMarketSupplyDeclaredValuesItem**|  | [optional]

### Return type

**DeleteLiveClipResponse**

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

<a name="createStorefrontConsignmentConsignorPayout"></a>
# **createStorefrontConsignmentConsignorPayout**
> CreateStorefrontConsignmentConsignorPayoutResponse createStorefrontConsignmentConsignorPayout(id).createStorefrontConsignmentConsignorPayoutRequest(createStorefrontConsignmentConsignorPayoutRequest).execute();

Mark money paid to a consignor (&#x60;amountCents&#x60;, at most what is owed). &#x60;method&#x60; manual (default) or stripe_connect_transfer with the &#x60;stripeTransferId&#x60; you made.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateStorefrontConsignmentConsignorPayoutRequest createStorefrontConsignmentConsignorPayoutRequest = new CreateStorefrontConsignmentConsignorPayoutRequest(); // CreateStorefrontConsignmentConsignorPayoutRequest | 
    try {
      CreateStorefrontConsignmentConsignorPayoutResponse result = apiInstance.createStorefrontConsignmentConsignorPayout(id)
            .createStorefrontConsignmentConsignorPayoutRequest(createStorefrontConsignmentConsignorPayoutRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontConsignmentConsignorPayout");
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
 **createStorefrontConsignmentConsignorPayoutRequest** | **CreateStorefrontConsignmentConsignorPayoutRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentConsignorPayoutResponse**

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

<a name="createStorefrontConsignmentIntakeAccept"></a>
# **createStorefrontConsignmentIntakeAccept**
> CreateStorefrontConsignmentIntakeAcceptResponse createStorefrontConsignmentIntakeAccept(id).createStorefrontConsignmentIntakeAcceptRequest(createStorefrontConsignmentIntakeAcceptRequest).execute();

Accept a lot into inventory: one item per &#x60;items&#x60; entry (else &#x60;itemCount&#x60; items from the description), for &#x60;consignorId&#x60; or a new consignor from the sender. Items with photos get a Magic List AI draft (&#x60;magicDraft&#x60;, default true); nothing is published.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateStorefrontConsignmentIntakeAcceptRequest createStorefrontConsignmentIntakeAcceptRequest = new CreateStorefrontConsignmentIntakeAcceptRequest(); // CreateStorefrontConsignmentIntakeAcceptRequest | 
    try {
      CreateStorefrontConsignmentIntakeAcceptResponse result = apiInstance.createStorefrontConsignmentIntakeAccept(id)
            .createStorefrontConsignmentIntakeAcceptRequest(createStorefrontConsignmentIntakeAcceptRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontConsignmentIntakeAccept");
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
 **createStorefrontConsignmentIntakeAcceptRequest** | **CreateStorefrontConsignmentIntakeAcceptRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentIntakeAcceptResponse**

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

<a name="createStorefrontConsignmentIntakeDecline"></a>
# **createStorefrontConsignmentIntakeDecline**
> CreateStorefrontConsignmentIntakeDeclineResponse createStorefrontConsignmentIntakeDecline(id).createStorefrontConsignmentIntakeDeclineRequest(createStorefrontConsignmentIntakeDeclineRequest).execute();

Decline a lot, with an optional &#x60;reason&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateStorefrontConsignmentIntakeDeclineRequest createStorefrontConsignmentIntakeDeclineRequest = new CreateStorefrontConsignmentIntakeDeclineRequest(); // CreateStorefrontConsignmentIntakeDeclineRequest | 
    try {
      CreateStorefrontConsignmentIntakeDeclineResponse result = apiInstance.createStorefrontConsignmentIntakeDecline(id)
            .createStorefrontConsignmentIntakeDeclineRequest(createStorefrontConsignmentIntakeDeclineRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontConsignmentIntakeDecline");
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
 **createStorefrontConsignmentIntakeDeclineRequest** | **CreateStorefrontConsignmentIntakeDeclineRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentIntakeDeclineResponse**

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

<a name="createStorefrontConsignmentItemResolve"></a>
# **createStorefrontConsignmentItemResolve**
> CreateStorefrontConsignmentItemResolveResponse createStorefrontConsignmentItemResolve(id).createStorefrontConsignmentItemResolveRequest(createStorefrontConsignmentItemResolveRequest).execute();

Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateStorefrontConsignmentItemResolveRequest createStorefrontConsignmentItemResolveRequest = new CreateStorefrontConsignmentItemResolveRequest(); // CreateStorefrontConsignmentItemResolveRequest | 
    try {
      CreateStorefrontConsignmentItemResolveResponse result = apiInstance.createStorefrontConsignmentItemResolve(id)
            .createStorefrontConsignmentItemResolveRequest(createStorefrontConsignmentItemResolveRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontConsignmentItemResolve");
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
 **createStorefrontConsignmentItemResolveRequest** | **CreateStorefrontConsignmentItemResolveRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentItemResolveResponse**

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

<a name="createStorefrontHighlight"></a>
# **createStorefrontHighlight**
> CreateStorefrontHighlightResponse createStorefrontHighlight().createStorefrontHighlightRequest(createStorefrontHighlightRequest).execute();

Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateStorefrontHighlightRequest createStorefrontHighlightRequest = new CreateStorefrontHighlightRequest(); // CreateStorefrontHighlightRequest | 
    try {
      CreateStorefrontHighlightResponse result = apiInstance.createStorefrontHighlight()
            .createStorefrontHighlightRequest(createStorefrontHighlightRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontHighlight");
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
 **createStorefrontHighlightRequest** | **CreateStorefrontHighlightRequest**|  | [optional]

### Return type

**CreateStorefrontHighlightResponse**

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

<a name="createStorefrontHighlightItem"></a>
# **createStorefrontHighlightItem**
> StorefrontHighlightResponse createStorefrontHighlightItem(id).createStorefrontHighlightItemRequest(createStorefrontHighlightItemRequest).execute();

Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateStorefrontHighlightItemRequest createStorefrontHighlightItemRequest = new CreateStorefrontHighlightItemRequest(); // CreateStorefrontHighlightItemRequest | 
    try {
      StorefrontHighlightResponse result = apiInstance.createStorefrontHighlightItem(id)
            .createStorefrontHighlightItemRequest(createStorefrontHighlightItemRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontHighlightItem");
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
 **createStorefrontHighlightItemRequest** | **CreateStorefrontHighlightItemRequest**|  | [optional]

### Return type

**StorefrontHighlightResponse**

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

<a name="createStorefrontProfileSuggestShelve"></a>
# **createStorefrontProfileSuggestShelve**
> CreateStorefrontProfileSuggestShelveResponse createStorefrontProfileSuggestShelve().execute();

Profile shelves proposed from your top tags and categories (not saved).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      CreateStorefrontProfileSuggestShelveResponse result = apiInstance.createStorefrontProfileSuggestShelve()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontProfileSuggestShelve");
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

**CreateStorefrontProfileSuggestShelveResponse**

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

<a name="createStorefrontReviewImport"></a>
# **createStorefrontReviewImport**
> CreateStorefrontReviewImportResponse createStorefrontReviewImport().createStorefrontReviewImportRequest(createStorefrontReviewImportRequest).execute();

Copy new feedback from eBay and Etsy now (or just &#x60;platform&#x60;). Each result says how many were added and updated, or why it did not run (not connected, already running).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateStorefrontReviewImportRequest createStorefrontReviewImportRequest = new CreateStorefrontReviewImportRequest(); // CreateStorefrontReviewImportRequest | 
    try {
      CreateStorefrontReviewImportResponse result = apiInstance.createStorefrontReviewImport()
            .createStorefrontReviewImportRequest(createStorefrontReviewImportRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontReviewImport");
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
 **createStorefrontReviewImportRequest** | **CreateStorefrontReviewImportRequest**|  | [optional]

### Return type

**CreateStorefrontReviewImportResponse**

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

<a name="createStorefrontReviewReply"></a>
# **createStorefrontReviewReply**
> UpdateStorefrontReviewResponse createStorefrontReviewReply(id).bodyRequest(bodyRequest).execute();

Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    BodyRequest bodyRequest = new BodyRequest(); // BodyRequest | 
    try {
      UpdateStorefrontReviewResponse result = apiInstance.createStorefrontReviewReply(id)
            .bodyRequest(bodyRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontReviewReply");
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
 **bodyRequest** | **BodyRequest**|  | [optional]

### Return type

**UpdateStorefrontReviewResponse**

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

<a name="createStorefrontReviewSuggestReply"></a>
# **createStorefrontReviewSuggestReply**
> CreateStorefrontReviewSuggestReplyResponse createStorefrontReviewSuggestReply(id).createStorefrontReviewSuggestReplyRequest(createStorefrontReviewSuggestReplyRequest).execute();

Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateStorefrontReviewSuggestReplyRequest createStorefrontReviewSuggestReplyRequest = new CreateStorefrontReviewSuggestReplyRequest(); // CreateStorefrontReviewSuggestReplyRequest | 
    try {
      CreateStorefrontReviewSuggestReplyResponse result = apiInstance.createStorefrontReviewSuggestReply(id)
            .createStorefrontReviewSuggestReplyRequest(createStorefrontReviewSuggestReplyRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontReviewSuggestReply");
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
 **createStorefrontReviewSuggestReplyRequest** | **CreateStorefrontReviewSuggestReplyRequest**|  | [optional]

### Return type

**CreateStorefrontReviewSuggestReplyResponse**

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

<a name="createStorefrontSection"></a>
# **createStorefrontSection**
> StorefrontSectionResponse createStorefrontSection().createStorefrontSectionRequest(createStorefrontSectionRequest).execute();

Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateStorefrontSectionRequest createStorefrontSectionRequest = new CreateStorefrontSectionRequest(); // CreateStorefrontSectionRequest | 
    try {
      StorefrontSectionResponse result = apiInstance.createStorefrontSection()
            .createStorefrontSectionRequest(createStorefrontSectionRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSection");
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
 **createStorefrontSectionRequest** | **CreateStorefrontSectionRequest**|  | [optional]

### Return type

**StorefrontSectionResponse**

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

<a name="createStorefrontSitePost"></a>
# **createStorefrontSitePost**
> StorefrontSitePostResponse createStorefrontSitePost().createStorefrontSitePostRequest(createStorefrontSitePostRequest).execute();

Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateStorefrontSitePostRequest createStorefrontSitePostRequest = new CreateStorefrontSitePostRequest(); // CreateStorefrontSitePostRequest | 
    try {
      StorefrontSitePostResponse result = apiInstance.createStorefrontSitePost()
            .createStorefrontSitePostRequest(createStorefrontSitePostRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSitePost");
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
 **createStorefrontSitePostRequest** | **CreateStorefrontSitePostRequest**|  | [optional]

### Return type

**StorefrontSitePostResponse**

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

<a name="createStorefrontSitePostPublish"></a>
# **createStorefrontSitePostPublish**
> StorefrontSitePostResponse createStorefrontSitePostPublish(id).execute();

Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      StorefrontSitePostResponse result = apiInstance.createStorefrontSitePostPublish(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSitePostPublish");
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

**StorefrontSitePostResponse**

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

<a name="createStorefrontSitePostUnpublish"></a>
# **createStorefrontSitePostUnpublish**
> StorefrontSitePostResponse createStorefrontSitePostUnpublish(id).execute();

Take a Journal post down (its draft is kept).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      StorefrontSitePostResponse result = apiInstance.createStorefrontSitePostUnpublish(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSitePostUnpublish");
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

**StorefrontSitePostResponse**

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

<a name="createStorefrontSitePreview"></a>
# **createStorefrontSitePreview**
> CreateStorefrontSitePreviewResponse createStorefrontSitePreview().execute();

Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      CreateStorefrontSitePreviewResponse result = apiInstance.createStorefrontSitePreview()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSitePreview");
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

**CreateStorefrontSitePreviewResponse**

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

<a name="createStorefrontSitePublish"></a>
# **createStorefrontSitePublish**
> StorefrontResponse2 createStorefrontSitePublish().execute();

Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      StorefrontResponse2 result = apiInstance.createStorefrontSitePublish()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSitePublish");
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

**StorefrontResponse2**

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

<a name="createStorefrontSiteResolve"></a>
# **createStorefrontSiteResolve**
> CreateStorefrontSiteResolveResponse createStorefrontSiteResolve().execute();

The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      CreateStorefrontSiteResolveResponse result = apiInstance.createStorefrontSiteResolve()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSiteResolve");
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

**CreateStorefrontSiteResolveResponse**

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

<a name="createStorefrontSiteStarter"></a>
# **createStorefrontSiteStarter**
> StorefrontResponse2 createStorefrontSiteStarter().execute();

Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      StorefrontResponse2 result = apiInstance.createStorefrontSiteStarter()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSiteStarter");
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

**StorefrontResponse2**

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

<a name="createStorefrontSiteSuggest"></a>
# **createStorefrontSiteSuggest**
> CreateStorefrontSiteSuggestResponse createStorefrontSiteSuggest().execute();

Auto-build: website sections proposed from your top tags and categories (not saved).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      CreateStorefrontSiteSuggestResponse result = apiInstance.createStorefrontSiteSuggest()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSiteSuggest");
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

**CreateStorefrontSiteSuggestResponse**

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

<a name="createStorefrontSiteVersionRestore"></a>
# **createStorefrontSiteVersionRestore**
> StorefrontResponse3 createStorefrontSiteVersionRestore(id).execute();

Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      StorefrontResponse3 result = apiInstance.createStorefrontSiteVersionRestore(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontSiteVersionRestore");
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

**StorefrontResponse3**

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

<a name="createStorefrontTradeSitePublish"></a>
# **createStorefrontTradeSitePublish**
> StorefrontResponse2 createStorefrontTradeSitePublish().createStorefrontTradeSitePublishRequest(createStorefrontTradeSitePublishRequest).execute();

Publish the trade site draft (a version is kept).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateStorefrontTradeSitePublishRequest createStorefrontTradeSitePublishRequest = new CreateStorefrontTradeSitePublishRequest(); // CreateStorefrontTradeSitePublishRequest | 
    try {
      StorefrontResponse2 result = apiInstance.createStorefrontTradeSitePublish()
            .createStorefrontTradeSitePublishRequest(createStorefrontTradeSitePublishRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontTradeSitePublish");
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
 **createStorefrontTradeSitePublishRequest** | **CreateStorefrontTradeSitePublishRequest**|  | [optional]

### Return type

**StorefrontResponse2**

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

<a name="createStorefrontTradeSiteResolve"></a>
# **createStorefrontTradeSiteResolve**
> CreateStorefrontSiteResolveResponse createStorefrontTradeSiteResolve().createStorefrontTradeSiteResolveRequest(createStorefrontTradeSiteResolveRequest).execute();

The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateStorefrontTradeSiteResolveRequest createStorefrontTradeSiteResolveRequest = new CreateStorefrontTradeSiteResolveRequest(); // CreateStorefrontTradeSiteResolveRequest | 
    try {
      CreateStorefrontSiteResolveResponse result = apiInstance.createStorefrontTradeSiteResolve()
            .createStorefrontTradeSiteResolveRequest(createStorefrontTradeSiteResolveRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontTradeSiteResolve");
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
 **createStorefrontTradeSiteResolveRequest** | **CreateStorefrontTradeSiteResolveRequest**|  | [optional]

### Return type

**CreateStorefrontSiteResolveResponse**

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

<a name="createStorefrontTradeSiteStarter"></a>
# **createStorefrontTradeSiteStarter**
> StorefrontResponse2 createStorefrontTradeSiteStarter().createStorefrontTradeSiteStarterRequest(createStorefrontTradeSiteStarterRequest).execute();

Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateStorefrontTradeSiteStarterRequest createStorefrontTradeSiteStarterRequest = new CreateStorefrontTradeSiteStarterRequest(); // CreateStorefrontTradeSiteStarterRequest | 
    try {
      StorefrontResponse2 result = apiInstance.createStorefrontTradeSiteStarter()
            .createStorefrontTradeSiteStarterRequest(createStorefrontTradeSiteStarterRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontTradeSiteStarter");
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
 **createStorefrontTradeSiteStarterRequest** | **CreateStorefrontTradeSiteStarterRequest**|  | [optional]

### Return type

**StorefrontResponse2**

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

<a name="createStorefrontTradeSiteSuggest"></a>
# **createStorefrontTradeSiteSuggest**
> CreateStorefrontSiteSuggestResponse createStorefrontTradeSiteSuggest().execute();

Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      CreateStorefrontSiteSuggestResponse result = apiInstance.createStorefrontTradeSiteSuggest()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#createStorefrontTradeSiteSuggest");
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

**CreateStorefrontSiteSuggestResponse**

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

<a name="deleteStorefrontHighlight"></a>
# **deleteStorefrontHighlight**
> DeleteStoryResponse deleteStorefrontHighlight(id).execute();

Delete a highlight and its saved stories. The original stories are unaffected.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      DeleteStoryResponse result = apiInstance.deleteStorefrontHighlight(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#deleteStorefrontHighlight");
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

<a name="deleteStorefrontHighlightItem"></a>
# **deleteStorefrontHighlightItem**
> StorefrontHighlightResponse deleteStorefrontHighlightItem(id, itemId).execute();

Remove one saved story from a highlight.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    String itemId = "itemId_example"; // String | 
    try {
      StorefrontHighlightResponse result = apiInstance.deleteStorefrontHighlightItem(id, itemId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#deleteStorefrontHighlightItem");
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
 **itemId** | **String**|  |

### Return type

**StorefrontHighlightResponse**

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

<a name="deleteStorefrontSection"></a>
# **deleteStorefrontSection**
> DeleteLiveClipResponse deleteStorefrontSection(id).execute();

Remove a section. Listings on a removed shelf stay live.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      DeleteLiveClipResponse result = apiInstance.deleteStorefrontSection(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#deleteStorefrontSection");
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

<a name="deleteStorefrontSitePost"></a>
# **deleteStorefrontSitePost**
> DeleteLiveClipResponse deleteStorefrontSitePost(id).execute();

Delete a Journal post.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      DeleteLiveClipResponse result = apiInstance.deleteStorefrontSitePost(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#deleteStorefrontSitePost");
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

<a name="getStorefront"></a>
# **getStorefront**
> GetStorefrontResponse getStorefront().execute();

Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      GetStorefrontResponse result = apiInstance.getStorefront()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefront");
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

**GetStorefrontResponse**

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

<a name="getStorefrontConsignmentConsignor"></a>
# **getStorefrontConsignmentConsignor**
> GetStorefrontConsignmentConsignorResponse getStorefrontConsignmentConsignor(id).execute();

One consignor: their agreements (newest &#x3D; current), items (active, sold, ended, with share and due date) and payouts.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      GetStorefrontConsignmentConsignorResponse result = apiInstance.getStorefrontConsignmentConsignor(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontConsignmentConsignor");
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

**GetStorefrontConsignmentConsignorResponse**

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

<a name="getStorefrontConsignmentConsignorStatement"></a>
# **getStorefrontConsignmentConsignorStatement**
> GetStorefrontConsignmentConsignorStatementResponse getStorefrontConsignmentConsignorStatement(id, month).execute();

A consignor’s statement for &#x60;month&#x60; (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    String month = "month_example"; // String | 
    try {
      GetStorefrontConsignmentConsignorStatementResponse result = apiInstance.getStorefrontConsignmentConsignorStatement(id, month)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontConsignmentConsignorStatement");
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
 **month** | **String**|  |

### Return type

**GetStorefrontConsignmentConsignorStatementResponse**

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

<a name="getStorefrontConsignmentNeedsYou"></a>
# **getStorefrontConsignmentNeedsYou**
> GetStorefrontConsignmentNeedsYouResponse getStorefrontConsignmentNeedsYou().limit(limit).execute();

What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    BigDecimal limit = new BigDecimal(78); // BigDecimal | 
    try {
      GetStorefrontConsignmentNeedsYouResponse result = apiInstance.getStorefrontConsignmentNeedsYou()
            .limit(limit)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontConsignmentNeedsYou");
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

### Return type

**GetStorefrontConsignmentNeedsYouResponse**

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

<a name="getStorefrontConsignmentSetting"></a>
# **getStorefrontConsignmentSetting**
> GetStorefrontConsignmentSettingResponse getStorefrontConsignmentSetting().execute();

Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      GetStorefrontConsignmentSettingResponse result = apiInstance.getStorefrontConsignmentSetting()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontConsignmentSetting");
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

**GetStorefrontConsignmentSettingResponse**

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

<a name="getStorefrontMerch"></a>
# **getStorefrontMerch**
> GetStorefrontMerchResponse getStorefrontMerch().execute();

Your store&#39;s live listings by tag, category, condition and brand, with the price range: what product sources can select.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      GetStorefrontMerchResponse result = apiInstance.getStorefrontMerch()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontMerch");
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

**GetStorefrontMerchResponse**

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

<a name="getStorefrontProfile"></a>
# **getStorefrontProfile**
> GetStorefrontProfileResponse getStorefrontProfile().execute();

Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      GetStorefrontProfileResponse result = apiInstance.getStorefrontProfile()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontProfile");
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

**GetStorefrontProfileResponse**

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

<a name="getStorefrontReviewSummary"></a>
# **getStorefrontReviewSummary**
> GetStorefrontReviewSummaryResponse getStorefrontReviewSummary().execute();

The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      GetStorefrontReviewSummaryResponse result = apiInstance.getStorefrontReviewSummary()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontReviewSummary");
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

**GetStorefrontReviewSummaryResponse**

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

<a name="getStorefrontShipping"></a>
# **getStorefrontShipping**
> GetStorefrontShippingResponse getStorefrontShipping().execute();

Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      GetStorefrontShippingResponse result = apiInstance.getStorefrontShipping()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontShipping");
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

**GetStorefrontShippingResponse**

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

<a name="getStorefrontSite"></a>
# **getStorefrontSite**
> StorefrontResponse3 getStorefrontSite().execute();

Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      StorefrontResponse3 result = apiInstance.getStorefrontSite()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontSite");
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

**StorefrontResponse3**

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

<a name="getStorefrontSitePost"></a>
# **getStorefrontSitePost**
> StorefrontSitePostResponse getStorefrontSitePost(id).execute();

One Journal post: its draft, what is live, status and dates.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      StorefrontSitePostResponse result = apiInstance.getStorefrontSitePost(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontSitePost");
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

**StorefrontSitePostResponse**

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

<a name="getStorefrontTradeSite"></a>
# **getStorefrontTradeSite**
> StorefrontResponse3 getStorefrontTradeSite().execute();

Your store&#39;s trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      StorefrontResponse3 result = apiInstance.getStorefrontTradeSite()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#getStorefrontTradeSite");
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

**StorefrontResponse3**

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

<a name="listStorefrontConsignmentConsignors"></a>
# **listStorefrontConsignmentConsignors**
> ListStorefrontConsignmentConsignorsResponse listStorefrontConsignmentConsignors().q(q).status(status).owed(owed).page(page).pageSize(pageSize).execute();

Your consignors with items, sold and owed (cents). Filters: &#x60;q&#x60; (name, email, phone), &#x60;status&#x60; (active | archived | all), &#x60;owed&#x60; (owed | all), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String q = "q_example"; // String | 
    String status = "active"; // String | 
    String owed = "all"; // String | owed = something is owed to them right now.
    BigDecimal page = new BigDecimal(78); // BigDecimal | 
    BigDecimal pageSize = new BigDecimal(78); // BigDecimal | 
    try {
      ListStorefrontConsignmentConsignorsResponse result = apiInstance.listStorefrontConsignmentConsignors()
            .q(q)
            .status(status)
            .owed(owed)
            .page(page)
            .pageSize(pageSize)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#listStorefrontConsignmentConsignors");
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
 **status** | **String**|  | [optional] [enum: active, all, archived]
 **owed** | **String**| owed &#x3D; something is owed to them right now. | [optional] [enum: all, owed]
 **page** | **BigDecimal**|  | [optional]
 **pageSize** | **BigDecimal**|  | [optional]

### Return type

**ListStorefrontConsignmentConsignorsResponse**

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

<a name="listStorefrontConsignmentIntakes"></a>
# **listStorefrontConsignmentIntakes**
> ListStorefrontConsignmentIntakesResponse listStorefrontConsignmentIntakes().status(status).page(page).pageSize(pageSize).execute();

Lots sent through your public Consign with us page. &#x60;status&#x60; pending (default) | accepted | declined | all, &#x60;page&#x60;, &#x60;pageSize&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String status = "all"; // String | 
    BigDecimal page = new BigDecimal(78); // BigDecimal | 
    BigDecimal pageSize = new BigDecimal(78); // BigDecimal | 
    try {
      ListStorefrontConsignmentIntakesResponse result = apiInstance.listStorefrontConsignmentIntakes()
            .status(status)
            .page(page)
            .pageSize(pageSize)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#listStorefrontConsignmentIntakes");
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
 **status** | **String**|  | [optional] [enum: all, pending, accepted, declined]
 **page** | **BigDecimal**|  | [optional]
 **pageSize** | **BigDecimal**|  | [optional]

### Return type

**ListStorefrontConsignmentIntakesResponse**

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

<a name="listStorefrontHighlights"></a>
# **listStorefrontHighlights**
> ListStorefrontHighlightsResponse listStorefrontHighlights().execute();

Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      ListStorefrontHighlightsResponse result = apiInstance.listStorefrontHighlights()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#listStorefrontHighlights");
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

**ListStorefrontHighlightsResponse**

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

<a name="listStorefrontReviews"></a>
# **listStorefrontReviews**
> ListStorefrontReviewsResponse listStorefrontReviews().q(q).source(source).rating(rating).reply(reply).visibility(visibility).sort(sort).page(page).pageSize(pageSize).execute();

Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: &#x60;q&#x60; (text or item), &#x60;source&#x60; (crossly | ebay | etsy | all), &#x60;rating&#x60; (1-5 | all), &#x60;reply&#x60; (needs | replied | all), &#x60;visibility&#x60; (shown | hidden | featured | all), &#x60;sort&#x60; (newest | oldest | lowest | highest), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String q = "q_example"; // String | 
    String source = "all"; // String | REVIEW_SOURCES, or all.
    String rating = "all"; // String | 
    String reply = "all"; // String | needs = no reply yet; replied = has one.
    String visibility = "all"; // String | shown = on the showcase; hidden = taken off it; featured = pinned.
    String sort = "newest"; // String | 
    BigDecimal page = new BigDecimal(78); // BigDecimal | 
    BigDecimal pageSize = new BigDecimal(78); // BigDecimal | 
    try {
      ListStorefrontReviewsResponse result = apiInstance.listStorefrontReviews()
            .q(q)
            .source(source)
            .rating(rating)
            .reply(reply)
            .visibility(visibility)
            .sort(sort)
            .page(page)
            .pageSize(pageSize)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#listStorefrontReviews");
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
 **source** | **String**| REVIEW_SOURCES, or all. | [optional] [enum: all, ebay, etsy, crossly]
 **rating** | **String**|  | [optional] [enum: all, 1, 2, 3, 4, 5]
 **reply** | **String**| needs &#x3D; no reply yet; replied &#x3D; has one. | [optional] [enum: all, replied, needs]
 **visibility** | **String**| shown &#x3D; on the showcase; hidden &#x3D; taken off it; featured &#x3D; pinned. | [optional] [enum: all, featured, hidden, shown]
 **sort** | **String**|  | [optional] [enum: newest, oldest, lowest, highest]
 **page** | **BigDecimal**|  | [optional]
 **pageSize** | **BigDecimal**|  | [optional]

### Return type

**ListStorefrontReviewsResponse**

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

<a name="listStorefrontSections"></a>
# **listStorefrontSections**
> StorefrontResponse4 listStorefrontSections().execute();

Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      StorefrontResponse4 result = apiInstance.listStorefrontSections()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#listStorefrontSections");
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

**StorefrontResponse4**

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

<a name="listStorefrontSitePosts"></a>
# **listStorefrontSitePosts**
> ListStorefrontSitePostsResponse listStorefrontSitePosts().execute();

Your website&#39;s Journal posts (drafts and published), newest change first.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      ListStorefrontSitePostsResponse result = apiInstance.listStorefrontSitePosts()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#listStorefrontSitePosts");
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

**ListStorefrontSitePostsResponse**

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

<a name="listStorefrontSiteVersions"></a>
# **listStorefrontSiteVersions**
> ListStorefrontSiteVersionsResponse listStorefrontSiteVersions().execute();

Saved versions of the website, newest first (publish, restore and template points; up to 30).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      ListStorefrontSiteVersionsResponse result = apiInstance.listStorefrontSiteVersions()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#listStorefrontSiteVersions");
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

**ListStorefrontSiteVersionsResponse**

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

<a name="listStorefrontStoryArchive"></a>
# **listStorefrontStoryArchive**
> ListStorefrontStoryArchiveResponse listStorefrontStoryArchive().before(before).limit(limit).execute();

Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before &#x3D; meta.nextCursor of the previous page.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String before = "before_example"; // String | 
    BigDecimal limit = new BigDecimal(78); // BigDecimal | 
    try {
      ListStorefrontStoryArchiveResponse result = apiInstance.listStorefrontStoryArchive()
            .before(before)
            .limit(limit)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#listStorefrontStoryArchive");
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
 **before** | **String**|  | [optional]
 **limit** | **BigDecimal**|  | [optional]

### Return type

**ListStorefrontStoryArchiveResponse**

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

<a name="updateStorefront"></a>
# **updateStorefront**
> GetStorefrontResponse updateStorefront().updateStorefrontRequest(updateStorefrontRequest).execute();

Update your storefront design. Omitted fields are unchanged, null clears. published&#x3D;false keeps the design as a draft and buyers see the standard storefront.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    UpdateStorefrontRequest updateStorefrontRequest = new UpdateStorefrontRequest(); // UpdateStorefrontRequest | 
    try {
      GetStorefrontResponse result = apiInstance.updateStorefront()
            .updateStorefrontRequest(updateStorefrontRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefront");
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
 **updateStorefrontRequest** | **UpdateStorefrontRequest**|  | [optional]

### Return type

**GetStorefrontResponse**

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

<a name="updateStorefrontConsignmentConsignor"></a>
# **updateStorefrontConsignmentConsignor**
> CreateStorefrontConsignmentConsignorResponse updateStorefrontConsignmentConsignor(id).updateStorefrontConsignmentConsignorRequest(updateStorefrontConsignmentConsignorRequest).execute();

Change a consignor’s contact, payout method, notes or default split, or archive them (&#x60;archived: true&#x60;).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateStorefrontConsignmentConsignorRequest updateStorefrontConsignmentConsignorRequest = new UpdateStorefrontConsignmentConsignorRequest(); // UpdateStorefrontConsignmentConsignorRequest | 
    try {
      CreateStorefrontConsignmentConsignorResponse result = apiInstance.updateStorefrontConsignmentConsignor(id)
            .updateStorefrontConsignmentConsignorRequest(updateStorefrontConsignmentConsignorRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontConsignmentConsignor");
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
 **updateStorefrontConsignmentConsignorRequest** | **UpdateStorefrontConsignmentConsignorRequest**|  | [optional]

### Return type

**CreateStorefrontConsignmentConsignorResponse**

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

<a name="updateStorefrontConsignmentSetting"></a>
# **updateStorefrontConsignmentSetting**
> GetStorefrontConsignmentSettingResponse updateStorefrontConsignmentSetting().updateStorefrontConsignmentSettingRequest(updateStorefrontConsignmentSettingRequest).execute();

Change the consignment settings: &#x60;accepting&#x60;, &#x60;showOnProfile&#x60;, &#x60;intro&#x60;, &#x60;terms&#x60; { splitBps, minPriceCents, durationDays, unsoldAction }.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    UpdateStorefrontConsignmentSettingRequest updateStorefrontConsignmentSettingRequest = new UpdateStorefrontConsignmentSettingRequest(); // UpdateStorefrontConsignmentSettingRequest | 
    try {
      GetStorefrontConsignmentSettingResponse result = apiInstance.updateStorefrontConsignmentSetting()
            .updateStorefrontConsignmentSettingRequest(updateStorefrontConsignmentSettingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontConsignmentSetting");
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
 **updateStorefrontConsignmentSettingRequest** | **UpdateStorefrontConsignmentSettingRequest**|  | [optional]

### Return type

**GetStorefrontConsignmentSettingResponse**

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

<a name="updateStorefrontHighlight"></a>
# **updateStorefrontHighlight**
> StorefrontHighlightResponse updateStorefrontHighlight(id).updateStorefrontHighlightRequest(updateStorefrontHighlightRequest).execute();

Rename a highlight or change its cover (coverUrl null &#x3D; use the first story).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateStorefrontHighlightRequest updateStorefrontHighlightRequest = new UpdateStorefrontHighlightRequest(); // UpdateStorefrontHighlightRequest | 
    try {
      StorefrontHighlightResponse result = apiInstance.updateStorefrontHighlight(id)
            .updateStorefrontHighlightRequest(updateStorefrontHighlightRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontHighlight");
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
 **updateStorefrontHighlightRequest** | **UpdateStorefrontHighlightRequest**|  | [optional]

### Return type

**StorefrontHighlightResponse**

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

<a name="updateStorefrontHighlightItemOrder"></a>
# **updateStorefrontHighlightItemOrder**
> StorefrontHighlightResponse updateStorefrontHighlightItemOrder(id).createSaleBulkDeleteRequest(createSaleBulkDeleteRequest).execute();

Set the order of a highlight’s saved stories: every item id, first to last.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateSaleBulkDeleteRequest createSaleBulkDeleteRequest = new CreateSaleBulkDeleteRequest(); // CreateSaleBulkDeleteRequest | 
    try {
      StorefrontHighlightResponse result = apiInstance.updateStorefrontHighlightItemOrder(id)
            .createSaleBulkDeleteRequest(createSaleBulkDeleteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontHighlightItemOrder");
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
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  | [optional]

### Return type

**StorefrontHighlightResponse**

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

<a name="updateStorefrontHighlightOrder"></a>
# **updateStorefrontHighlightOrder**
> ListStorefrontHighlightsResponse updateStorefrontHighlightOrder().createSaleBulkDeleteRequest(createSaleBulkDeleteRequest).execute();

Set the highlight order in one call: every highlight id, first to last.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateSaleBulkDeleteRequest createSaleBulkDeleteRequest = new CreateSaleBulkDeleteRequest(); // CreateSaleBulkDeleteRequest | 
    try {
      ListStorefrontHighlightsResponse result = apiInstance.updateStorefrontHighlightOrder()
            .createSaleBulkDeleteRequest(createSaleBulkDeleteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontHighlightOrder");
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
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  | [optional]

### Return type

**ListStorefrontHighlightsResponse**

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

<a name="updateStorefrontProfile"></a>
# **updateStorefrontProfile**
> UpdateStorefrontProfileResponse updateStorefrontProfile().execute();

Replace your shop profile (a complete ShopProfile). Saved straight away.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      UpdateStorefrontProfileResponse result = apiInstance.updateStorefrontProfile()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontProfile");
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

**UpdateStorefrontProfileResponse**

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

<a name="updateStorefrontReview"></a>
# **updateStorefrontReview**
> UpdateStorefrontReviewResponse updateStorefrontReview(id).updateStorefrontReviewRequest(updateStorefrontReviewRequest).execute();

Take a review off your showcase (&#x60;hidden&#x60;) or pin it to its front (&#x60;featured&#x60;). Hiding never removes a review from your public list or your rating.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateStorefrontReviewRequest updateStorefrontReviewRequest = new UpdateStorefrontReviewRequest(); // UpdateStorefrontReviewRequest | 
    try {
      UpdateStorefrontReviewResponse result = apiInstance.updateStorefrontReview(id)
            .updateStorefrontReviewRequest(updateStorefrontReviewRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontReview");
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
 **updateStorefrontReviewRequest** | **UpdateStorefrontReviewRequest**|  | [optional]

### Return type

**UpdateStorefrontReviewResponse**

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

<a name="updateStorefrontSection"></a>
# **updateStorefrontSection**
> StorefrontSectionResponse updateStorefrontSection(id).updateStorefrontSectionRequest(updateStorefrontSectionRequest).execute();

Rename, show/hide, refill (listings shelves) or reconfigure a section.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    UpdateStorefrontSectionRequest updateStorefrontSectionRequest = new UpdateStorefrontSectionRequest(); // UpdateStorefrontSectionRequest | 
    try {
      StorefrontSectionResponse result = apiInstance.updateStorefrontSection(id)
            .updateStorefrontSectionRequest(updateStorefrontSectionRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontSection");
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
 **updateStorefrontSectionRequest** | **UpdateStorefrontSectionRequest**|  | [optional]

### Return type

**StorefrontSectionResponse**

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

<a name="updateStorefrontSectionReorder"></a>
# **updateStorefrontSectionReorder**
> StorefrontResponse4 updateStorefrontSectionReorder(createSaleBulkDeleteRequest).execute();

Set the section order in one atomic call: every section id, top to bottom.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    CreateSaleBulkDeleteRequest createSaleBulkDeleteRequest = new CreateSaleBulkDeleteRequest(); // CreateSaleBulkDeleteRequest | 
    try {
      StorefrontResponse4 result = apiInstance.updateStorefrontSectionReorder(createSaleBulkDeleteRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontSectionReorder");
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
 **createSaleBulkDeleteRequest** | **CreateSaleBulkDeleteRequest**|  |

### Return type

**StorefrontResponse4**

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

<a name="updateStorefrontShipping"></a>
# **updateStorefrontShipping**
> GetStorefrontShippingResponse updateStorefrontShipping(updateStorefrontShippingRequest).execute();

Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    UpdateStorefrontShippingRequest updateStorefrontShippingRequest = new UpdateStorefrontShippingRequest(); // UpdateStorefrontShippingRequest | 
    try {
      GetStorefrontShippingResponse result = apiInstance.updateStorefrontShipping(updateStorefrontShippingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontShipping");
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
 **updateStorefrontShippingRequest** | **UpdateStorefrontShippingRequest**|  |

### Return type

**GetStorefrontShippingResponse**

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

<a name="updateStorefrontSiteDraft"></a>
# **updateStorefrontSiteDraft**
> StorefrontResponse2 updateStorefrontSiteDraft().execute();

Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      StorefrontResponse2 result = apiInstance.updateStorefrontSiteDraft()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontSiteDraft");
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

**StorefrontResponse2**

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

<a name="updateStorefrontSiteEnabled"></a>
# **updateStorefrontSiteEnabled**
> StorefrontResponse3 updateStorefrontSiteEnabled().execute();

Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    try {
      StorefrontResponse3 result = apiInstance.updateStorefrontSiteEnabled()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontSiteEnabled");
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

**StorefrontResponse3**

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

<a name="updateStorefrontSitePost"></a>
# **updateStorefrontSitePost**
> StorefrontSitePostResponse updateStorefrontSitePost(id).createStorefrontSitePostRequest(createStorefrontSitePostRequest).execute();

Save a Journal post&#39;s draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    String id = "id_example"; // String | 
    CreateStorefrontSitePostRequest createStorefrontSitePostRequest = new CreateStorefrontSitePostRequest(); // CreateStorefrontSitePostRequest | 
    try {
      StorefrontSitePostResponse result = apiInstance.updateStorefrontSitePost(id)
            .createStorefrontSitePostRequest(createStorefrontSitePostRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontSitePost");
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
 **createStorefrontSitePostRequest** | **CreateStorefrontSitePostRequest**|  | [optional]

### Return type

**StorefrontSitePostResponse**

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

<a name="updateStorefrontTradeSiteDraft"></a>
# **updateStorefrontTradeSiteDraft**
> StorefrontResponse2 updateStorefrontTradeSiteDraft().updateStorefrontTradeSiteDraftRequest(updateStorefrontTradeSiteDraftRequest).execute();

Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    UpdateStorefrontTradeSiteDraftRequest updateStorefrontTradeSiteDraftRequest = new UpdateStorefrontTradeSiteDraftRequest(); // UpdateStorefrontTradeSiteDraftRequest | 
    try {
      StorefrontResponse2 result = apiInstance.updateStorefrontTradeSiteDraft()
            .updateStorefrontTradeSiteDraftRequest(updateStorefrontTradeSiteDraftRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontTradeSiteDraft");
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
 **updateStorefrontTradeSiteDraftRequest** | **UpdateStorefrontTradeSiteDraftRequest**|  | [optional]

### Return type

**StorefrontResponse2**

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

<a name="updateStorefrontTradeSiteEnabled"></a>
# **updateStorefrontTradeSiteEnabled**
> StorefrontResponse3 updateStorefrontTradeSiteEnabled().enabledRequest(enabledRequest).execute();

Switch the trade site on (needs a publish first) or off.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    EnabledRequest enabledRequest = new EnabledRequest(); // EnabledRequest | 
    try {
      StorefrontResponse3 result = apiInstance.updateStorefrontTradeSiteEnabled()
            .enabledRequest(enabledRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontTradeSiteEnabled");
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
 **enabledRequest** | **EnabledRequest**|  | [optional]

### Return type

**StorefrontResponse3**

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

<a name="updateStorefrontTradeSiteGating"></a>
# **updateStorefrontTradeSiteGating**
> StorefrontResponse3 updateStorefrontTradeSiteGating().updateStorefrontTradeSiteGatingRequest(updateStorefrontTradeSiteGatingRequest).execute();

Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StorefrontApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StorefrontApi apiInstance = new StorefrontApi(defaultClient);
    UpdateStorefrontTradeSiteGatingRequest updateStorefrontTradeSiteGatingRequest = new UpdateStorefrontTradeSiteGatingRequest(); // UpdateStorefrontTradeSiteGatingRequest | 
    try {
      StorefrontResponse3 result = apiInstance.updateStorefrontTradeSiteGating()
            .updateStorefrontTradeSiteGatingRequest(updateStorefrontTradeSiteGatingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StorefrontApi#updateStorefrontTradeSiteGating");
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
 **updateStorefrontTradeSiteGatingRequest** | **UpdateStorefrontTradeSiteGatingRequest**|  | [optional]

### Return type

**StorefrontResponse3**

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

