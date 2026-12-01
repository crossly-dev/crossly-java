# AnalyticsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAnalyticExperiment**](AnalyticsApi.md#createAnalyticExperiment) | **POST** /v1/analytics/experiments | Start a listing experiment. split: 2-4 live platform listings observed over the same window; sequential: one platform listing, before vs after changeAt (optionally applying a new price).
[**createAnalyticExperimentDeclare**](AnalyticsApi.md#createAnalyticExperimentDeclare) | **POST** /v1/analytics/experiments/{id}/declare | Record the outcome: a winning arm, no difference, or inconclusive. Concludes the experiment.
[**createAnalyticExperimentStop**](AnalyticsApi.md#createAnalyticExperimentStop) | **POST** /v1/analytics/experiments/{id}/stop | Stop an experiment: no more data is counted after now.
[**createAnalyticGoal**](AnalyticsApi.md#createAnalyticGoal) | **POST** /v1/analytics/goals | Set a goal: metric (profit, revenue, units_sold, listings_created, sell_through), period (week, month, quarter, year) and targetValue in the metric unit (integer cents, a count, or a fraction 0-1 for sell_through).
[**deleteAnalyticExperiment**](AnalyticsApi.md#deleteAnalyticExperiment) | **DELETE** /v1/analytics/experiments/{id} | Delete an experiment. The listings are untouched.
[**deleteAnalyticGoal**](AnalyticsApi.md#deleteAnalyticGoal) | **DELETE** /v1/analytics/goals/{id} | Delete a goal.
[**getAnalyticAutomation**](AnalyticsApi.md#getAnalyticAutomation) | **GET** /v1/analytics/automation | Automation impact: runs, touches, attributed orders and net profit, offers accepted and cost per workflow.
[**getAnalyticAutomationByWorkflowId**](AnalyticsApi.md#getAnalyticAutomationByWorkflowId) | **GET** /v1/analytics/automation/{workflowId} | One workflow&#39;s automation impact with a daily series.
[**getAnalyticBenchmark**](AnalyticsApi.md#getAnalyticBenchmark) | **GET** /v1/analytics/benchmarks | How your sell-through (90 days), days to sell, take rate and average offer discount compare with similar sellers (same marketplace, top-level category and size band): your value, the cohort p25 / p50 / p75 and the share of the cohort you beat, overall, per marketplace and per category. A cohort under 20 sellers is hidden. Empty with sharing false when you opted out.
[**getAnalyticBenchmarkSharing**](AnalyticsApi.md#getAnalyticBenchmarkSharing) | **GET** /v1/analytics/benchmarks/sharing | Whether your numbers are shared, anonymously, in seller benchmarks (default on).
[**getAnalyticBookkeeping**](AnalyticsApi.md#getAnalyticBookkeeping) | **GET** /v1/analytics/bookkeeping | Monthly P&amp;L + per-platform breakdown for a calendar year.
[**getAnalyticByPlatform**](AnalyticsApi.md#getAnalyticByPlatform) | **GET** /v1/analytics/by-platform | Sales, net sales, fees and net profit by platform for the last N days.
[**getAnalyticCompare**](AnalyticsApi.md#getAnalyticCompare) | **GET** /v1/analytics/compare | Compare 2-4 of your listings: columns of price, quality, channels, views, favorites, offers and outcome, engagement curves, the fields that differ, and observational tests of favorite rate, view-to-offer rate and views per day.
[**getAnalyticDashboard**](AnalyticsApi.md#getAnalyticDashboard) | **GET** /v1/analytics/dashboard | Composite dashboard: KPIs + breakdowns + recent activity.
[**getAnalyticExperiment**](AnalyticsApi.md#getAnalyticExperiment) | **GET** /v1/analytics/experiments | Your listing A/B experiments, newest first, with status, days running and the current verdict.
[**getAnalyticExperimentById**](AnalyticsApi.md#getAnalyticExperimentById) | **GET** /v1/analytics/experiments/{id} | One experiment: arms with their windows, exposure and rates, the primary-metric test per arm against A, guardrail tests, the daily series and what to do next.
[**getAnalyticGoal**](AnalyticsApi.md#getAnalyticGoal) | **GET** /v1/analytics/goals | Your store&#39;s goals: a target for net profit, net sales, units sold, listings or sell-through per week, month, quarter or year.
[**getAnalyticGoalProgress**](AnalyticsApi.md#getAnalyticGoalProgress) | **GET** /v1/analytics/goals/progress | Each active goal this period: actual to date, where you should be by now (straight line and by your usual day-of-week pattern), the projection and ahead / on_pace / behind / achieved.
[**getAnalyticInventory**](AnalyticsApi.md#getAnalyticInventory) | **GET** /v1/analytics/inventory | Unsold stock: aging buckets with cost, listed value and market value, the 20 listings most in need of attention, shelf value over time, cohort sell-through at the chosen maturity, listed vs sold velocity and data health.
[**getAnalyticItem**](AnalyticsApi.md#getAnalyticItem) | **GET** /v1/analytics/items | Per-item P&amp;L for sold inventory.
[**getAnalyticItemByListingId**](AnalyticsApi.md#getAnalyticItemByListingId) | **GET** /v1/analytics/items/{listingId} | One listing in depth: channels with views, favorites and offers, the merged timeline, engagement series, price history, comps, money waterfall, days on market, offers, messages, experiments and suggestions.
[**getAnalyticMarketplace**](AnalyticsApi.md#getAnalyticMarketplace) | **GET** /v1/analytics/marketplaces | Every marketplace side by side: net sales and profit, units, ASP, take rate, margin, shipping subsidy, days to sell, sell-through, cancel and return rates, offers and engagement; with vs&#x3D;2-3 platforms, a head-to-head over listings live on all of them.
[**getAnalyticMarketplaceByPlatform**](AnalyticsApi.md#getAnalyticMarketplaceByPlatform) | **GET** /v1/analytics/marketplaces/{platform} | One marketplace in depth: its row, the money series, fee breakdown, days-to-sell and price-realization histograms, categories, top items, at-risk listings, a day-by-hour sales heatmap and offer stats.
[**getAnalyticOffer**](AnalyticsApi.md#getAnalyticOffer) | **GET** /v1/analytics/offers | Offers analytics: offers received and sent, accept rate, average offer vs ask, conversion to a sale, sales and net profit from offers and the discount given, with a series, a split by marketplace, by who answered (you, a workflow, a rule, a detected-event policy, the marketplace) and by discount band, and the band that earns the most per offer.
[**getAnalyticOverview**](AnalyticsApi.md#getAnalyticOverview) | **GET** /v1/analytics/overview | KPIs with deltas (net sales, net profit, units, ASP, margin, sell-through, median days to sell, active listings, take rate), the trend series, by-marketplace split, top categories, brands and items, sell-through cohort, data health and insights.
[**getAnalyticPerformance**](AnalyticsApi.md#getAnalyticPerformance) | **GET** /v1/analytics/performance | Per-listing performance: channels, views, favorites, offers and conversations in the period, units sold, net sales and profit, margin, days to sell and a 0-100 health score, paged and sortable.
[**getAnalyticProgram**](AnalyticsApi.md#getAnalyticProgram) | **GET** /v1/analytics/programs/{program} | One program&#39;s report over a date range (default the last 30 days, at most 366): KPIs, a daily trend and a breakdown table. Money in integer cents.
[**getAnalyticSegment**](AnalyticsApi.md#getAnalyticSegment) | **GET** /v1/analytics/segments | Niches along one dimension: listed and active counts, units sold, cohort sell-through, median days to sell, net sales and profit, margin, ROI, ASP and discount from ask; rows under minN are flagged lowSample.
[**getAnalyticSegmentByKey**](AnalyticsApi.md#getAnalyticSegmentByKey) | **GET** /v1/analytics/segments/{dim}/{key} | One niche in depth: its row, series, by-marketplace split, days-to-sell histogram, price bands, top items and the 10 oldest unsold listings in it.
[**getAnalyticSummary**](AnalyticsApi.md#getAnalyticSummary) | **GET** /v1/analytics/summary | Headline KPIs for the last N days (the same numbers as the analytics overview).
[**getAnalyticTimesery**](AnalyticsApi.md#getAnalyticTimesery) | **GET** /v1/analytics/timeseries | Sales and net sales over the last N days, zero-filled, one row per calendar day.
[**getAnalyticToday**](AnalyticsApi.md#getAnalyticToday) | **GET** /v1/analytics/today | Today&#39;s checklist + 14-day activity streak.
[**listInsightByPlatform**](AnalyticsApi.md#listInsightByPlatform) | **GET** /v1/insights/by-platform | Platform velocity + margin insight (90-day window): units, net sales, median days to sell, ASP and net after the real marketplace fees.
[**updateAnalyticBenchmarkSharing**](AnalyticsApi.md#updateAnalyticBenchmarkSharing) | **PUT** /v1/analytics/benchmarks/sharing | Turn sharing your numbers in the anonymous seller benchmarks on or off. Off: your numbers leave every cohort and you see no benchmarks.
[**updateAnalyticExperiment**](AnalyticsApi.md#updateAnalyticExperiment) | **PATCH** /v1/analytics/experiments/{id} | Rename an experiment or change its hypothesis, notes or planned end.
[**updateAnalyticGoal**](AnalyticsApi.md#updateAnalyticGoal) | **PATCH** /v1/analytics/goals/{id} | Change a goal’s target or start date, pause it (active false) or resume it.


<a name="createAnalyticExperiment"></a>
# **createAnalyticExperiment**
> AnalyticExperimentResponse createAnalyticExperiment(createAnalyticExperimentRequest).execute();

Start a listing experiment. split: 2-4 live platform listings observed over the same window; sequential: one platform listing, before vs after changeAt (optionally applying a new price).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    CreateAnalyticExperimentRequest createAnalyticExperimentRequest = new CreateAnalyticExperimentRequest(); // CreateAnalyticExperimentRequest | 
    try {
      AnalyticExperimentResponse result = apiInstance.createAnalyticExperiment(createAnalyticExperimentRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#createAnalyticExperiment");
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
 **createAnalyticExperimentRequest** | **CreateAnalyticExperimentRequest**|  |

### Return type

**AnalyticExperimentResponse**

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

<a name="createAnalyticExperimentDeclare"></a>
# **createAnalyticExperimentDeclare**
> AnalyticExperimentResponse createAnalyticExperimentDeclare(id, createAnalyticExperimentDeclareRequest).execute();

Record the outcome: a winning arm, no difference, or inconclusive. Concludes the experiment.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String id = "id_example"; // String | The experiment id (a uuid; any other id is a 404).
    CreateAnalyticExperimentDeclareRequest createAnalyticExperimentDeclareRequest = new CreateAnalyticExperimentDeclareRequest(); // CreateAnalyticExperimentDeclareRequest | 
    try {
      AnalyticExperimentResponse result = apiInstance.createAnalyticExperimentDeclare(id, createAnalyticExperimentDeclareRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#createAnalyticExperimentDeclare");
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
 **id** | **String**| The experiment id (a uuid; any other id is a 404). |
 **createAnalyticExperimentDeclareRequest** | **CreateAnalyticExperimentDeclareRequest**|  |

### Return type

**AnalyticExperimentResponse**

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

<a name="createAnalyticExperimentStop"></a>
# **createAnalyticExperimentStop**
> AnalyticExperimentResponse createAnalyticExperimentStop(id).execute();

Stop an experiment: no more data is counted after now.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String id = "id_example"; // String | The experiment id (a uuid; any other id is a 404).
    try {
      AnalyticExperimentResponse result = apiInstance.createAnalyticExperimentStop(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#createAnalyticExperimentStop");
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
 **id** | **String**| The experiment id (a uuid; any other id is a 404). |

### Return type

**AnalyticExperimentResponse**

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

<a name="createAnalyticGoal"></a>
# **createAnalyticGoal**
> CreateAnalyticGoalResponse createAnalyticGoal().execute();

Set a goal: metric (profit, revenue, units_sold, listings_created, sell_through), period (week, month, quarter, year) and targetValue in the metric unit (integer cents, a count, or a fraction 0-1 for sell_through).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    try {
      CreateAnalyticGoalResponse result = apiInstance.createAnalyticGoal()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#createAnalyticGoal");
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

**CreateAnalyticGoalResponse**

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

<a name="deleteAnalyticExperiment"></a>
# **deleteAnalyticExperiment**
> DeleteStoryResponse deleteAnalyticExperiment(id).execute();

Delete an experiment. The listings are untouched.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String id = "id_example"; // String | The experiment id (a uuid; any other id is a 404).
    try {
      DeleteStoryResponse result = apiInstance.deleteAnalyticExperiment(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#deleteAnalyticExperiment");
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
 **id** | **String**| The experiment id (a uuid; any other id is a 404). |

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

<a name="deleteAnalyticGoal"></a>
# **deleteAnalyticGoal**
> DeleteStoryResponse deleteAnalyticGoal(id).execute();

Delete a goal.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String id = "id_example"; // String | The goal id (a uuid; any other id is a 404).
    try {
      DeleteStoryResponse result = apiInstance.deleteAnalyticGoal(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#deleteAnalyticGoal");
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
 **id** | **String**| The goal id (a uuid; any other id is a 404). |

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

<a name="getAnalyticAutomation"></a>
# **getAnalyticAutomation**
> GetAnalyticAutomationResponse getAnalyticAutomation().execute();

Automation impact: runs, touches, attributed orders and net profit, offers accepted and cost per workflow.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    try {
      GetAnalyticAutomationResponse result = apiInstance.getAnalyticAutomation()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticAutomation");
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

**GetAnalyticAutomationResponse**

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

<a name="getAnalyticAutomationByWorkflowId"></a>
# **getAnalyticAutomationByWorkflowId**
> GetAnalyticAutomationByWorkflowIdResponse getAnalyticAutomationByWorkflowId(workflowId).execute();

One workflow&#39;s automation impact with a daily series.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String workflowId = "workflowId_example"; // String | 
    try {
      GetAnalyticAutomationByWorkflowIdResponse result = apiInstance.getAnalyticAutomationByWorkflowId(workflowId)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticAutomationByWorkflowId");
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
 **workflowId** | **String**|  |

### Return type

**GetAnalyticAutomationByWorkflowIdResponse**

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

<a name="getAnalyticBenchmark"></a>
# **getAnalyticBenchmark**
> GetAnalyticBenchmarkResponse getAnalyticBenchmark().execute();

How your sell-through (90 days), days to sell, take rate and average offer discount compare with similar sellers (same marketplace, top-level category and size band): your value, the cohort p25 / p50 / p75 and the share of the cohort you beat, overall, per marketplace and per category. A cohort under 20 sellers is hidden. Empty with sharing false when you opted out.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    try {
      GetAnalyticBenchmarkResponse result = apiInstance.getAnalyticBenchmark()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticBenchmark");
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

**GetAnalyticBenchmarkResponse**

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

<a name="getAnalyticBenchmarkSharing"></a>
# **getAnalyticBenchmarkSharing**
> GetAnalyticBenchmarkSharingResponse getAnalyticBenchmarkSharing().execute();

Whether your numbers are shared, anonymously, in seller benchmarks (default on).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    try {
      GetAnalyticBenchmarkSharingResponse result = apiInstance.getAnalyticBenchmarkSharing()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticBenchmarkSharing");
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

**GetAnalyticBenchmarkSharingResponse**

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

<a name="getAnalyticBookkeeping"></a>
# **getAnalyticBookkeeping**
> GetAnalyticBookkeepingResponse getAnalyticBookkeeping().year(year).execute();

Monthly P&amp;L + per-platform breakdown for a calendar year.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    BigDecimal year = new BigDecimal(78); // BigDecimal | 
    try {
      GetAnalyticBookkeepingResponse result = apiInstance.getAnalyticBookkeeping()
            .year(year)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticBookkeeping");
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
 **year** | **BigDecimal**|  | [optional]

### Return type

**GetAnalyticBookkeepingResponse**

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

<a name="getAnalyticByPlatform"></a>
# **getAnalyticByPlatform**
> GetAnalyticByPlatformResponse getAnalyticByPlatform().days(days).tz(tz).execute();

Sales, net sales, fees and net profit by platform for the last N days.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    Integer days = 30; // Integer | Calendar days back, today included. Larger values are clamped to 365.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC.
    try {
      GetAnalyticByPlatformResponse result = apiInstance.getAnalyticByPlatform()
            .days(days)
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticByPlatform");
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
 **days** | **Integer**| Calendar days back, today included. Larger values are clamped to 365. | [optional] [default to 30]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**GetAnalyticByPlatformResponse**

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

<a name="getAnalyticCompare"></a>
# **getAnalyticCompare**
> GetAnalyticCompareResponse getAnalyticCompare(ids).align(align).platform(platform).tz(tz).execute();

Compare 2-4 of your listings: columns of price, quality, channels, views, favorites, offers and outcome, engagement curves, the fields that differ, and observational tests of favorite rate, view-to-offer rate and views per day.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String ids = "ids_example"; // String | Comma-separated listing ids, 2 to 4. The first is arm A.
    String align = "age"; // String | age = x is days since first listed (default); calendar = x is the date.
    String platform = "platform_example"; // String | Restrict engagement to one channel (platform id).
    String tz = "tz_example"; // String | IANA time zone. Default UTC.
    try {
      GetAnalyticCompareResponse result = apiInstance.getAnalyticCompare(ids)
            .align(align)
            .platform(platform)
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticCompare");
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
 **ids** | **String**| Comma-separated listing ids, 2 to 4. The first is arm A. |
 **align** | **String**| age &#x3D; x is days since first listed (default); calendar &#x3D; x is the date. | [optional] [enum: age, calendar]
 **platform** | **String**| Restrict engagement to one channel (platform id). | [optional]
 **tz** | **String**| IANA time zone. Default UTC. | [optional]

### Return type

**GetAnalyticCompareResponse**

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

<a name="getAnalyticDashboard"></a>
# **getAnalyticDashboard**
> GetAnalyticDashboardResponse getAnalyticDashboard().range(range).startDate(startDate).endDate(endDate).labels(labels).tz(tz).execute();

Composite dashboard: KPIs + breakdowns + recent activity.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String range = "custom"; // String | 
    String startDate = "startDate_example"; // String | 
    String endDate = "endDate_example"; // String | 
    String labels = "labels_example"; // String | 
    String tz = "tz_example"; // String | 
    try {
      GetAnalyticDashboardResponse result = apiInstance.getAnalyticDashboard()
            .range(range)
            .startDate(startDate)
            .endDate(endDate)
            .labels(labels)
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticDashboard");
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
 **range** | **String**|  | [optional] [enum: custom, 7d, 30d, 90d, 1y]
 **startDate** | **String**|  | [optional]
 **endDate** | **String**|  | [optional]
 **labels** | **String**|  | [optional]
 **tz** | **String**|  | [optional]

### Return type

**GetAnalyticDashboardResponse**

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

<a name="getAnalyticExperiment"></a>
# **getAnalyticExperiment**
> GetAnalyticExperimentResponse getAnalyticExperiment().status(status).page(page).size(size).execute();

Your listing A/B experiments, newest first, with status, days running and the current verdict.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String status = "all"; // String | Default all.
    Integer page = 56; // Integer | 1-indexed page. Default 1.
    Integer size = 56; // Integer | Rows per page. Default 20.
    try {
      GetAnalyticExperimentResponse result = apiInstance.getAnalyticExperiment()
            .status(status)
            .page(page)
            .size(size)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticExperiment");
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
 **status** | **String**| Default all. | [optional] [enum: all, running, concluded, draft]
 **page** | **Integer**| 1-indexed page. Default 1. | [optional]
 **size** | **Integer**| Rows per page. Default 20. | [optional]

### Return type

**GetAnalyticExperimentResponse**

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

<a name="getAnalyticExperimentById"></a>
# **getAnalyticExperimentById**
> GetAnalyticExperimentByIdResponse getAnalyticExperimentById(id).execute();

One experiment: arms with their windows, exposure and rates, the primary-metric test per arm against A, guardrail tests, the daily series and what to do next.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String id = "id_example"; // String | The experiment id (a uuid).
    try {
      GetAnalyticExperimentByIdResponse result = apiInstance.getAnalyticExperimentById(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticExperimentById");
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
 **id** | **String**| The experiment id (a uuid). |

### Return type

**GetAnalyticExperimentByIdResponse**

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

<a name="getAnalyticGoal"></a>
# **getAnalyticGoal**
> GetAnalyticGoalResponse getAnalyticGoal().scope(scope).execute();

Your store&#39;s goals: a target for net profit, net sales, units sold, listings or sell-through per week, month, quarter or year.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String scope = "store"; // String | 'store' (default): the store X-Storefront-Id names, else your default store. 'all': every store's goals, each naming its store in storefrontId (the account owner or an admin teammate only).
    try {
      GetAnalyticGoalResponse result = apiInstance.getAnalyticGoal()
            .scope(scope)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticGoal");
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
 **scope** | **String**| &#39;store&#39; (default): the store X-Storefront-Id names, else your default store. &#39;all&#39;: every store&#39;s goals, each naming its store in storefrontId (the account owner or an admin teammate only). | [optional] [enum: store, all]

### Return type

**GetAnalyticGoalResponse**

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

<a name="getAnalyticGoalProgress"></a>
# **getAnalyticGoalProgress**
> GetAnalyticGoalProgressResponse getAnalyticGoalProgress().scope(scope).execute();

Each active goal this period: actual to date, where you should be by now (straight line and by your usual day-of-week pattern), the projection and ahead / on_pace / behind / achieved.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String scope = "store"; // String | 'store' (default): the store X-Storefront-Id names, else your default store. 'all': every store's goals, each naming its store in storefrontId (the account owner or an admin teammate only).
    try {
      GetAnalyticGoalProgressResponse result = apiInstance.getAnalyticGoalProgress()
            .scope(scope)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticGoalProgress");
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
 **scope** | **String**| &#39;store&#39; (default): the store X-Storefront-Id names, else your default store. &#39;all&#39;: every store&#39;s goals, each naming its store in storefrontId (the account owner or an admin teammate only). | [optional] [enum: store, all]

### Return type

**GetAnalyticGoalProgressResponse**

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

<a name="getAnalyticInventory"></a>
# **getAnalyticInventory**
> GetAnalyticInventoryResponse getAnalyticInventory().range(range).from(from).to(to).compare(compare).cmpFrom(cmpFrom).cmpTo(cmpTo).labels(labels).platforms(platforms).category(category).brand(brand).tz(tz).maturity(maturity).execute();

Unsold stock: aging buckets with cost, listed value and market value, the 20 listings most in need of attention, shelf value over time, cohort sell-through at the chosen maturity, listed vs sold velocity and data health.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String range = "7d"; // String | Reporting window. Default 30d. custom needs from and to.
    String from = "from_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String to = "to_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String compare = "prev"; // String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
    String cmpFrom = "cmpFrom_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String cmpTo = "cmpTo_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String labels = "labels_example"; // String | Comma-separated inventory labels (any of them).
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    String category = "category_example"; // String | Canonical main-category key.
    String brand = "brand_example"; // String | Brand name.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
    Integer maturity = 30; // Integer | Days an item has to sell within to count as sold in the cohort. Default 30.
    try {
      GetAnalyticInventoryResponse result = apiInstance.getAnalyticInventory()
            .range(range)
            .from(from)
            .to(to)
            .compare(compare)
            .cmpFrom(cmpFrom)
            .cmpTo(cmpTo)
            .labels(labels)
            .platforms(platforms)
            .category(category)
            .brand(brand)
            .tz(tz)
            .maturity(maturity)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticInventory");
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
 **range** | **String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **String**| Comma-separated platform ids. | [optional]
 **category** | **String**| Canonical main-category key. | [optional]
 **brand** | **String**| Brand name. | [optional]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **maturity** | **Integer**| Days an item has to sell within to count as sold in the cohort. Default 30. | [optional] [enum: 30, 60, 90]

### Return type

**GetAnalyticInventoryResponse**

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

<a name="getAnalyticItem"></a>
# **getAnalyticItem**
> GetAnalyticItemResponse getAnalyticItem().page(page).limit(limit).sortBy(sortBy).sortOrder(sortOrder).execute();

Per-item P&amp;L for sold inventory.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    BigDecimal page = new BigDecimal(78); // BigDecimal | 
    BigDecimal limit = new BigDecimal(78); // BigDecimal | 
    String sortBy = "platform"; // String | 
    String sortOrder = "asc"; // String | 
    try {
      GetAnalyticItemResponse result = apiInstance.getAnalyticItem()
            .page(page)
            .limit(limit)
            .sortBy(sortBy)
            .sortOrder(sortOrder)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticItem");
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
 **page** | **BigDecimal**|  | [optional]
 **limit** | **BigDecimal**|  | [optional]
 **sortBy** | **String**|  | [optional] [enum: platform, netProfit, costOfGoods, salePrice, detectedAt, itemTitle, daysToSell, margin]
 **sortOrder** | **String**|  | [optional] [enum: asc, desc]

### Return type

**GetAnalyticItemResponse**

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

<a name="getAnalyticItemByListingId"></a>
# **getAnalyticItemByListingId**
> GetAnalyticItemByListingIdResponse getAnalyticItemByListingId(listingId).by(by).tz(tz).execute();

One listing in depth: channels with views, favorites and offers, the merged timeline, engagement series, price history, comps, money waterfall, days on market, offers, messages, experiments and suggestions.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String listingId = "listingId_example"; // String | A listings.id you own (or an inventory item id with by=inventory).
    String by = "listing"; // String | inventory = the id is an inventory item id; the answer is { redirectListingId }. Default listing.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC.
    try {
      GetAnalyticItemByListingIdResponse result = apiInstance.getAnalyticItemByListingId(listingId)
            .by(by)
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticItemByListingId");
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
 **listingId** | **String**| A listings.id you own (or an inventory item id with by&#x3D;inventory). |
 **by** | **String**| inventory &#x3D; the id is an inventory item id; the answer is { redirectListingId }. Default listing. | [optional] [enum: listing, inventory]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**GetAnalyticItemByListingIdResponse**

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

<a name="getAnalyticMarketplace"></a>
# **getAnalyticMarketplace**
> GetAnalyticMarketplaceResponse getAnalyticMarketplace().range(range).from(from).to(to).compare(compare).cmpFrom(cmpFrom).cmpTo(cmpTo).labels(labels).platforms(platforms).category(category).brand(brand).tz(tz).vs(vs).sort(sort).dir(dir).execute();

Every marketplace side by side: net sales and profit, units, ASP, take rate, margin, shipping subsidy, days to sell, sell-through, cancel and return rates, offers and engagement; with vs&#x3D;2-3 platforms, a head-to-head over listings live on all of them.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String range = "7d"; // String | Reporting window. Default 30d. custom needs from and to.
    String from = "from_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String to = "to_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String compare = "prev"; // String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
    String cmpFrom = "cmpFrom_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String cmpTo = "cmpTo_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String labels = "labels_example"; // String | Comma-separated inventory labels (any of them).
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    String category = "category_example"; // String | Canonical main-category key.
    String brand = "brand_example"; // String | Brand name.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
    String vs = "vs_example"; // String | Comma-separated 2-3 platform ids for the head-to-head.
    String sort = "netSales"; // String | Default netSales.
    String dir = "asc"; // String | Default desc.
    try {
      GetAnalyticMarketplaceResponse result = apiInstance.getAnalyticMarketplace()
            .range(range)
            .from(from)
            .to(to)
            .compare(compare)
            .cmpFrom(cmpFrom)
            .cmpTo(cmpTo)
            .labels(labels)
            .platforms(platforms)
            .category(category)
            .brand(brand)
            .tz(tz)
            .vs(vs)
            .sort(sort)
            .dir(dir)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticMarketplace");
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
 **range** | **String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **String**| Comma-separated platform ids. | [optional]
 **category** | **String**| Canonical main-category key. | [optional]
 **brand** | **String**| Brand name. | [optional]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **vs** | **String**| Comma-separated 2-3 platform ids for the head-to-head. | [optional]
 **sort** | **String**| Default netSales. | [optional] [enum: netSales, netProfit, unitsSold, asp, takeRate, marginRate, shippingSubsidy, medianDaysToSell, sellThroughRate, cancelRate, returnRate, offerAcceptRate, avgOfferPctOfAsk, viewsPerListingDay, favoriteRate, platform, activeListings, staleListings]
 **dir** | **String**| Default desc. | [optional] [enum: asc, desc]

### Return type

**GetAnalyticMarketplaceResponse**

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

<a name="getAnalyticMarketplaceByPlatform"></a>
# **getAnalyticMarketplaceByPlatform**
> GetAnalyticMarketplaceByPlatformResponse getAnalyticMarketplaceByPlatform(platform).range(range).from(from).to(to).compare(compare).cmpFrom(cmpFrom).cmpTo(cmpTo).labels(labels).platforms(platforms).category(category).brand(brand).tz(tz).execute();

One marketplace in depth: its row, the money series, fee breakdown, days-to-sell and price-realization histograms, categories, top items, at-risk listings, a day-by-hour sales heatmap and offer stats.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String platform = "platform_example"; // String | A platform id, e.g. ebay, poshmark.
    String range = "7d"; // String | Reporting window. Default 30d. custom needs from and to.
    String from = "from_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String to = "to_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String compare = "prev"; // String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
    String cmpFrom = "cmpFrom_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String cmpTo = "cmpTo_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String labels = "labels_example"; // String | Comma-separated inventory labels (any of them).
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    String category = "category_example"; // String | Canonical main-category key.
    String brand = "brand_example"; // String | Brand name.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
    try {
      GetAnalyticMarketplaceByPlatformResponse result = apiInstance.getAnalyticMarketplaceByPlatform(platform)
            .range(range)
            .from(from)
            .to(to)
            .compare(compare)
            .cmpFrom(cmpFrom)
            .cmpTo(cmpTo)
            .labels(labels)
            .platforms(platforms)
            .category(category)
            .brand(brand)
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticMarketplaceByPlatform");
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
 **platform** | **String**| A platform id, e.g. ebay, poshmark. |
 **range** | **String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **String**| Comma-separated platform ids. | [optional]
 **category** | **String**| Canonical main-category key. | [optional]
 **brand** | **String**| Brand name. | [optional]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]

### Return type

**GetAnalyticMarketplaceByPlatformResponse**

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

<a name="getAnalyticOffer"></a>
# **getAnalyticOffer**
> GetAnalyticOfferResponse getAnalyticOffer().range(range).from(from).to(to).compare(compare).cmpFrom(cmpFrom).cmpTo(cmpTo).labels(labels).platforms(platforms).category(category).brand(brand).tz(tz).platform(platform).execute();

Offers analytics: offers received and sent, accept rate, average offer vs ask, conversion to a sale, sales and net profit from offers and the discount given, with a series, a split by marketplace, by who answered (you, a workflow, a rule, a detected-event policy, the marketplace) and by discount band, and the band that earns the most per offer.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String range = "7d"; // String | Reporting window. Default 30d. custom needs from and to.
    String from = "from_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String to = "to_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String compare = "prev"; // String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
    String cmpFrom = "cmpFrom_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String cmpTo = "cmpTo_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String labels = "labels_example"; // String | Comma-separated inventory labels (any of them).
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    String category = "category_example"; // String | Canonical main-category key.
    String brand = "brand_example"; // String | Brand name.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
    String platform = "platform_example"; // String | Only this marketplace (a platform id, e.g. ebay, poshmark).
    try {
      GetAnalyticOfferResponse result = apiInstance.getAnalyticOffer()
            .range(range)
            .from(from)
            .to(to)
            .compare(compare)
            .cmpFrom(cmpFrom)
            .cmpTo(cmpTo)
            .labels(labels)
            .platforms(platforms)
            .category(category)
            .brand(brand)
            .tz(tz)
            .platform(platform)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticOffer");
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
 **range** | **String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **String**| Comma-separated platform ids. | [optional]
 **category** | **String**| Canonical main-category key. | [optional]
 **brand** | **String**| Brand name. | [optional]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **platform** | **String**| Only this marketplace (a platform id, e.g. ebay, poshmark). | [optional]

### Return type

**GetAnalyticOfferResponse**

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

<a name="getAnalyticOverview"></a>
# **getAnalyticOverview**
> GetAnalyticOverviewResponse getAnalyticOverview().range(range).from(from).to(to).compare(compare).cmpFrom(cmpFrom).cmpTo(cmpTo).labels(labels).platforms(platforms).category(category).brand(brand).tz(tz).stores(stores).execute();

KPIs with deltas (net sales, net profit, units, ASP, margin, sell-through, median days to sell, active listings, take rate), the trend series, by-marketplace split, top categories, brands and items, sell-through cohort, data health and insights.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String range = "7d"; // String | Reporting window. Default 30d. custom needs from and to.
    String from = "from_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String to = "to_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String compare = "prev"; // String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
    String cmpFrom = "cmpFrom_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String cmpTo = "cmpTo_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String labels = "labels_example"; // String | Comma-separated inventory labels (any of them).
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    String category = "category_example"; // String | Canonical main-category key.
    String brand = "brand_example"; // String | Brand name.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
    String stores = "stores_example"; // String | Comma-separated store ids.
    try {
      GetAnalyticOverviewResponse result = apiInstance.getAnalyticOverview()
            .range(range)
            .from(from)
            .to(to)
            .compare(compare)
            .cmpFrom(cmpFrom)
            .cmpTo(cmpTo)
            .labels(labels)
            .platforms(platforms)
            .category(category)
            .brand(brand)
            .tz(tz)
            .stores(stores)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticOverview");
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
 **range** | **String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **String**| Comma-separated platform ids. | [optional]
 **category** | **String**| Canonical main-category key. | [optional]
 **brand** | **String**| Brand name. | [optional]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **stores** | **String**| Comma-separated store ids. | [optional]

### Return type

**GetAnalyticOverviewResponse**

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

<a name="getAnalyticPerformance"></a>
# **getAnalyticPerformance**
> GetAnalyticPerformanceResponse getAnalyticPerformance().range(range).from(from).to(to).compare(compare).cmpFrom(cmpFrom).cmpTo(cmpTo).labels(labels).platforms(platforms).category(category).brand(brand).tz(tz).status(status).q(q).sort(sort).dir(dir).page(page).size(size).minDays(minDays).execute();

Per-listing performance: channels, views, favorites, offers and conversations in the period, units sold, net sales and profit, margin, days to sell and a 0-100 health score, paged and sortable.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String range = "7d"; // String | Reporting window. Default 30d. custom needs from and to.
    String from = "from_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String to = "to_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String compare = "prev"; // String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
    String cmpFrom = "cmpFrom_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String cmpTo = "cmpTo_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String labels = "labels_example"; // String | Comma-separated inventory labels (any of them).
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    String category = "category_example"; // String | Canonical main-category key.
    String brand = "brand_example"; // String | Brand name.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
    String status = "all"; // String | unsold = listed at least minDays with no completed sale.
    String q = "q_example"; // String | Title, SKU or brand contains.
    String sort = "lastActivity"; // String | Default lastActivity.
    String dir = "asc"; // String | Default desc.
    Integer page = 56; // Integer | 1-indexed page. Default 1.
    Integer size = 25; // Integer | Rows per page. Default 50.
    Integer minDays = 56; // Integer | Minimum days listed (for status=unsold). Default 0.
    try {
      GetAnalyticPerformanceResponse result = apiInstance.getAnalyticPerformance()
            .range(range)
            .from(from)
            .to(to)
            .compare(compare)
            .cmpFrom(cmpFrom)
            .cmpTo(cmpTo)
            .labels(labels)
            .platforms(platforms)
            .category(category)
            .brand(brand)
            .tz(tz)
            .status(status)
            .q(q)
            .sort(sort)
            .dir(dir)
            .page(page)
            .size(size)
            .minDays(minDays)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticPerformance");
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
 **range** | **String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **String**| Comma-separated platform ids. | [optional]
 **category** | **String**| Canonical main-category key. | [optional]
 **brand** | **String**| Brand name. | [optional]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **status** | **String**| unsold &#x3D; listed at least minDays with no completed sale. | [optional] [enum: all, active, sold, unsold, ended]
 **q** | **String**| Title, SKU or brand contains. | [optional]
 **sort** | **String**| Default lastActivity. | [optional] [enum: lastActivity, title, price, daysListed, views, favorites, offers, unitsSold, netSales, netProfit, margin, daysToSell, health]
 **dir** | **String**| Default desc. | [optional] [enum: asc, desc]
 **page** | **Integer**| 1-indexed page. Default 1. | [optional]
 **size** | **Integer**| Rows per page. Default 50. | [optional] [enum: 25, 50, 100]
 **minDays** | **Integer**| Minimum days listed (for status&#x3D;unsold). Default 0. | [optional]

### Return type

**GetAnalyticPerformanceResponse**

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

<a name="getAnalyticProgram"></a>
# **getAnalyticProgram**
> GetAnalyticProgramResponse getAnalyticProgram(program).from(from).to(to).by(by).execute();

One program&#39;s report over a date range (default the last 30 days, at most 366): KPIs, a daily trend and a breakdown table. Money in integer cents.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String program = "wholesale"; // String | 
    LocalDate from = LocalDate.now(); // LocalDate | First UTC day (YYYY-MM-DD), inclusive.
    LocalDate to = LocalDate.now(); // LocalDate | Last UTC day (YYYY-MM-DD), inclusive. Default today.
    String by = "by_example"; // String | Breakdown dimension, when the program offers one (worlds: showroom, property, event).
    try {
      GetAnalyticProgramResponse result = apiInstance.getAnalyticProgram(program)
            .from(from)
            .to(to)
            .by(by)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticProgram");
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
 **program** | **String**|  | [enum: wholesale, ads, rentals, branding, events, drops, discounts, market, worlds, funding, marketing, live, vault, team, referrals, developer-apps]
 **from** | **LocalDate**| First UTC day (YYYY-MM-DD), inclusive. | [optional]
 **to** | **LocalDate**| Last UTC day (YYYY-MM-DD), inclusive. Default today. | [optional]
 **by** | **String**| Breakdown dimension, when the program offers one (worlds: showroom, property, event). | [optional]

### Return type

**GetAnalyticProgramResponse**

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

<a name="getAnalyticSegment"></a>
# **getAnalyticSegment**
> GetAnalyticSegmentResponse getAnalyticSegment().range(range).from(from).to(to).compare(compare).cmpFrom(cmpFrom).cmpTo(cmpTo).labels(labels).platforms(platforms).category(category).brand(brand).tz(tz).dim(dim).sort(sort).dir(dir).minN(minN).q(q).execute();

Niches along one dimension: listed and active counts, units sold, cohort sell-through, median days to sell, net sales and profit, margin, ROI, ASP and discount from ask; rows under minN are flagged lowSample.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String range = "7d"; // String | Reporting window. Default 30d. custom needs from and to.
    String from = "from_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String to = "to_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String compare = "prev"; // String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
    String cmpFrom = "cmpFrom_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String cmpTo = "cmpTo_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String labels = "labels_example"; // String | Comma-separated inventory labels (any of them).
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    String category = "category_example"; // String | Canonical main-category key.
    String brand = "brand_example"; // String | Brand name.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
    String dim = "category"; // String | category = main category; subcategory = main > sub; brand; condition; size; source = where you acquired it (else the vendor of its sourcing-log receipt); department; priceBand = ask in <$10, $10-25, $25-50, $50-100, $100-250, $250+; ageBand = days live at sale or now (<7, 7-30, 30-90, 90+); label = inventory label and tag = listing or item tag (a sale counts under each one it carries); buyer_region = where the sale shipped: US-XX for a US state, US when the state is unknown, else the country code (sales figures and avgShippingCostCents only, no listings or sell-through).
    String sort = "label"; // String | Default netSales.
    String dir = "asc"; // String | Default desc.
    Integer minN = 56; // Integer | Minimum sample for a row to count as a winner or loser. Default 3.
    String q = "q_example"; // String | Segment label contains.
    try {
      GetAnalyticSegmentResponse result = apiInstance.getAnalyticSegment()
            .range(range)
            .from(from)
            .to(to)
            .compare(compare)
            .cmpFrom(cmpFrom)
            .cmpTo(cmpTo)
            .labels(labels)
            .platforms(platforms)
            .category(category)
            .brand(brand)
            .tz(tz)
            .dim(dim)
            .sort(sort)
            .dir(dir)
            .minN(minN)
            .q(q)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticSegment");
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
 **range** | **String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **String**| Comma-separated platform ids. | [optional]
 **category** | **String**| Canonical main-category key. | [optional]
 **brand** | **String**| Brand name. | [optional]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]
 **dim** | **String**| category &#x3D; main category; subcategory &#x3D; main &gt; sub; brand; condition; size; source &#x3D; where you acquired it (else the vendor of its sourcing-log receipt); department; priceBand &#x3D; ask in &lt;$10, $10-25, $25-50, $50-100, $100-250, $250+; ageBand &#x3D; days live at sale or now (&lt;7, 7-30, 30-90, 90+); label &#x3D; inventory label and tag &#x3D; listing or item tag (a sale counts under each one it carries); buyer_region &#x3D; where the sale shipped: US-XX for a US state, US when the state is unknown, else the country code (sales figures and avgShippingCostCents only, no listings or sell-through). | [optional] [enum: category, subcategory, brand, condition, size, source, department, priceBand, ageBand, label, tag, buyer_region]
 **sort** | **String**| Default netSales. | [optional] [enum: label, listedCount, activeCount, unitsSold, sellThrough, medianDaysToSell, netSales, netProfit, marginRate, margin, roi, asp, share]
 **dir** | **String**| Default desc. | [optional] [enum: asc, desc]
 **minN** | **Integer**| Minimum sample for a row to count as a winner or loser. Default 3. | [optional]
 **q** | **String**| Segment label contains. | [optional]

### Return type

**GetAnalyticSegmentResponse**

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

<a name="getAnalyticSegmentByKey"></a>
# **getAnalyticSegmentByKey**
> GetAnalyticSegmentByKeyResponse getAnalyticSegmentByKey(dim, key).range(range).from(from).to(to).compare(compare).cmpFrom(cmpFrom).cmpTo(cmpTo).labels(labels).platforms(platforms).category(category).brand(brand).tz(tz).execute();

One niche in depth: its row, series, by-marketplace split, days-to-sell histogram, price bands, top items and the 10 oldest unsold listings in it.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String dim = "dim_example"; // String | One of category, subcategory, brand, condition, size, source, department, priceBand, ageBand, label, tag, buyer_region. category = main category; subcategory = main > sub; brand; condition; size; source = where you acquired it (else the vendor of its sourcing-log receipt); department; priceBand = ask in <$10, $10-25, $25-50, $50-100, $100-250, $250+; ageBand = days live at sale or now (<7, 7-30, 30-90, 90+); label = inventory label and tag = listing or item tag (a sale counts under each one it carries); buyer_region = where the sale shipped: US-XX for a US state, US when the state is unknown, else the country code (sales figures and avgShippingCostCents only, no listings or sell-through).
    String key = "key_example"; // String | The segment key from a segments row (URL-encoded). A key with no data in scope is a 404.
    String range = "7d"; // String | Reporting window. Default 30d. custom needs from and to.
    String from = "from_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String to = "to_example"; // String | YYYY-MM-DD, inclusive, in tz. Only with range=custom.
    String compare = "prev"; // String | Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo).
    String cmpFrom = "cmpFrom_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String cmpTo = "cmpTo_example"; // String | YYYY-MM-DD. Only with compare=custom.
    String labels = "labels_example"; // String | Comma-separated inventory labels (any of them).
    String platforms = "platforms_example"; // String | Comma-separated platform ids.
    String category = "category_example"; // String | Canonical main-category key.
    String brand = "brand_example"; // String | Brand name.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC. An invalid name is a 400.
    try {
      GetAnalyticSegmentByKeyResponse result = apiInstance.getAnalyticSegmentByKey(dim, key)
            .range(range)
            .from(from)
            .to(to)
            .compare(compare)
            .cmpFrom(cmpFrom)
            .cmpTo(cmpTo)
            .labels(labels)
            .platforms(platforms)
            .category(category)
            .brand(brand)
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticSegmentByKey");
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
 **dim** | **String**| One of category, subcategory, brand, condition, size, source, department, priceBand, ageBand, label, tag, buyer_region. category &#x3D; main category; subcategory &#x3D; main &gt; sub; brand; condition; size; source &#x3D; where you acquired it (else the vendor of its sourcing-log receipt); department; priceBand &#x3D; ask in &lt;$10, $10-25, $25-50, $50-100, $100-250, $250+; ageBand &#x3D; days live at sale or now (&lt;7, 7-30, 30-90, 90+); label &#x3D; inventory label and tag &#x3D; listing or item tag (a sale counts under each one it carries); buyer_region &#x3D; where the sale shipped: US-XX for a US state, US when the state is unknown, else the country code (sales figures and avgShippingCostCents only, no listings or sell-through). |
 **key** | **String**| The segment key from a segments row (URL-encoded). A key with no data in scope is a 404. |
 **range** | **String**| Reporting window. Default 30d. custom needs from and to. | [optional] [enum: 7d, 30d, 90d, 1y, ytd, all, custom]
 **from** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **to** | **String**| YYYY-MM-DD, inclusive, in tz. Only with range&#x3D;custom. | [optional]
 **compare** | **String**| Comparison window for deltas: prev (same length just before), yoy, none, custom (cmpFrom/cmpTo). | [optional] [enum: prev, yoy, none, custom]
 **cmpFrom** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **cmpTo** | **String**| YYYY-MM-DD. Only with compare&#x3D;custom. | [optional]
 **labels** | **String**| Comma-separated inventory labels (any of them). | [optional]
 **platforms** | **String**| Comma-separated platform ids. | [optional]
 **category** | **String**| Canonical main-category key. | [optional]
 **brand** | **String**| Brand name. | [optional]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. An invalid name is a 400. | [optional]

### Return type

**GetAnalyticSegmentByKeyResponse**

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

<a name="getAnalyticSummary"></a>
# **getAnalyticSummary**
> GetAnalyticSummaryResponse getAnalyticSummary().days(days).tz(tz).execute();

Headline KPIs for the last N days (the same numbers as the analytics overview).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    Integer days = 30; // Integer | Calendar days back, today included. Larger values are clamped to 365.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC.
    try {
      GetAnalyticSummaryResponse result = apiInstance.getAnalyticSummary()
            .days(days)
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticSummary");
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
 **days** | **Integer**| Calendar days back, today included. Larger values are clamped to 365. | [optional] [default to 30]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**GetAnalyticSummaryResponse**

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

<a name="getAnalyticTimesery"></a>
# **getAnalyticTimesery**
> GetAnalyticTimeseryResponse getAnalyticTimesery().days(days).tz(tz).execute();

Sales and net sales over the last N days, zero-filled, one row per calendar day.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    Integer days = 30; // Integer | Calendar days back, today included. Larger values are clamped to 365.
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC.
    try {
      GetAnalyticTimeseryResponse result = apiInstance.getAnalyticTimesery()
            .days(days)
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticTimesery");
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
 **days** | **Integer**| Calendar days back, today included. Larger values are clamped to 365. | [optional] [default to 30]
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**GetAnalyticTimeseryResponse**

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

<a name="getAnalyticToday"></a>
# **getAnalyticToday**
> GetAnalyticTodayResponse getAnalyticToday().execute();

Today&#39;s checklist + 14-day activity streak.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    try {
      GetAnalyticTodayResponse result = apiInstance.getAnalyticToday()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#getAnalyticToday");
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

**GetAnalyticTodayResponse**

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

<a name="listInsightByPlatform"></a>
# **listInsightByPlatform**
> ListInsightByPlatformResponse listInsightByPlatform().tz(tz).execute();

Platform velocity + margin insight (90-day window): units, net sales, median days to sell, ASP and net after the real marketplace fees.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String tz = "tz_example"; // String | IANA time zone for day boundaries. Default UTC.
    try {
      ListInsightByPlatformResponse result = apiInstance.listInsightByPlatform()
            .tz(tz)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#listInsightByPlatform");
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
 **tz** | **String**| IANA time zone for day boundaries. Default UTC. | [optional]

### Return type

**ListInsightByPlatformResponse**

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

<a name="updateAnalyticBenchmarkSharing"></a>
# **updateAnalyticBenchmarkSharing**
> GetAnalyticBenchmarkSharingResponse updateAnalyticBenchmarkSharing(updateAnalyticBenchmarkSharingRequest).execute();

Turn sharing your numbers in the anonymous seller benchmarks on or off. Off: your numbers leave every cohort and you see no benchmarks.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    UpdateAnalyticBenchmarkSharingRequest updateAnalyticBenchmarkSharingRequest = new UpdateAnalyticBenchmarkSharingRequest(); // UpdateAnalyticBenchmarkSharingRequest | 
    try {
      GetAnalyticBenchmarkSharingResponse result = apiInstance.updateAnalyticBenchmarkSharing(updateAnalyticBenchmarkSharingRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#updateAnalyticBenchmarkSharing");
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
 **updateAnalyticBenchmarkSharingRequest** | **UpdateAnalyticBenchmarkSharingRequest**|  |

### Return type

**GetAnalyticBenchmarkSharingResponse**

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

<a name="updateAnalyticExperiment"></a>
# **updateAnalyticExperiment**
> AnalyticExperimentResponse updateAnalyticExperiment(id, updateAnalyticExperimentRequest).execute();

Rename an experiment or change its hypothesis, notes or planned end.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String id = "id_example"; // String | The experiment id (a uuid; any other id is a 404).
    UpdateAnalyticExperimentRequest updateAnalyticExperimentRequest = new UpdateAnalyticExperimentRequest(); // UpdateAnalyticExperimentRequest | 
    try {
      AnalyticExperimentResponse result = apiInstance.updateAnalyticExperiment(id, updateAnalyticExperimentRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#updateAnalyticExperiment");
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
 **id** | **String**| The experiment id (a uuid; any other id is a 404). |
 **updateAnalyticExperimentRequest** | **UpdateAnalyticExperimentRequest**|  |

### Return type

**AnalyticExperimentResponse**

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

<a name="updateAnalyticGoal"></a>
# **updateAnalyticGoal**
> CreateAnalyticGoalResponse updateAnalyticGoal(id).execute();

Change a goal’s target or start date, pause it (active false) or resume it.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.AnalyticsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    AnalyticsApi apiInstance = new AnalyticsApi(defaultClient);
    String id = "id_example"; // String | The goal id (a uuid; any other id is a 404).
    try {
      CreateAnalyticGoalResponse result = apiInstance.updateAnalyticGoal(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling AnalyticsApi#updateAnalyticGoal");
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
 **id** | **String**| The goal id (a uuid; any other id is a 404). |

### Return type

**CreateAnalyticGoalResponse**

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

