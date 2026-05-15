# {{classname}}

All URIs are relative to *https://api.fireblocks.io/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ManuallyAddTermTransaction**](ManuallyFundApi.md#ManuallyAddTermTransaction) | **Put** /smart-transfers/{ticketId}/terms/{termId}/manually-fund | Manually add term transaction

# **ManuallyAddTermTransaction**
> InlineResponse20115 ManuallyAddTermTransaction(ctx, ticketId, termId, optional)
Manually add term transaction

Manually set ticket term transaction. </br>Endpoint Permission: Admin, Non-Signing Admin, Signer, Approver, Editor.

### Required Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **ctx** | **context.Context** | context for authentication, logging, cancellation, deadlines, tracing, etc.
  **ticketId** | **string**| (Required)  | 
  **termId** | **string**| (Required)  | 
 **optional** | ***ManuallyFundApiManuallyAddTermTransactionOpts** | optional parameters | nil if no parameters

### Optional Parameters
Optional parameters are passed through a pointer to a ManuallyFundApiManuallyAddTermTransactionOpts struct
Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------


 **body** | [**optional.Interface of TermIdManuallyfundBody**](TermIdManuallyfundBody.md)|  | 
 **idempotencyKey** | **optional.**| A unique identifier for the request. If the request is sent multiple times with the same idempotency key, the server will return the same response as the first request. The idempotency key is valid for 24 hours. | 

### Return type

[**InlineResponse20115**](inline_response_201_15.md)

### Authorization

[apiKey](../README.md#apiKey)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

