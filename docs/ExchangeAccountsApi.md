# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**AddAnExchangeAccount**](ExchangeAccountsApi.md#AddAnExchangeAccount) | **Post** /exchange_accounts | Add an exchange account
[**ConvertExchangeAccountFunds**](ExchangeAccountsApi.md#ConvertExchangeAccountFunds) | **Post** /exchange_accounts/{exchangeAccountId}/convert | Convert exchange account funds
[**GetASpecificExchangeAccount**](ExchangeAccountsApi.md#GetASpecificExchangeAccount) | **Get** /exchange_accounts/{exchangeAccountId} | Get a specific exchange account
[**GetAnAssetForAnExchangeAccount**](ExchangeAccountsApi.md#GetAnAssetForAnExchangeAccount) | **Get** /exchange_accounts/{exchangeAccountId}/{assetId} | Get an asset for an exchange account
[**GetPublicKeyToEncryptExchangeCredentials**](ExchangeAccountsApi.md#GetPublicKeyToEncryptExchangeCredentials) | **Get** /exchange_accounts/credentials_public_key | Get public key to encrypt exchange credentials
[**InternalTransferForExchangeAccounts**](ExchangeAccountsApi.md#InternalTransferForExchangeAccounts) | **Post** /exchange_accounts/{exchangeAccountId}/internal_transfer | Internal transfer for exchange accounts
[**ListConnectedExchangeAccounts**](ExchangeAccountsApi.md#ListConnectedExchangeAccounts) | **Get** /exchange_accounts/paged | List connected exchange accounts
[**ListExchangeAccounts**](ExchangeAccountsApi.md#ListExchangeAccounts) | **Get** /exchange_accounts | List exchange accounts

# **AddAnExchangeAccount**
> InlineResponse2015 AddAnExchangeAccount(ctx, optional)
Add an exchange account

Add an exchange account to exchanges.   Note: This endpoint currently only supports the following exchanges `INDEPENDENT_RESERVE`,`BIT`, `BITHUMB`, `BITSO`, `CRYPTOCOM`, `BYBIT_V2`, `WHITEBIT`, `HITBTC`, `GEMINI`, `HUOBI`, `GATEIO`, `COINHAKO`, `BULLISH`, `BITGET`, and `LUNO`  To add an exchange account, please use the following [guide](https://developers.fireblocks.com/docs/add-an-exchange-account). 

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ExchangeAccountsApiAddAnExchangeAccountOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ExchangeAccountsApiAddAnExchangeAccountOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | [**optional.Interface of ExchangeAccountsBody**](ExchangeAccountsBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse2015**](inline_response_201_5.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ConvertExchangeAccountFunds**
> InlineResponse201 ConvertExchangeAccountFunds(ctx, exchangeAccountId, optional)
Convert exchange account funds

Convert exchange account funds from the source asset to the destination asset. Coinbase (USD to USDC, USDC to USD) and Bitso (MXN to USD) are supported conversions. Learn more about Fireblocks Exchange Connectivity in the following [guide](https://developers.fireblocks.com/docs/connect-to-exchanges-and-fiat-providers). </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **exchangeAccountId** | **string**| (Required) The ID of the exchange account. Please make sure the exchange supports conversions. To find the ID of your exchange account, use GET/exchange_accounts. | 
 **optional** | ***ExchangeAccountsApiConvertExchangeAccountFundsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ExchangeAccountsApiConvertExchangeAccountFundsOpts struct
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

# **GetPublicKeyToEncryptExchangeCredentials**
> InlineResponse20031 GetPublicKeyToEncryptExchangeCredentials(ctx, )
Get public key to encrypt exchange credentials

Return public key

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**InlineResponse20031**](inline_response_200_31.md)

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
 **optional** | ***ExchangeAccountsApiInternalTransferForExchangeAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ExchangeAccountsApiInternalTransferForExchangeAccountsOpts struct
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

# **ListConnectedExchangeAccounts**
> InlineResponse20028 ListConnectedExchangeAccounts(ctx, optional)
List connected exchange accounts

Returns a list of the connected exchange accounts in your workspace. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
 **optional** | ***ExchangeAccountsApiListConnectedExchangeAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ExchangeAccountsApiListConnectedExchangeAccountsOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **before** | **optional.String**|  | 
 **after** | **optional.String**|  | 
 **limit** | **optional.String**| (Required) number of exchanges per page | 

### Return type

[**InlineResponse20028**](inline_response_200_28.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListExchangeAccounts**
> []InlineResponse20032 ListExchangeAccounts(ctx, )
List exchange accounts

DEPRECATED - Please use the `/exchange_accounts/paged` endpoint. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**[]InlineResponse20032**](inline_response_200_32.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

