# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetSupportedAssetById**](Assets12345Api.md#GetSupportedAssetById) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/assets/{assetId} | Get supported asset by ID
[**ListSupportedAssets**](Assets12345Api.md#ListSupportedAssets) | **Get** /screening/trlink/customers/integration/{customerIntegrationId}/assets | List supported assets

# **GetSupportedAssetById**
> InlineResponse200159 GetSupportedAssetById(ctx, customerIntegrationId, assetId)
Get supported asset by ID

Retrieves detailed information about a specific asset by its Fireblocks asset ID. Returns the transformed Fireblocks asset data, raw partner response, and support status.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
  **assetId** | **string**| (Required) Fireblocks asset ID | 

### Return type

[**InlineResponse200159**](inline_response_200_159.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListSupportedAssets**
> InlineResponse200160 ListSupportedAssets(ctx, customerIntegrationId, optional)
List supported assets

Retrieves a paginated list of assets supported by the partner integration. Includes a flag indicating whether the partner can handle assets not explicitly listed. Supports cursor-based pagination.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **customerIntegrationId** | **string**| (Required) Customer integration unique identifier | 
 **optional** | ***Assets12345ApiListSupportedAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Assets12345ApiListSupportedAssetsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageSize** | **optional.String**| Number of results per page (max 100) | 
 **pageCursor** | **optional.String**| Cursor for pagination (from previous response) | 

### Return type

[**InlineResponse200160**](inline_response_200_160.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

