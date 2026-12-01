# MarketingApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createMarketingCampaign**](MarketingApi.md#createMarketingCampaign) | **POST** /v1/marketing/campaigns | Create a draft campaign: &#x60;{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }&#x60;. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.
[**createMarketingCampaignCancel**](MarketingApi.md#createMarketingCampaignCancel) | **POST** /v1/marketing/campaigns/{id}/cancel | Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).
[**createMarketingCampaignPreview**](MarketingApi.md#createMarketingCampaignPreview) | **POST** /v1/marketing/campaigns/preview | Preview unsaved campaign content (&#x60;{ edits }&#x60;: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.
[**createMarketingCampaignPreviewById**](MarketingApi.md#createMarketingCampaignPreviewById) | **POST** /v1/marketing/campaigns/{id}/preview | Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). &#x60;{ edits? }&#x60; previews unsaved changes.
[**createMarketingCampaignSend**](MarketingApi.md#createMarketingCampaignSend) | **POST** /v1/marketing/campaigns/{id}/send | Send a draft now or schedule it: &#x60;{ scheduledAt? }&#x60; (ISO time, at most 60 days ahead; omitted &#x3D; now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.
[**createMarketingCampaignTest**](MarketingApi.md#createMarketingCampaignTest) | **POST** /v1/marketing/campaigns/{id}/test | Send the campaign to one address (&#x60;{ email }&#x60;), subject marked [Test], from the store’s own sender.
[**createMarketingSegment**](MarketingApi.md#createMarketingSegment) | **POST** /v1/marketing/segments | Create a segment: &#x60;{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }&#x60;. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.
[**createMarketingSegmentMember**](MarketingApi.md#createMarketingSegmentMember) | **POST** /v1/marketing/segments/{id}/members | Add customers to a segment by hand: &#x60;{ handles?: string[], emails?: string[] }&#x60; (≤ 500 each). They are members whatever the conditions say.
[**createMarketingSegmentPreview**](MarketingApi.md#createMarketingSegmentPreview) | **POST** /v1/marketing/segments/preview | Count who a rule set would hold, without saving it: &#x60;{ count, subscribedCount, sample, truncated }&#x60;.
[**createMarketingSubscriber**](MarketingApi.md#createMarketingSubscriber) | **POST** /v1/marketing/subscribers | Add one address to the store’s list: &#x60;{ email, name?, tags?, attested: true }&#x60;. &#x60;attested&#x60; confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.
[**createMarketingSubscriberImport**](MarketingApi.md#createMarketingSubscriberImport) | **POST** /v1/marketing/subscribers/import | Import up to 5,000 addresses: &#x60;{ rows: [{ email, name?, tags? }], tags?, attested: true }&#x60;. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).
[**createMarketingSubscriberUnsubscribe**](MarketingApi.md#createMarketingSubscriberUnsubscribe) | **POST** /v1/marketing/subscribers/{id}/unsubscribe | Take a subscriber off the store’s list. Only the person can join again, from the store’s site.
[**deleteMarketingCampaign**](MarketingApi.md#deleteMarketingCampaign) | **DELETE** /v1/marketing/campaigns/{id} | Delete a draft or canceled campaign. A sent campaign keeps its results.
[**deleteMarketingSegment**](MarketingApi.md#deleteMarketingSegment) | **DELETE** /v1/marketing/segments/{id} | Delete a segment. A discount code kept to it stops applying until another segment is picked.
[**getMarketingCampaign**](MarketingApi.md#getMarketingCampaign) | **GET** /v1/marketing/campaigns/{id} | One campaign: its content, audience, status and counts.
[**getMarketingSegment**](MarketingApi.md#getMarketingSegment) | **GET** /v1/marketing/segments/{id} | One segment.
[**listMarketingCampaignSends**](MarketingApi.md#listMarketingCampaignSends) | **GET** /v1/marketing/campaigns/{id}/sends | The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. &#x60;?status&amp;page&amp;pageSize&#x60; (≤ 200).
[**listMarketingCampaigns**](MarketingApi.md#listMarketingCampaigns) | **GET** /v1/marketing/campaigns | The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: &#x60;q&#x60; (name), &#x60;status&#x60;, &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**listMarketingFlows**](MarketingApi.md#listMarketingFlows) | **GET** /v1/marketing/flows | The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.
[**listMarketingSegments**](MarketingApi.md#listMarketingSegments) | **GET** /v1/marketing/segments | The store’s segments, newest first, each with its rules and last member count.
[**listMarketingSubscribers**](MarketingApi.md#listMarketingSubscribers) | **GET** /v1/marketing/subscribers | The store’s email list, newest first. Filters: &#x60;q&#x60; (email or name), &#x60;source&#x60;, &#x60;status&#x60; (subscribed | unsubscribed | all; default subscribed), &#x60;tag&#x60;, &#x60;sort&#x60; (newest | oldest | email), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**updateMarketingCampaign**](MarketingApi.md#updateMarketingCampaign) | **PUT** /v1/marketing/campaigns/{id} | Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.
[**updateMarketingFlow**](MarketingApi.md#updateMarketingFlow) | **PUT** /v1/marketing/flows/{kind} | Change a flow: &#x60;{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }&#x60;. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.
[**updateMarketingSegment**](MarketingApi.md#updateMarketingSegment) | **PUT** /v1/marketing/segments/{id} | Rename a segment or replace its rules: &#x60;{ name?, rules? }&#x60;. The member count is refreshed.
[**updateMarketingSubscriberTag**](MarketingApi.md#updateMarketingSubscriberTag) | **PUT** /v1/marketing/subscribers/{id}/tags | Replace a subscriber’s tags: &#x60;{ tags: string[] }&#x60; (≤ 20).


<a name="createMarketingCampaign"></a>
# **createMarketingCampaign**
> MarketingCampaignResponse createMarketingCampaign().execute();

Create a draft campaign: &#x60;{ name, subject?, preheader?, blocks?, audience?: { kind: subscribers } | { kind: segment, segmentId }, footerAddress?, credentialId? }&#x60;. Blocks: hero, text, listings (picks, newest or a saved listings view), discount (a code), live (a show), drop, button. Nothing is sent until …/send.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      MarketingCampaignResponse result = apiInstance.createMarketingCampaign()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingCampaign");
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

**MarketingCampaignResponse**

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

<a name="createMarketingCampaignCancel"></a>
# **createMarketingCampaignCancel**
> MarketingCampaignResponse createMarketingCampaignCancel(id).execute();

Unschedule a scheduled campaign (it goes back to draft) or stop one that is sending (what went stays sent).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingCampaignResponse result = apiInstance.createMarketingCampaignCancel(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingCampaignCancel");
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

**MarketingCampaignResponse**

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

<a name="createMarketingCampaignPreview"></a>
# **createMarketingCampaignPreview**
> CreateMarketingCampaignPreviewResponse createMarketingCampaignPreview().createMarketingCampaignPreviewRequest(createMarketingCampaignPreviewRequest).execute();

Preview unsaved campaign content (&#x60;{ edits }&#x60;: any create fields): who would get it and the rendered email, plus blocks that do not resolve. Nothing is saved.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    CreateMarketingCampaignPreviewRequest createMarketingCampaignPreviewRequest = new CreateMarketingCampaignPreviewRequest(); // CreateMarketingCampaignPreviewRequest | 
    try {
      CreateMarketingCampaignPreviewResponse result = apiInstance.createMarketingCampaignPreview()
            .createMarketingCampaignPreviewRequest(createMarketingCampaignPreviewRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingCampaignPreview");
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
 **createMarketingCampaignPreviewRequest** | **CreateMarketingCampaignPreviewRequest**|  | [optional]

### Return type

**CreateMarketingCampaignPreviewResponse**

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

<a name="createMarketingCampaignPreviewById"></a>
# **createMarketingCampaignPreviewById**
> CreateMarketingCampaignPreviewResponse createMarketingCampaignPreviewById(id).createMarketingCampaignPreviewRequest(createMarketingCampaignPreviewRequest).execute();

Who would get it (eligible, skipped) and the email rendered for one sample address, plus any block that does not resolve (a code that ended, a show that is over). &#x60;{ edits? }&#x60; previews unsaved changes.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    CreateMarketingCampaignPreviewRequest createMarketingCampaignPreviewRequest = new CreateMarketingCampaignPreviewRequest(); // CreateMarketingCampaignPreviewRequest | 
    try {
      CreateMarketingCampaignPreviewResponse result = apiInstance.createMarketingCampaignPreviewById(id)
            .createMarketingCampaignPreviewRequest(createMarketingCampaignPreviewRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingCampaignPreviewById");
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
 **createMarketingCampaignPreviewRequest** | **CreateMarketingCampaignPreviewRequest**|  | [optional]

### Return type

**CreateMarketingCampaignPreviewResponse**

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

<a name="createMarketingCampaignSend"></a>
# **createMarketingCampaignSend**
> MarketingCampaignResponse createMarketingCampaignSend(id).execute();

Send a draft now or schedule it: &#x60;{ scheduledAt? }&#x60; (ISO time, at most 60 days ahead; omitted &#x3D; now). It emails real people from the store’s own sender: agents stage it as the campaigns_send agent change for a person to approve.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingCampaignResponse result = apiInstance.createMarketingCampaignSend(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingCampaignSend");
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

**MarketingCampaignResponse**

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

<a name="createMarketingCampaignTest"></a>
# **createMarketingCampaignTest**
> CreateMarketingCampaignTestResponse createMarketingCampaignTest(id).execute();

Send the campaign to one address (&#x60;{ email }&#x60;), subject marked [Test], from the store’s own sender.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      CreateMarketingCampaignTestResponse result = apiInstance.createMarketingCampaignTest(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingCampaignTest");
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

**CreateMarketingCampaignTestResponse**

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

<a name="createMarketingSegment"></a>
# **createMarketingSegment**
> MarketingSegmentResponse createMarketingSegment().execute();

Create a segment: &#x60;{ name, rules: { match: all|any, conditions: [{ field, op, value }], includeHandles?, includeEmails? } }&#x60;. Fields: orders_count, total_spent_cents, last_order_days, loyalty_tier, watched_not_bought, bought_category, bought_brand, subscriber_source, subscribed, subscriber_tag, store_credit_cents, rental_customer, wholesale_buyer.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      MarketingSegmentResponse result = apiInstance.createMarketingSegment()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingSegment");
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

**MarketingSegmentResponse**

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

<a name="createMarketingSegmentMember"></a>
# **createMarketingSegmentMember**
> MarketingSegmentResponse createMarketingSegmentMember(id).execute();

Add customers to a segment by hand: &#x60;{ handles?: string[], emails?: string[] }&#x60; (≤ 500 each). They are members whatever the conditions say.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingSegmentResponse result = apiInstance.createMarketingSegmentMember(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingSegmentMember");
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

**MarketingSegmentResponse**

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

<a name="createMarketingSegmentPreview"></a>
# **createMarketingSegmentPreview**
> CreateMarketingSegmentPreviewResponse createMarketingSegmentPreview().execute();

Count who a rule set would hold, without saving it: &#x60;{ count, subscribedCount, sample, truncated }&#x60;.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      CreateMarketingSegmentPreviewResponse result = apiInstance.createMarketingSegmentPreview()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingSegmentPreview");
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

**CreateMarketingSegmentPreviewResponse**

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

<a name="createMarketingSubscriber"></a>
# **createMarketingSubscriber**
> MarketingSubscriberResponse createMarketingSubscriber().execute();

Add one address to the store’s list: &#x60;{ email, name?, tags?, attested: true }&#x60;. &#x60;attested&#x60; confirms the person agreed to get the store’s emails. Someone who unsubscribed cannot be re-added.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      MarketingSubscriberResponse result = apiInstance.createMarketingSubscriber()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingSubscriber");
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

**MarketingSubscriberResponse**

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

<a name="createMarketingSubscriberImport"></a>
# **createMarketingSubscriberImport**
> CreateMarketingSubscriberImportResponse createMarketingSubscriberImport().execute();

Import up to 5,000 addresses: &#x60;{ rows: [{ email, name?, tags? }], tags?, attested: true }&#x60;. Answers how many were added and updated, and each skipped row (invalid, duplicate, or a person who unsubscribed).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      CreateMarketingSubscriberImportResponse result = apiInstance.createMarketingSubscriberImport()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingSubscriberImport");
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

**CreateMarketingSubscriberImportResponse**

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

<a name="createMarketingSubscriberUnsubscribe"></a>
# **createMarketingSubscriberUnsubscribe**
> MarketingSubscriberResponse createMarketingSubscriberUnsubscribe(id).execute();

Take a subscriber off the store’s list. Only the person can join again, from the store’s site.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingSubscriberResponse result = apiInstance.createMarketingSubscriberUnsubscribe(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#createMarketingSubscriberUnsubscribe");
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

**MarketingSubscriberResponse**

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

<a name="deleteMarketingCampaign"></a>
# **deleteMarketingCampaign**
> deleteMarketingCampaign(id).execute();

Delete a draft or canceled campaign. A sent campaign keeps its results.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      apiInstance.deleteMarketingCampaign(id)
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#deleteMarketingCampaign");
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

null (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content — the request succeeded and there is no body. |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="deleteMarketingSegment"></a>
# **deleteMarketingSegment**
> deleteMarketingSegment(id).execute();

Delete a segment. A discount code kept to it stops applying until another segment is picked.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      apiInstance.deleteMarketingSegment(id)
            .execute();
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#deleteMarketingSegment");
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

null (empty response body)

### Authorization

[PersonalAccessToken](../README.md#PersonalAccessToken)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content — the request succeeded and there is no body. |  -  |
**400** | Error |  -  |
**401** | Error |  -  |
**403** | Error |  -  |
**404** | Error |  -  |
**429** | Error |  -  |
**500** | Error |  -  |

<a name="getMarketingCampaign"></a>
# **getMarketingCampaign**
> MarketingCampaignResponse getMarketingCampaign(id).execute();

One campaign: its content, audience, status and counts.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingCampaignResponse result = apiInstance.getMarketingCampaign(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#getMarketingCampaign");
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

**MarketingCampaignResponse**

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

<a name="getMarketingSegment"></a>
# **getMarketingSegment**
> MarketingSegmentResponse getMarketingSegment(id).execute();

One segment.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingSegmentResponse result = apiInstance.getMarketingSegment(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#getMarketingSegment");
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

**MarketingSegmentResponse**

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

<a name="listMarketingCampaignSends"></a>
# **listMarketingCampaignSends**
> ListMarketingCampaignSendsResponse listMarketingCampaignSends(id).execute();

The per-recipient log: each address with its status (queued, sent, skipped and why, failed) and when it was opened and clicked. &#x60;?status&amp;page&amp;pageSize&#x60; (≤ 200).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      ListMarketingCampaignSendsResponse result = apiInstance.listMarketingCampaignSends(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#listMarketingCampaignSends");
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

**ListMarketingCampaignSendsResponse**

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

<a name="listMarketingCampaigns"></a>
# **listMarketingCampaigns**
> ListMarketingCampaignsResponse listMarketingCampaigns().execute();

The store’s email campaigns, newest first, each with its status and counts (sent, opened, clicked, unsubscribed). Filters: &#x60;q&#x60; (name), &#x60;status&#x60;, &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      ListMarketingCampaignsResponse result = apiInstance.listMarketingCampaigns()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#listMarketingCampaigns");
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

**ListMarketingCampaignsResponse**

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

<a name="listMarketingFlows"></a>
# **listMarketingFlows**
> ListMarketingFlowsResponse listMarketingFlows().execute();

The store’s five prebuilt email flows (abandoned cart, browse abandonment, win-back, back in stock, post-purchase): on or off, delay, auto-code, subject and intro.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      ListMarketingFlowsResponse result = apiInstance.listMarketingFlows()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#listMarketingFlows");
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

**ListMarketingFlowsResponse**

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

<a name="listMarketingSegments"></a>
# **listMarketingSegments**
> ListMarketingSegmentsResponse listMarketingSegments().execute();

The store’s segments, newest first, each with its rules and last member count.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      ListMarketingSegmentsResponse result = apiInstance.listMarketingSegments()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#listMarketingSegments");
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

**ListMarketingSegmentsResponse**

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

<a name="listMarketingSubscribers"></a>
# **listMarketingSubscribers**
> ListMarketingSubscribersResponse listMarketingSubscribers().execute();

The store’s email list, newest first. Filters: &#x60;q&#x60; (email or name), &#x60;source&#x60;, &#x60;status&#x60; (subscribed | unsubscribed | all; default subscribed), &#x60;tag&#x60;, &#x60;sort&#x60; (newest | oldest | email), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    try {
      ListMarketingSubscribersResponse result = apiInstance.listMarketingSubscribers()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#listMarketingSubscribers");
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

**ListMarketingSubscribersResponse**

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

<a name="updateMarketingCampaign"></a>
# **updateMarketingCampaign**
> MarketingCampaignResponse updateMarketingCampaign(id).execute();

Change a draft campaign (any field of create). A scheduled campaign must be unscheduled (…/cancel) first.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingCampaignResponse result = apiInstance.updateMarketingCampaign(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#updateMarketingCampaign");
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

**MarketingCampaignResponse**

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

<a name="updateMarketingFlow"></a>
# **updateMarketingFlow**
> UpdateMarketingFlowResponse updateMarketingFlow(kind).execute();

Change a flow: &#x60;{ enabled?, delay?, autoCode?: { enabled, percentOff }, subject?, intro?, footerAddress? }&#x60;. Delay is in the flow’s unit (hours, or days for win-back and post-purchase). Switching on needs a postal address and an email sender for the store.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    String kind = "abandoned_cart"; // String | 
    try {
      UpdateMarketingFlowResponse result = apiInstance.updateMarketingFlow(kind)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#updateMarketingFlow");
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
 **kind** | **String**|  | [enum: abandoned_cart, browse_abandon, win_back, back_in_stock, post_purchase]

### Return type

**UpdateMarketingFlowResponse**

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

<a name="updateMarketingSegment"></a>
# **updateMarketingSegment**
> MarketingSegmentResponse updateMarketingSegment(id).execute();

Rename a segment or replace its rules: &#x60;{ name?, rules? }&#x60;. The member count is refreshed.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingSegmentResponse result = apiInstance.updateMarketingSegment(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#updateMarketingSegment");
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

**MarketingSegmentResponse**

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

<a name="updateMarketingSubscriberTag"></a>
# **updateMarketingSubscriberTag**
> MarketingSubscriberResponse updateMarketingSubscriberTag(id).execute();

Replace a subscriber’s tags: &#x60;{ tags: string[] }&#x60; (≤ 20).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.MarketingApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    MarketingApi apiInstance = new MarketingApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      MarketingSubscriberResponse result = apiInstance.updateMarketingSubscriberTag(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling MarketingApi#updateMarketingSubscriberTag");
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

**MarketingSubscriberResponse**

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

