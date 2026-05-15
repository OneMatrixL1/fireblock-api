# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DepositFundsFromDda**](FiatAccountsApi.md#DepositFundsFromDda) | **Post** /fiat_accounts/{accountId}/deposit_from_linked_dda | Deposit funds from DDA
[**FindASpecificFiatAccount**](FiatAccountsApi.md#FindASpecificFiatAccount) | **Get** /fiat_accounts/{accountId} | Find a specific fiat account
[**ListFiatAccounts**](FiatAccountsApi.md#ListFiatAccounts) | **Get** /fiat_accounts | List fiat accounts
[**RedeemFundsToDda**](FiatAccountsApi.md#RedeemFundsToDda) | **Post** /fiat_accounts/{accountId}/redeem_to_linked_dda | Redeem funds to DDA

# **DepositFundsFromDda**
> InlineResponse201 DepositFundsFromDda(ctx, accountId, optional)
Deposit funds from DDA

Deposits funds from the linked DDA.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the fiat account to use | 
 **optional** | ***FiatAccountsApiDepositFundsFromDdaOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a FiatAccountsApiDepositFundsFromDdaOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of AccountIdDepositFromLinkedDdaBody**](AccountIdDepositFromLinkedDdaBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **FindASpecificFiatAccount**
> InlineResponse20033 FindASpecificFiatAccount(ctx, accountId)
Find a specific fiat account

Returns a fiat account by ID. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the fiat account to return | 

### Return type

[**InlineResponse20033**](inline_response_200_33.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **ListFiatAccounts**
> []InlineResponse20034 ListFiatAccounts(ctx, )
List fiat accounts

Returns all fiat accounts. </br>Endpoint Permission: Admin, Non-Signing Admin.

### Required Parameters
This endpoint does not need any parameter.

### Return type

[**[]InlineResponse20034**](inline_response_200_34.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **RedeemFundsToDda**
> InlineResponse201 RedeemFundsToDda(ctx, accountId, optional)
Redeem funds to DDA

Redeems funds to the linked DDA.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the fiat account to use | 
 **optional** | ***FiatAccountsApiRedeemFundsToDdaOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a FiatAccountsApiRedeemFundsToDdaOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------

 **body** | [**optional.Interface of AccountIdRedeemToLinkedDdaBody**](AccountIdRedeemToLinkedDdaBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse201**](inline_response_201.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

