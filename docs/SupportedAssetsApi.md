# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**RetrieveSupportedAssets**](SupportedAssetsApi.md#RetrieveSupportedAssets) | **Get** /ncw/wallets/supported_assets | Retrieve supported assets

# **RetrieveSupportedAssets**
> InlineResponse20017 RetrieveSupportedAssets(ctx, optional)
Retrieve supported assets

Get all the available supported assets for the Non-Custodial Wallet

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***SupportedAssetsApiRetrieveSupportedAssetsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a SupportedAssetsApiRetrieveSupportedAssetsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pageCursor** | **optional.String**| Next page cursor to fetch | 
 **pageSize** | **optional.String**| Items per page | 
 **onlyBaseAssets** | **optional.String**| Only base assets | 

### Return type

[**InlineResponse20017**](inline_response_200_17.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

