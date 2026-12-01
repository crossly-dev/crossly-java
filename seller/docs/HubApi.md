# HubApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createHubAgentChange**](HubApi.md#createHubAgentChange) | **POST** /v1/hub/agent-changes | Stage a Hub write for the seller to approve instead of running it: &#x60;tool&#x60; (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), &#x60;params&#x60; (path ids the tool needs), &#x60;fields&#x60; (the body its own /v1 route takes), &#x60;summary&#x60; (one line the seller reads) and &#x60;reason&#x60;. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.
[**createHubAgentChangeApply**](HubApi.md#createHubAgentChangeApply) | **POST** /v1/hub/agent-changes/{id}/apply | Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). &#x60;statusCode&#x60; and &#x60;response&#x60; are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.
[**createHubAgentChangeWithdraw**](HubApi.md#createHubAgentChangeWithdraw) | **POST** /v1/hub/agent-changes/{id}/withdraw | Withdraw an agent change nobody applied yet (pending or approved): it never runs.
[**getHubAgentChange**](HubApi.md#getHubAgentChange) | **GET** /v1/hub/agent-changes/{id} | One agent change: what it does, its status, the decision and, once applied, the route’s answer.
[**getHubAgentGuardrail**](HubApi.md#getHubAgentGuardrail) | **GET** /v1/hub/agent-guardrails | The store’s agent guardrails: &#x60;maxDiscountPct&#x60; (the biggest discount an agent may stage), &#x60;offerFloorPct&#x60; (no price under this % of list), &#x60;maxBatchItems&#x60; (most items one change touches), &#x60;expiryHours&#x60; (how long a change waits for a decision). The seller sets them in the app.
[**listHubAgentChanges**](HubApi.md#listHubAgentChanges) | **GET** /v1/hub/agent-changes | The store’s agent changes, newest first: &#x60;status&#x60; open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). This is the Hub’s attention queue for agents.


<a name="createHubAgentChange"></a>
# **createHubAgentChange**
> HubAgentChangeResponse createHubAgentChange().createHubAgentChangeRequest(createHubAgentChangeRequest).execute();

Stage a Hub write for the seller to approve instead of running it: &#x60;tool&#x60; (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), &#x60;params&#x60; (path ids the tool needs), &#x60;fields&#x60; (the body its own /v1 route takes), &#x60;summary&#x60; (one line the seller reads) and &#x60;reason&#x60;. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.HubApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    HubApi apiInstance = new HubApi(defaultClient);
    CreateHubAgentChangeRequest createHubAgentChangeRequest = new CreateHubAgentChangeRequest(); // CreateHubAgentChangeRequest | 
    try {
      HubAgentChangeResponse result = apiInstance.createHubAgentChange()
            .createHubAgentChangeRequest(createHubAgentChangeRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HubApi#createHubAgentChange");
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
 **createHubAgentChangeRequest** | **CreateHubAgentChangeRequest**|  | [optional]

### Return type

**HubAgentChangeResponse**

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

<a name="createHubAgentChangeApply"></a>
# **createHubAgentChangeApply**
> CreateHubAgentChangeApplyResponse createHubAgentChangeApply(id).execute();

Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). &#x60;statusCode&#x60; and &#x60;response&#x60; are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.HubApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    HubApi apiInstance = new HubApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      CreateHubAgentChangeApplyResponse result = apiInstance.createHubAgentChangeApply(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HubApi#createHubAgentChangeApply");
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

**CreateHubAgentChangeApplyResponse**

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

<a name="createHubAgentChangeWithdraw"></a>
# **createHubAgentChangeWithdraw**
> HubAgentChangeResponse createHubAgentChangeWithdraw(id).execute();

Withdraw an agent change nobody applied yet (pending or approved): it never runs.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.HubApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    HubApi apiInstance = new HubApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      HubAgentChangeResponse result = apiInstance.createHubAgentChangeWithdraw(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HubApi#createHubAgentChangeWithdraw");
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

**HubAgentChangeResponse**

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

<a name="getHubAgentChange"></a>
# **getHubAgentChange**
> HubAgentChangeResponse getHubAgentChange(id).execute();

One agent change: what it does, its status, the decision and, once applied, the route’s answer.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.HubApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    HubApi apiInstance = new HubApi(defaultClient);
    String id = "id_example"; // String | 
    try {
      HubAgentChangeResponse result = apiInstance.getHubAgentChange(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HubApi#getHubAgentChange");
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

**HubAgentChangeResponse**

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

<a name="getHubAgentGuardrail"></a>
# **getHubAgentGuardrail**
> GetHubAgentGuardrailResponse getHubAgentGuardrail().execute();

The store’s agent guardrails: &#x60;maxDiscountPct&#x60; (the biggest discount an agent may stage), &#x60;offerFloorPct&#x60; (no price under this % of list), &#x60;maxBatchItems&#x60; (most items one change touches), &#x60;expiryHours&#x60; (how long a change waits for a decision). The seller sets them in the app.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.HubApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    HubApi apiInstance = new HubApi(defaultClient);
    try {
      GetHubAgentGuardrailResponse result = apiInstance.getHubAgentGuardrail()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HubApi#getHubAgentGuardrail");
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

**GetHubAgentGuardrailResponse**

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

<a name="listHubAgentChanges"></a>
# **listHubAgentChanges**
> ListHubAgentChangesResponse listHubAgentChanges().status(status).page(page).pageSize(pageSize).execute();

The store’s agent changes, newest first: &#x60;status&#x60; open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). This is the Hub’s attention queue for agents.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.HubApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    HubApi apiInstance = new HubApi(defaultClient);
    String status = "all"; // String | open = pending + approved (default), all, or one status.
    BigDecimal page = new BigDecimal(78); // BigDecimal | 
    BigDecimal pageSize = new BigDecimal(78); // BigDecimal | 
    try {
      ListHubAgentChangesResponse result = apiInstance.listHubAgentChanges()
            .status(status)
            .page(page)
            .pageSize(pageSize)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling HubApi#listHubAgentChanges");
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
 **status** | **String**| open &#x3D; pending + approved (default), all, or one status. | [optional] [enum: all, expired, pending, cancelled, open, failed, applied, rejected, approved]
 **page** | **BigDecimal**|  | [optional]
 **pageSize** | **BigDecimal**|  | [optional]

### Return type

**ListHubAgentChangesResponse**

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

