# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**InternalTransferForExchangeAccounts**](InternalTransferApi.md#InternalTransferForExchangeAccounts) | **Post** /exchange_accounts/{exchangeAccountId}/internal_transfer | Internal transfer for exchange accounts

# **InternalTransferForExchangeAccounts**
> InlineResponse2014 InternalTransferForExchangeAccounts(ctx, exchangeAccountId, optional)
Internal transfer for exchange accounts

Transfers funds between trading accounts under the same exchange account. Learn more about Fireblocks Exchange Connectivity in the following [guide](https://developers.fireblocks.com/docs/connect-to-exchanges-and-fiat-providers). </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **exchangeAccountId** | **string**| (Required) The ID of the exchange account to return | 
 **optional** | ***InternalTransferApiInternalTransferForExchangeAccountsOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a InternalTransferApiInternalTransferForExchangeAccountsOpts struct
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

