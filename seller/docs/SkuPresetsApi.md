# SkuPresetsApi

All URIs are relative to *https://crossly.net/api*

Method | HTTP request | Description
------------- | ------------- | -------------
[**createSkuPreset**](SkuPresetsApi.md#createSkuPreset) | **POST** /v1/sku-presets | Create a named SKU preset in the store (optionally the default).
[**createSkuPresetPreview**](SkuPresetsApi.md#createSkuPresetPreview) | **POST** /v1/sku-presets/preview | Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.
[**deleteSkuPreset**](SkuPresetsApi.md#deleteSkuPreset) | **DELETE** /v1/sku-presets/{id} | Delete a SKU preset of the store.
[**getSkuPreset**](SkuPresetsApi.md#getSkuPreset) | **GET** /v1/sku-presets/{id} | Get one SKU preset of the store.
[**listSkuPresets**](SkuPresetsApi.md#listSkuPresets) | **GET** /v1/sku-presets | List the store&#39;s SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).
[**updateSkuPreset**](SkuPresetsApi.md#updateSkuPreset) | **PATCH** /v1/sku-presets/{id} | Rename a SKU preset, change its template, or make it the store&#39;s default.
[**updateSkuPresetDefault**](SkuPresetsApi.md#updateSkuPresetDefault) | **PUT** /v1/sku-presets/default | Choose the store&#39;s default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).


<a name="createSkuPreset"></a>
# **createSkuPreset**
> ListSkuPresetsItem createSkuPreset(createSkuPresetRequest).execute();

Create a named SKU preset in the store (optionally the default).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SkuPresetsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SkuPresetsApi apiInstance = new SkuPresetsApi(defaultClient);
    CreateSkuPresetRequest createSkuPresetRequest = new CreateSkuPresetRequest(); // CreateSkuPresetRequest | 
    try {
      ListSkuPresetsItem result = apiInstance.createSkuPreset(createSkuPresetRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SkuPresetsApi#createSkuPreset");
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
 **createSkuPresetRequest** | **CreateSkuPresetRequest**|  |

### Return type

**ListSkuPresetsItem**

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

<a name="createSkuPresetPreview"></a>
# **createSkuPresetPreview**
> CreateSkuPresetPreviewResponse createSkuPresetPreview(createSkuPresetPreviewRequest).execute();

Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SkuPresetsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SkuPresetsApi apiInstance = new SkuPresetsApi(defaultClient);
    CreateSkuPresetPreviewRequest createSkuPresetPreviewRequest = new CreateSkuPresetPreviewRequest(); // CreateSkuPresetPreviewRequest | 
    try {
      CreateSkuPresetPreviewResponse result = apiInstance.createSkuPresetPreview(createSkuPresetPreviewRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SkuPresetsApi#createSkuPresetPreview");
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
 **createSkuPresetPreviewRequest** | **CreateSkuPresetPreviewRequest**|  |

### Return type

**CreateSkuPresetPreviewResponse**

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

<a name="deleteSkuPreset"></a>
# **deleteSkuPreset**
> DeleteSkuPresetResponse deleteSkuPreset(id).execute();

Delete a SKU preset of the store.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SkuPresetsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SkuPresetsApi apiInstance = new SkuPresetsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      DeleteSkuPresetResponse result = apiInstance.deleteSkuPreset(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SkuPresetsApi#deleteSkuPreset");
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

**DeleteSkuPresetResponse**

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

<a name="getSkuPreset"></a>
# **getSkuPreset**
> ListSkuPresetsItem getSkuPreset(id).execute();

Get one SKU preset of the store.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SkuPresetsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SkuPresetsApi apiInstance = new SkuPresetsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      ListSkuPresetsItem result = apiInstance.getSkuPreset(id)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SkuPresetsApi#getSkuPreset");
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

**ListSkuPresetsItem**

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

<a name="listSkuPresets"></a>
# **listSkuPresets**
> ListSkuPresetsResponse listSkuPresets().execute();

List the store&#39;s SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SkuPresetsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SkuPresetsApi apiInstance = new SkuPresetsApi(defaultClient);
    try {
      ListSkuPresetsResponse result = apiInstance.listSkuPresets()
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SkuPresetsApi#listSkuPresets");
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

**ListSkuPresetsResponse**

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

<a name="updateSkuPreset"></a>
# **updateSkuPreset**
> ListSkuPresetsItem updateSkuPreset(id, updateSkuPresetRequest).execute();

Rename a SKU preset, change its template, or make it the store&#39;s default.

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SkuPresetsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SkuPresetsApi apiInstance = new SkuPresetsApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    UpdateSkuPresetRequest updateSkuPresetRequest = new UpdateSkuPresetRequest(); // UpdateSkuPresetRequest | 
    try {
      ListSkuPresetsItem result = apiInstance.updateSkuPreset(id, updateSkuPresetRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SkuPresetsApi#updateSkuPreset");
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
 **updateSkuPresetRequest** | **UpdateSkuPresetRequest**|  |

### Return type

**ListSkuPresetsItem**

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

<a name="updateSkuPresetDefault"></a>
# **updateSkuPresetDefault**
> UpdateSkuPresetDefaultResponse updateSkuPresetDefault(updateSkuPresetDefaultRequest).execute();

Choose the store&#39;s default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).

### Example
```java
// Import classes:
import net.crossly.ApiClient;
import net.crossly.ApiException;
import net.crossly.Configuration;
import net.crossly.auth.*;
import net.crossly.models.*;
import net.crossly.api.SkuPresetsApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("https://crossly.net/api");
    
    // Configure HTTP bearer authorization: PersonalAccessToken
    HttpBearerAuth PersonalAccessToken = (HttpBearerAuth) defaultClient.getAuthentication("PersonalAccessToken");
    PersonalAccessToken.setBearerToken("BEARER TOKEN");

    SkuPresetsApi apiInstance = new SkuPresetsApi(defaultClient);
    UpdateSkuPresetDefaultRequest updateSkuPresetDefaultRequest = new UpdateSkuPresetDefaultRequest(); // UpdateSkuPresetDefaultRequest | 
    try {
      UpdateSkuPresetDefaultResponse result = apiInstance.updateSkuPresetDefault(updateSkuPresetDefaultRequest)
            .execute();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling SkuPresetsApi#updateSkuPresetDefault");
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
 **updateSkuPresetDefaultRequest** | **UpdateSkuPresetDefaultRequest**|  |

### Return type

**UpdateSkuPresetDefaultResponse**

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

