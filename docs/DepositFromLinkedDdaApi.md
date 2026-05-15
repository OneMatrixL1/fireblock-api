# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**DepositFundsFromDda**](DepositFromLinkedDdaApi.md#DepositFundsFromDda) | **Post** /fiat_accounts/{accountId}/deposit_from_linked_dda | Deposit funds from DDA

# **DepositFundsFromDda**
> InlineResponse201 DepositFundsFromDda(ctx, accountId, optional)
Deposit funds from DDA

Deposits funds from the linked DDA.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **accountId** | **string**| (Required) The ID of the fiat account to use | 
 **optional** | ***DepositFromLinkedDdaApiDepositFundsFromDdaOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a DepositFromLinkedDdaApiDepositFundsFromDdaOpts struct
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

