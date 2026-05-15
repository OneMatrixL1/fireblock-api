# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetSupportedTradingPairsForAnAccount**](CapabilitiesApi.md#GetSupportedTradingPairsForAnAccount) | **Get** /connected_accounts/{accountId}/manifest/capabilities/trading/pairs | Get supported trading pairs for an account

# **GetSupportedTradingPairsForAnAccount**
> InlineResponse20037 GetSupportedTradingPairsForAnAccount(ctx, accountId, optional)
Get supported trading pairs for an account

Retrieve all asset trading pairs supported by a specific connected account, including the pair type (`quote`, `market`, `onOffRamp`).  **Note:** This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the account to fetch supported pairs for. | 
 **optional** | ***CapabilitiesApiGetSupportedTradingPairsForAnAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a CapabilitiesApiGetSupportedTradingPairsForAnAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageSize** | **optional.String**| Page size for pagination. | 
 **pageCursor** | **optional.String**| Page cursor for pagination. | 

### Return type

[**InlineResponse20037**](inline_response_200_37.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

