# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**GetBalancesForAnAccount**](BalancesApi.md#GetBalancesForAnAccount) | **Get** /connected_accounts/{accountId}/balances | Get balances for an account

# **GetBalancesForAnAccount**
> InlineResponse20035 GetBalancesForAnAccount(ctx, accountId, optional)
Get balances for an account

Retrieve current asset balances for a specific connected account as a flat list (one row per `assetId`, `balanceType`).  **Note:** This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the account to fetch balances for. | 
 **optional** | ***BalancesApiGetBalancesForAnAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a BalancesApiGetBalancesForAnAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **pageSize** | **optional.String**| Page size for pagination. | 
 **pageCursor** | **optional.String**| Page cursor for pagination. | 

### Return type

[**InlineResponse20035**](inline_response_200_35.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

