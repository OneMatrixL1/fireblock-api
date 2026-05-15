# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**RetrieveAssetAddresses**](Addresses12Api.md#RetrieveAssetAddresses) | **Get** /ncw/wallets/{walletId}/accounts/{accountId}/assets/{assetId}/addresses | Retrieve asset addresses

# **RetrieveAssetAddresses**
> InlineResponse20019 RetrieveAssetAddresses(ctx, walletId, accountId, assetId, optional)
Retrieve asset addresses

Get the addresses of a specific asset, under a specific account, under a specific Non Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **walletId** | **string**| (Required) Wallet Id | 
  **accountId** | **string**| (Required) The ID of the account | 
  **assetId** | **string**| (Required) The ID of the asset | 
 **optional** | ***Addresses12ApiRetrieveAssetAddressesOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a Addresses12ApiRetrieveAssetAddressesOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------



 **pageCursor** | **optional.String**| Cursor to the next page | 
 **pageSize** | **optional.String**| Items per page | 
 **sort** | **optional.String**| Sort by address | 
 **order** | **optional.String**| Is the order ascending or descending | 
 **enabled** | **optional.String**| Enabled | 

### Return type

[**InlineResponse20019**](inline_response_200_19.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

