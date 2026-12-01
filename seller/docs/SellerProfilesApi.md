# SellerProfilesApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getProfileInsight**](SellerProfilesApi.md#getProfileInsight) | **GET** /v1/profile/insights/{timeframe} | Your seller profile&#39;s views, share actions and link previews (Discord, X, iMessage…) per day.
[**getSellerShareTarget**](SellerProfilesApi.md#getSellerShareTarget) | **GET** /v1/sellers/{handle}/share-targets | What a public seller profile can be shared as: its shown stats and earned milestones, each with its share page and card image.


<a name="getProfileInsight"></a>
# **getProfileInsight**
> GetProfileInsightResponse getProfileInsight(timeframe).execute();

Your seller profile&#39;s views, share actions and link previews (Discord, X, iMessage…) per day.

Counts only: no viewer, IP or referrer is stored. Bots and your own visits are not views; a link preview is counted by the app that fetched the card. &#x60;topRefs&#x60; names the profile (\&quot;\&quot;), a stat page (&#x60;stat:&lt;key&gt;:&lt;timeframe&gt;&#x60;) or a milestone page (&#x60;milestone:&lt;key&gt;&#x60;).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SellerProfilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SellerProfilesApi apiInstance = new SellerProfilesApi(defaultClient);
    String timeframe = "7d"; // String | 
    try {
      GetProfileInsightResponse result = apiInstance.getProfileInsight(timeframe)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SellerProfilesApi#getProfileInsight");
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
 **timeframe** | **String**|  | [enum: 7d, 30d, 90d, 12mo]

### Return type

**GetProfileInsightResponse**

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

<a name="getSellerShareTarget"></a>
# **getSellerShareTarget**
> GetSellerShareTargetResponse getSellerShareTarget(handle).execute();

What a public seller profile can be shared as: its shown stats and earned milestones, each with its share page and card image.

Only what the seller shows publicly. &#x60;text&#x60; is the public display text (\&quot;$100k+\&quot;); a rounded or tier stat never carries its real number. &#x60;verified&#x60; is true only when the number comes from sales Crossly recorded through connected marketplaces. A private or unknown profile is a 404.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SellerProfilesApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SellerProfilesApi apiInstance = new SellerProfilesApi(defaultClient);
    String handle = "handle_example"; // String | 
    try {
      GetSellerShareTargetResponse result = apiInstance.getSellerShareTarget(handle)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SellerProfilesApi#getSellerShareTarget");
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
 **handle** | **String**|  |

### Return type

**GetSellerShareTargetResponse**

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

