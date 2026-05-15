# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ListAssetsInAnInternalWalletPaginated**](Assets12Api.md#ListAssetsInAnInternalWalletPaginated) | **Get** /internal_wallets/{walletId}/assets | List assets in an internal wallet (Paginated)

# **ListAssetsInAnInternalWalletPaginated**
> InlineResponse20046 ListAssetsInAnInternalWalletPaginated(ctx, walletId, optional)
List assets in an internal wallet (Paginated)

Returns a paginated response of assets in an internal wallet.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) The ID of the internal wallet to return assets for | 
 **optional** | ***Assets12ApiListAssetsInAnInternalWalletPaginatedOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Assets12ApiListAssetsInAnInternalWalletPaginatedOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageSize** | **optional.String**|  | 
 **pageCursor** | **optional.String**|  | 

### Return type

[**InlineResponse20046**](inline_response_200_46.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

