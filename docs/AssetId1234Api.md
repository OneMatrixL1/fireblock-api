# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetAnAssetForAnExchangeAccount**](AssetId1234Api.md#GetAnAssetForAnExchangeAccount) | **Get** /exchange_accounts/{exchangeAccountId}/{assetId} | Get an asset for an exchange account

# **GetAnAssetForAnExchangeAccount**
> InlineResponse20029 GetAnAssetForAnExchangeAccount(ctx, exchangeAccountId, assetId)
Get an asset for an exchange account

Returns an asset for an exchange account. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **exchangeAccountId** | **string**| (Required) The ID of the exchange account to return | 
  **assetId** | **string**| (Required) The ID of the asset to return | 

### Return type

[**InlineResponse20029**](inline_response_200_29.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

