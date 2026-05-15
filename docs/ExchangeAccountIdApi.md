# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ConvertExchangeAccountFunds**](ExchangeAccountIdApi.md#ConvertExchangeAccountFunds) | **Post** /exchange_accounts/{exchangeAccountId}/convert | Convert exchange account funds
[**GetASpecificExchangeAccount**](ExchangeAccountIdApi.md#GetASpecificExchangeAccount) | **Get** /exchange_accounts/{exchangeAccountId} | Get a specific exchange account
[**GetAnAssetForAnExchangeAccount**](ExchangeAccountIdApi.md#GetAnAssetForAnExchangeAccount) | **Get** /exchange_accounts/{exchangeAccountId}/{assetId} | Get an asset for an exchange account
[**InternalTransferForExchangeAccounts**](ExchangeAccountIdApi.md#InternalTransferForExchangeAccounts) | **Post** /exchange_accounts/{exchangeAccountId}/internal_transfer | Internal transfer for exchange accounts

# **ConvertExchangeAccountFunds**
> InlineResponse201 ConvertExchangeAccountFunds(ctx, exchangeAccountId, optional)
Convert exchange account funds

Convert exchange account funds from the source asset to the destination asset. Coinbase (USD to USDC, USDC to USD) and Bitso (MXN to USD) are supported conversions. Learn more about Fireblocks Exchange Connectivity in the following [guide](https://developers.fireblocks.com/docs/connect-to-exchanges-and-fiat-providers). </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **exchangeAccountId** | **string**| (Required) The ID of the exchange account. Please make sure the exchange supports conversions. To find the ID of your exchange account, use GET/exchange_accounts. | 
 **optional** | ***ExchangeAccountIdApiConvertExchangeAccountFundsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ExchangeAccountIdApiConvertExchangeAccountFundsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ExchangeAccountIdConvertBody**](ExchangeAccountIdConvertBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **GetASpecificExchangeAccount**
> InlineResponse20030 GetASpecificExchangeAccount(ctx, exchangeAccountId)
Get a specific exchange account

Returns an exchange account by ID. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **exchangeAccountId** | **string**| (Required) The ID of the exchange account to return | 

### Return type

[**InlineResponse20030**](inline_response_200_30.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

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

# **InternalTransferForExchangeAccounts**
> InlineResponse2014 InternalTransferForExchangeAccounts(ctx, exchangeAccountId, optional)
Internal transfer for exchange accounts

Transfers funds between trading accounts under the same exchange account. Learn more about Fireblocks Exchange Connectivity in the following [guide](https://developers.fireblocks.com/docs/connect-to-exchanges-and-fiat-providers). </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **exchangeAccountId** | **string**| (Required) The ID of the exchange account to return | 
 **optional** | ***ExchangeAccountIdApiInternalTransferForExchangeAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ExchangeAccountIdApiInternalTransferForExchangeAccountsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of ExchangeAccountIdInternalTransferBody**](ExchangeAccountIdInternalTransferBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2014**](inline_response_201_4.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

