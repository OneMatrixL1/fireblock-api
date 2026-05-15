# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetExchangeRatesForAnAccount**](RatesApi.md#GetExchangeRatesForAnAccount) | **Get** /connected_accounts/{accountId}/rates | Get exchange rates for an account

# **GetExchangeRatesForAnAccount**
> InlineResponse20036 GetExchangeRatesForAnAccount(ctx, accountId, optional)
Get exchange rates for an account

Retrieve current exchange rates for converting between specific assets in a connected account.  **Note:** This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the account to fetch rates for. | 
 **optional** | ***RatesApiGetExchangeRatesForAnAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a RatesApiGetExchangeRatesForAnAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **baseAssetId** | **optional.String**| (Required) The ID of the asset to fetch rates for. | 
 **quoteAssetId** | **optional.String**| (Required) The ID of the asset to get the rates nominally. | 

### Return type

[**InlineResponse20036**](inline_response_200_36.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

