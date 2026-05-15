# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DisconnectConnectedAccount**](AccountId123Api.md#DisconnectConnectedAccount) | **Delete** /connected_accounts/{accountId} | Disconnect connected account
[**GetBalancesForAnAccount**](AccountId123Api.md#GetBalancesForAnAccount) | **Get** /connected_accounts/{accountId}/balances | Get balances for an account
[**GetConnectedAccount**](AccountId123Api.md#GetConnectedAccount) | **Get** /connected_accounts/{accountId} | Get connected account
[**GetExchangeRatesForAnAccount**](AccountId123Api.md#GetExchangeRatesForAnAccount) | **Get** /connected_accounts/{accountId}/rates | Get exchange rates for an account
[**GetSupportedTradingPairsForAnAccount**](AccountId123Api.md#GetSupportedTradingPairsForAnAccount) | **Get** /connected_accounts/{accountId}/manifest/capabilities/trading/pairs | Get supported trading pairs for an account
[**RenameConnectedAccount**](AccountId123Api.md#RenameConnectedAccount) | **Post** /connected_accounts/{accountId}/rename | Rename Connected Account

# **DisconnectConnectedAccount**
> DisconnectConnectedAccount(ctx, accountId)
Disconnect connected account

Disconnect a connected account by ID. </br> **Note**: - This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the account to disconnect. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetBalancesForAnAccount**
> InlineResponse20035 GetBalancesForAnAccount(ctx, accountId, optional)
Get balances for an account

Retrieve current asset balances for a specific connected account as a flat list (one row per `assetId`, `balanceType`).  **Note:** This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the account to fetch balances for. | 
 **optional** | ***AccountId123ApiGetBalancesForAnAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountId123ApiGetBalancesForAnAccountOpts struct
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

# **GetConnectedAccount**
> InlineResponse20038 GetConnectedAccount(ctx, accountId)
Get connected account

Retrieve detailed information about a specific connected account by ID.  **Note:** This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the account to disconnect. | 

### Return type

[**InlineResponse20038**](inline_response_200_38.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetExchangeRatesForAnAccount**
> InlineResponse20036 GetExchangeRatesForAnAccount(ctx, accountId, optional)
Get exchange rates for an account

Retrieve current exchange rates for converting between specific assets in a connected account.  **Note:** This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the account to fetch rates for. | 
 **optional** | ***AccountId123ApiGetExchangeRatesForAnAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountId123ApiGetExchangeRatesForAnAccountOpts struct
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

# **GetSupportedTradingPairsForAnAccount**
> InlineResponse20037 GetSupportedTradingPairsForAnAccount(ctx, accountId, optional)
Get supported trading pairs for an account

Retrieve all asset trading pairs supported by a specific connected account, including the pair type (`quote`, `market`, `onOffRamp`).  **Note:** This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the account to fetch supported pairs for. | 
 **optional** | ***AccountId123ApiGetSupportedTradingPairsForAnAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountId123ApiGetSupportedTradingPairsForAnAccountOpts struct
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

# **RenameConnectedAccount**
> RenameConnectedAccount(ctx, accountId, optional)
Rename Connected Account

Rename a connected account by account ID.  **Note:** This endpoint is currently in beta and might be subject to changes. 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The unique identifier of the connected account | 
 **optional** | ***AccountId123ApiRenameConnectedAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountId123ApiRenameConnectedAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of AccountIdRenameBody**](AccountIdRenameBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

 (empty response body)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: text/plain, application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

