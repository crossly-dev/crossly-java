# StoreSettingsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createStoreSettingCopy**](StoreSettingsApi.md#createStoreSettingCopy) | **POST** /v1/store-settings/copy | Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
[**createStoreSettingImport**](StoreSettingsApi.md#createStoreSettingImport) | **POST** /v1/store-settings/import | Import a settings file (from the export) into one of your stores.
[**createStoreSettingImportPreview**](StoreSettingsApi.md#createStoreSettingImportPreview) | **POST** /v1/store-settings/import/preview | Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
[**getStoreSettingCopyPreview**](StoreSettingsApi.md#getStoreSettingCopyPreview) | **GET** /v1/store-settings/copy/preview | Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
[**getStoreSettingExport**](StoreSettingsApi.md#getStoreSettingExport) | **GET** /v1/store-settings/export | Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.


<a name="createStoreSettingCopy"></a>
# **createStoreSettingCopy**
> CreateStoreSettingCopyResponse createStoreSettingCopy(createStoreSettingCopyRequest).execute();

Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StoreSettingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StoreSettingsApi apiInstance = new StoreSettingsApi(defaultClient);
    CreateStoreSettingCopyRequest createStoreSettingCopyRequest = new CreateStoreSettingCopyRequest(); // CreateStoreSettingCopyRequest | 
    try {
      CreateStoreSettingCopyResponse result = apiInstance.createStoreSettingCopy(createStoreSettingCopyRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StoreSettingsApi#createStoreSettingCopy");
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
 **createStoreSettingCopyRequest** | **CreateStoreSettingCopyRequest**|  |

### Return type

**CreateStoreSettingCopyResponse**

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

<a name="createStoreSettingImport"></a>
# **createStoreSettingImport**
> CreateStoreSettingImportResponse createStoreSettingImport(createStoreSettingImportRequest).execute();

Import a settings file (from the export) into one of your stores.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StoreSettingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StoreSettingsApi apiInstance = new StoreSettingsApi(defaultClient);
    CreateStoreSettingImportRequest createStoreSettingImportRequest = new CreateStoreSettingImportRequest(); // CreateStoreSettingImportRequest | 
    try {
      CreateStoreSettingImportResponse result = apiInstance.createStoreSettingImport(createStoreSettingImportRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StoreSettingsApi#createStoreSettingImport");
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
 **createStoreSettingImportRequest** | **CreateStoreSettingImportRequest**|  |

### Return type

**CreateStoreSettingImportResponse**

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

<a name="createStoreSettingImportPreview"></a>
# **createStoreSettingImportPreview**
> CreateStoreSettingImportResponse createStoreSettingImportPreview(createStoreSettingImportRequest).execute();

Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StoreSettingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StoreSettingsApi apiInstance = new StoreSettingsApi(defaultClient);
    CreateStoreSettingImportRequest createStoreSettingImportRequest = new CreateStoreSettingImportRequest(); // CreateStoreSettingImportRequest | 
    try {
      CreateStoreSettingImportResponse result = apiInstance.createStoreSettingImportPreview(createStoreSettingImportRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StoreSettingsApi#createStoreSettingImportPreview");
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
 **createStoreSettingImportRequest** | **CreateStoreSettingImportRequest**|  |

### Return type

**CreateStoreSettingImportResponse**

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

<a name="getStoreSettingCopyPreview"></a>
# **getStoreSettingCopyPreview**
> CreateStoreSettingCopyResponse getStoreSettingCopyPreview(fromStorefrontId, toStorefrontIds).families(families).mode(mode).execute();

Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StoreSettingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StoreSettingsApi apiInstance = new StoreSettingsApi(defaultClient);
    UUID fromStorefrontId = UUID.randomUUID(); // UUID | 
    String toStorefrontIds = "toStorefrontIds_example"; // String | Target store ids, comma-separated (at most 50).
    String families = "families_example"; // String | Comma-separated groups, or 'all' (default).
    String mode = "merge"; // String | 
    try {
      CreateStoreSettingCopyResponse result = apiInstance.getStoreSettingCopyPreview(fromStorefrontId, toStorefrontIds)
            .families(families)
            .mode(mode)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StoreSettingsApi#getStoreSettingCopyPreview");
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
 **fromStorefrontId** | **UUID**|  |
 **toStorefrontIds** | **String**| Target store ids, comma-separated (at most 50). |
 **families** | **String**| Comma-separated groups, or &#39;all&#39; (default). | [optional]
 **mode** | **String**|  | [optional] [default to merge] [enum: merge, replace]

### Return type

**CreateStoreSettingCopyResponse**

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

<a name="getStoreSettingExport"></a>
# **getStoreSettingExport**
> GetStoreSettingExportResponse getStoreSettingExport(storefrontId).families(families).execute();

Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.StoreSettingsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    StoreSettingsApi apiInstance = new StoreSettingsApi(defaultClient);
    UUID storefrontId = UUID.randomUUID(); // UUID | 
    String families = "families_example"; // String | Comma-separated groups, or 'all' (default).
    try {
      GetStoreSettingExportResponse result = apiInstance.getStoreSettingExport(storefrontId)
            .families(families)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling StoreSettingsApi#getStoreSettingExport");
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
 **storefrontId** | **UUID**|  |
 **families** | **String**| Comma-separated groups, or &#39;all&#39; (default). | [optional]

### Return type

**GetStoreSettingExportResponse**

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

