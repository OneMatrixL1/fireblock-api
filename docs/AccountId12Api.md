# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DepositFundsFromDda**](AccountId12Api.md#DepositFundsFromDda) | **Post** /fiat_accounts/{accountId}/deposit_from_linked_dda | Deposit funds from DDA
[**FindASpecificFiatAccount**](AccountId12Api.md#FindASpecificFiatAccount) | **Get** /fiat_accounts/{accountId} | Find a specific fiat account
[**RedeemFundsToDda**](AccountId12Api.md#RedeemFundsToDda) | **Post** /fiat_accounts/{accountId}/redeem_to_linked_dda | Redeem funds to DDA

# **DepositFundsFromDda**
> InlineResponse201 DepositFundsFromDda(ctx, accountId, optional)
Deposit funds from DDA

Deposits funds from the linked DDA.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the fiat account to use | 
 **optional** | ***AccountId12ApiDepositFundsFromDdaOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountId12ApiDepositFundsFromDdaOpts struct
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

# **RedeemFundsToDda**
> InlineResponse201 RedeemFundsToDda(ctx, accountId, optional)
Redeem funds to DDA

Redeems funds to the linked DDA.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the fiat account to use | 
 **optional** | ***AccountId12ApiRedeemFundsToDdaOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a AccountId12ApiRedeemFundsToDdaOpts struct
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

